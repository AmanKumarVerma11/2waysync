# System Design: Two-Way Salesforce ↔ Tequity Portal Sync

## 1. Assumptions and open questions

| Area | Working assumption | If the assumption is wrong |
|---|---|---|
| Peak traffic | 20 edits/second from the portal and 20 edits/second from Salesforce (40/s combined); quiet traffic is 2 edits/second per side | Recalculate queue capacity and recovery time using the measured peak. Only portal edits cost Salesforce API calls; Salesforce edits arrive as webhooks outside the cap, but they are read back as recovery reads after an outage |
| Salesforce webhook body | Changed fields only, as in the sample | If Salesforce sends the full record, compare it with stored values and process only fields that actually changed |
| Salesforce outage recovery | We can query records changed since a saved `LastModifiedDate` checkpoint | If this is unavailable, changes whose webhooks were lost during the outage may not be recoverable |
| Portal edit timestamp | PostgreSQL assigns the timestamp when the save is accepted | If the business needs client-side event time, it must be sent and validated separately |
| Clock skew | Clocks differ by no more than one second | Larger skew requires clock monitoring or a different ordering source |
| Tie-breaking | Edits are ordered by the tuple (timestamp, source rank, tiebreak ID), with Salesforce ranked above the portal | Confirm with the client that Salesforce should win exact ties |
| Same-field portal concurrency | Portal saves use an expected per-field version; stale saves are rejected | If the portal cannot provide the expected version, same-side concurrent edits need another explicit conflict policy |
| Salesforce conditional update | Salesforce supports a conditional update that rejects a write if the record changed since our check | If unsupported, a race remains between our stale-job check and the API write; we can narrow the window and reconcile afterward, but cannot guarantee that a newer Salesforce edit is never overwritten |
| Record identity | Salesforce supports an external-ID field containing the portal record ID | Without it, simultaneous creates can produce duplicate records and need a separate reconciliation process |
| Create webhook | The create webhook includes all fields required to create the portal record | Otherwise fetch the full Salesforce record through the shared API limiter |
| Salesforce field-level change time | Salesforce Field History (or an equivalent audit) gives exact per-field change times for the 6-hour window | If not, only record-level `LastModifiedDate` is available. Use it as an upper bound, favour Salesforce, and mark the decision `approximate_timestamp` |
| Webhook timestamp and retry window | Each delivery attempt carries a fresh `X-Webhook-Timestamp` that is covered by the signature, and Salesforce stops retrying within 7 days | If retries reuse the original timestamp, the 5-minute window would reject legitimate late retries; widen it and rely on `eventId`. If retries last longer than 7 days, extend `processed_events` retention to match |
| Webhook authentication | Salesforce signs requests with a shared secret using HMAC-SHA256 in `X-Webhook-Signature` | Confirm the exact signature scheme and rotation process with the Salesforce integration owner |

These are explicit design assumptions, not guaranteed Salesforce capabilities. Confirm the conditional-update and recovery-query assumptions before implementation.

## 2. Systems, call directions, network boundary and interfaces

There are two independent systems and databases:

- **Salesforce CRM:** sales users create and edit customers and contacts.
- **Tequity Operations Portal:** finance and customer-success users create and edit the same records in our application and PostgreSQL.

The only system-to-system network path is HTTPS over the public internet. Users work only in their own system.

We run one backend service with two roles: a webhook handler and a sync worker. They share PostgreSQL. The durable `outbound_jobs` table is the boundary between accepting a portal edit and delivering it to Salesforce.

### Interfaces

| Direction | Interface | Purpose |
|---|---|---|
| Salesforce → Portal | `POST /webhooks/salesforce` over HTTPS | Receives Salesforce record-change webhooks |
| Salesforce → Portal | `X-Webhook-Signature` header | HMAC-SHA256 request authentication |
| Portal → Salesforce | `POST /services/data/{version}/sobjects/{ObjectName}/` | Create a Salesforce record |
| Portal → Salesforce | `PATCH /services/data/{version}/sobjects/{ObjectName}/{SalesforceRecordId}` | Update a Salesforce record |

The Salesforce REST paths are representative record create/update endpoints; the API version and exact object mapping are deployment configuration.

### Architecture

```mermaid
flowchart LR
  subgraph SF["Salesforce CRM"]
    SU["Sales user"]
    SDB[("Salesforce database")]
    SAPI["Salesforce record API"]
    SU --> SDB
    SDB --> SAPI
  end

  subgraph OURS["Tequity Operations Portal — our side"]
    PU["Portal user"]
    APP["Portal application"]
    WH["Webhook handler"]
    WORKER["Sync worker"]
    DB[("PostgreSQL")]
    JOBS[("outbound_jobs")]
    PU --> APP
    APP --> DB
    APP --> JOBS
    WH --> DB
    JOBS --> WORKER
    WORKER --> DB
  end

  SDB -->|"HTTPS webhook"| WH
  WORKER -->|"HTTPS create / update API"| SAPI
```

## 3. Subproblems and implementation order

1. **Record identity and persistence:** define customer/contact keys and the Salesforce-to-portal ID mapping.
2. **Audit history:** persist every accepted field change and its actor/time.
3. **Inbound webhook correctness:** authenticate, deduplicate and order events before applying fields.
4. **Outbound durability:** atomically save portal edits and their outbound jobs.
5. **Conflict and loop rules:** make field-level decisions and prevent echo events from becoming new work.
6. **Rate limiting and recovery:** enforce the Salesforce cap and drain durable work after an outage.
7. **Monitoring:** expose queue age/depth and Salesforce API health.

This order addresses identity, correctness and durability before throughput tuning.

## 4. Data stored

| Table | Important fields | Purpose |
|---|---|---|
| `records` | `id`, `object_type`, `salesforce_id`, current field values, per-field version and source timestamp, per-field `sf_base_value` | Current portal copy and identity mapping. `sf_base_value` is the last value we know Salesforce holds for that field |
| `field_history` | `record_id`, `field_name`, old/new value, actor, source, timestamp, status, related job ID | Append-only history of accepted and losing edits |
| `processed_events` | `event_id`, received time, outcome | Deduplicate Salesforce webhook event IDs; kept 7 days (see assumptions) |
| `outbound_jobs` | `job_id`, record ID, changed fields, source history IDs, status (`pending`, `blocked`, `complete`, `superseded`, `dead`), lane (`fresh` or `backlog`), attempts, next retry time, `depends_on_job_id` | Durable portal-to-Salesforce work queue |
| `sync_checkpoints` | object type, last fully processed `LastModifiedDate`, page cursor | Resume outage reconciliation safely |

Customer and contact records share the record model but retain their object type and allowed fields. A contact stores both the portal `customer_id` (nullable while `parent_pending`) and the raw `customer_salesforce_id`. The portal record ID is stable; `salesforce_id` is nullable until Salesforce creation succeeds.

Field history is append-only. When an outbound job becomes superseded, do not rewrite or delete its original history row. Append a new history row that records the superseding outcome and references the relevant original history/job.

For an inbound webhook, the record update, field-history rows and processed event ID commit in one PostgreSQL transaction. For an accepted portal edit, the record update, history rows and outbound job commit in one transaction. The Salesforce API call happens outside the database transaction.

### Scale at 5 million records

Assumption: average traffic is 5 edits/second across both sides (between the quiet 2/s and peak 20/s), and an edit touches 1.5 fields on average. Each changed field is one `field_history` row.

- History growth: `5 × 1.5 × 86,400 = 648,000` rows/day, about 19.4 million/month and `648,000 × 365 = 236.5 million` rows/year. This is the table that outgrows everything else.
- `processed_events`: about 2.5 events/s inbound on average, so `2.5 × 86,400 × 7 ≈ 1.5 million` rows in the 7-day window, at most `20 × 86,400 × 7 ≈ 12.1 million` at sustained peak. Small.
- `records` at 5 million rows is routine for PostgreSQL with the right indexes.

Indexes:

- `records`: unique on `salesforce_id`; primary key `id`.
- `field_history`: `(record_id, field_name, created_at DESC)` for "who changed this field and when".
- `outbound_jobs`: partial index on `(lane, created_at)` where status is `pending`, plus `(record_id, created_at)` for the per-record ordering check, so the queue stays fast however many completed rows exist.
- `processed_events`: primary key on `event_id`.

Retention:

- `field_history` is partitioned monthly. History is never deleted, because dropping it counts as losing a change. Partitions older than 24 months move to cheaper storage but stay queryable.
- `processed_events` is partitioned daily; dropping the partition older than 7 days is the cleanup.
- `outbound_jobs` rows in `complete` or `superseded` status are archived after 30 days; their outcome is already in `field_history`.

**Initial load (one-off, outside the live sync path).** Assumption: the 5 million records already exist on both sides and are matched by the external ID. The load only needs to fill `sf_base_value` and the ID mapping by reading Salesforce in pages of 200:

`5,000,000 ÷ 200 = 25,000 page requests; 25,000 ÷ 60 = 416.7 s ≈ 7 minutes`

If instead the portal had to create all 5 million records in Salesforce, one request each at the 60/s target would take `5,000,000 ÷ 60 = 83,333 s ≈ 23.1 hours`. That would be run as a separate throttled job in the backlog lane, never in front of live edits.

## 5. Inbound path: Salesforce webhook to PostgreSQL

1. Salesforce sends the webhook to `POST /webhooks/salesforce` over HTTPS.
2. Verify `X-Webhook-Signature` using the shared HMAC-SHA256 secret over the timestamp header plus the body. Reject an invalid signature. Also reject a request whose `X-Webhook-Timestamp` is more than 5 minutes from our clock, so a captured request cannot be replayed later. Salesforce re-signs with a fresh timestamp on each delivery attempt (assumption below), so late retries are still accepted. A replay inside the window is caught by the `eventId` check in step 3.
3. Check `eventId` in `processed_events`. If already processed, acknowledge it without applying it again.
4. Resolve the portal record by Salesforce ID (or external portal ID for creates).
5. For each changed field, compare the incoming event timestamp and source with the stored per-field ordering metadata.
6. Apply winning fields and append history. Record losing edits as `not_applied` so the attempted change is not silently lost. For every field in the event, set `sf_base_value` to the incoming value, because Salesforce now holds that value whether or not it wins here.
7. Persist the processed event ID and field updates in the same transaction.
8. Acknowledge the webhook after the transaction commits.

If a create webhook arrives for an unknown Salesforce record, create the portal record and its ID mapping. If the event does not contain all required fields, fetch the full record through the shared Salesforce API limiter.

**Important:** applying any change received from a Salesforce webhook must never enqueue an outbound Salesforce job.

## 6. Outbound path: portal edit to Salesforce

1. A portal user submits an edit. The authenticated portal user supplies the actor identity; PostgreSQL assigns the accepted-save timestamp.
2. The update includes the expected version for each edited field. If a field version is stale, reject that field's save, show the user the current value/actor/time, and record the losing attempt as `not_applied`.
3. In one transaction, apply accepted fields, append field-history rows and create an `outbound_jobs` row.
4. The worker reads pending jobs and checks whether each queued field edit still wins against newer stored field state.
5. If a newer edit superseded the job, mark the job `superseded`, do not send it, and append a new history row recording that outcome. Do not mutate the original history row.
6. Otherwise send a create or update through Salesforce's official record API, using a shared rate limiter for every Salesforce API call, including retries and recovery reads.
7. On success, mark the job complete, set `sf_base_value` for each sent field to the value sent, and persist the Salesforce ID for a newly created record. On transient failure, retain the job and retry with backoff. A Salesforce 429 response immediately reduces the sending rate.

For portal-created records, create the local record first and enqueue a create job. Later updates wait behind that create job. When the create response returns, save the Salesforce ID mapping.

**Failure classification and dead jobs.** Every failed Salesforce response is classified before anything is retried:

| Response | Class | Action |
|---|---|---|
| Timeout, network error, 5xx | Transient | Keep the job `pending`; retry after 2 s, 4 s, 8 s and so on, with jitter, capped at 5 minutes |
| 429 | Rate limit | Set the shared `backoff_until` (section 6) and retry; does not count as a failed attempt |
| Conditional-update failure / 409 (record changed in Salesforce) | Conflict | Not an error. Re-read the record through the limiter, run the normal reconciliation (section 8), then re-evaluate the job. Often it becomes `superseded` |
| 400, 403, 404 on a valid job, or any other 4xx | Permanent | Mark the job `dead` immediately, append a history row with the response, and alert |

A job also becomes `dead` after 20 consecutive transient failures with the API otherwise healthy, which usually means a poison payload. A `dead` job does not block later jobs for the same record, except jobs that depend on it (blocked contacts of a dead customer create). The portal shows the affected field as "not synced". Support can fix the cause and replay the job with an audit entry; the replay creates a new job rather than rewriting the old row, so history stays append-only.

**Parent/child dependency (contact → customer).** A contact belongs to a customer, and Salesforce needs the customer's Salesforce ID to create or update the contact's customer link.

- Outbound: a contact job whose customer has no `salesforce_id` yet gets status `blocked` and `depends_on_job_id` pointing at the customer's create job. The worker skips blocked jobs. When the customer create succeeds, the dependent jobs become `pending`. If the customer create ends up `dead` (see failure classification above), dependents stay blocked and raise an alert.
- Inbound: a contact webhook can arrive before its customer's webhook. Store the contact with `customer_salesforce_id` only, and leave the portal `customer_id` null with `parent_pending = true`. Do not reject the event, and do not use a foreign key on the Salesforce ID. When the customer webhook arrives, resolve all pending children in the same transaction. If the customer has not arrived after 10 seconds, fetch it through the shared limiter. This fits the 30-second target, since 10 s plus one read is well under it.
- Customer and contact edits remain independent in all other respects: a customer-name edit never waits for contact jobs.

**Claiming jobs and per-record order.** Workers claim jobs with `SELECT ... FOR UPDATE SKIP LOCKED`, so two workers never take the same job. A job is eligible only if it is `pending`, its `next_retry_at` has passed, and no older job for the same `record_id` is still `pending` or `blocked`. Jobs for different records run in parallel; jobs for one record run strictly in creation order. A job waiting in retry backoff therefore holds back younger jobs for that record, which is what keeps two updates to one record from being delivered out of order. Workers learn about new jobs through `LISTEN/NOTIFY`, with a 1-second poll as the fallback.

**Shared rate limiter (design).** A shared limiter targets **60 Salesforce API requests/second**, leaving headroom below the hard **100 requests/second** cap. It lives in PostgreSQL so every worker instance uses the same budget:

- Table `api_budget(window_start, used)`, with one row per 100 ms window and a budget of **6 requests per window** (6 × 10 = 60/s).
- Before each Salesforce call (writes, retries and recovery reads alike), a worker runs one atomic `INSERT ... ON CONFLICT DO UPDATE SET used = used + 1 WHERE used < 6`. If no row is returned, the window is full and the worker waits for the next one.
- Short windows avoid the boundary burst that one-second windows allow. Any sliding one-second period overlaps at most 11 windows, so at most 11 × 6 = 66 requests, still under 100.
- A 429 response writes `backoff_until` for all workers (a single-row table), so one 429 slows everyone at once. Backoff starts at 1 second and doubles up to 30 seconds. Rate returns to normal after 60 seconds without a 429.
- If the budget table is unreachable, workers send nothing. Failing closed protects the cap; jobs stay queued.

**30-second latency budget (portal → Salesforce, healthy system).**

| Step | Budget |
|---|---|
| Portal save commits, job row visible | 0 s (same transaction) |
| Worker pickup (`NOTIFY`, 1 s poll fallback) | up to 1 s |
| Limiter wait (one 100 ms window, plus contention) | up to 0.2 s |
| Salesforce API call (client timeout) | up to 5 s |
| Retry backoff after the first failure | 2 s |
| Second attempt: limiter + API | 0.2 s + 5 s |
| Retry backoff after the second failure | 4 s |
| Third attempt: limiter + API | 0.2 s + 5 s |

First attempt succeeds: at most `1 + 0.2 + 5 = 6.2` s. Worst case with two failed attempts then success: `1 + 0.2 + 5 + 2 + 0.2 + 5 + 4 + 0.2 + 5 = 22.6` s, which is under 30 s with 7.4 s to spare. A fourth attempt would break the target, and is covered by alerting (section 11) instead of by the budget.

**Salesforce → portal.** Our part is the handler: signature check, one transaction, acknowledge. Budget 2 s (handler timeout). Delivery time inside Salesforce is outside our control; the 28 seconds left over is the margin for it.

## 7. Same-record conflict rule

Conflict resolution is per field, not per record. Changes to different fields both survive.

For the same field, use field-level last-write-wins (LWW) based on the source timestamp:

- Salesforce uses webhook `occurredAt`.
- Portal uses the PostgreSQL timestamp assigned when the save is accepted.

Compare edits as a strict total order on the tuple **(timestamp, source rank, tiebreak ID)**. Source rank puts Salesforce above the portal. The tiebreak ID is the Salesforce `eventId` or the portal history ID, compared lexicographically. Two edits are never "equal", so every replica reaches the same winner regardless of arrival order.

A fixed "within one second, Salesforce wins" window is deliberately not used. It is deterministic, but it leaves exact ties undefined (two edits with the same timestamp from the same source) and it silently hands every close call to Salesforce, including a portal edit that was really 0.9 s newer. Instead, the decision always follows the total order, and when the two timestamps are within the assumed one-second clock skew the history row is flagged `close_call = true` so a human can review it.

The losing edit is retained in `field_history` with status `not_applied`; it is not discarded.

**Convergence after a loss.** A losing Salesforce edit leaves Salesforce holding a value the portal rejected. If the winning portal value is not already in Salesforce (it differs from `sf_base_value`), enqueue a corrective job to send the winning value. This job carries a portal-originated value, so it does not break the loop rule in section 9. Once it succeeds, `sf_base_value` equals the winner and any echo is a no-op.

For two concurrent portal saves, the expected per-field version allows only the first save against that version to be accepted. The second stale save is rejected and shown the current value and its actor/time.

The outbound worker rechecks whether a queued portal edit is still current immediately before sending it. The design assumes Salesforce can conditionally reject an update if the record changed after our check. If Salesforce cannot do this, a Salesforce edit can race with the outbound API call; post-write reconciliation reduces the risk but cannot fully prevent a stale overwrite.

## 8. Duplicate and out-of-order events

**Duplicate webhook:** use Salesforce `eventId` as the idempotency key in `processed_events`. A repeated event ID is acknowledged as already processed.

**Out-of-order webhook:** compare the event's `occurredAt` with the stored timestamp for each changed field. An older event cannot overwrite a newer field value. Record the losing edit as `not_applied`.

**Outage recovery query:** recovery results have no webhook event IDs, and `LastModifiedDate` is **record-level**. A recovered record carries the current value of every field, including fields nobody touched, so a newer record timestamp must never be read as "every field was edited at that time".

Worked example of the bug this avoids: during the outage the portal sets `city = Noida` at 10:00. At 10:30 a sales user changes only `phone` in Salesforce. The recovery query returns the record with `city = Delhi` and `LastModifiedDate = 10:30`. Treating Delhi as a 10:30 edit would beat Noida and silently revert the finance user's change.

Rule: every field keeps `sf_base_value`, the last value known to be in Salesforce. It is set when an inbound change is applied and when an outbound job succeeds. For each field of a recovered record:

- Value equals `sf_base_value`: not a Salesforce change. Ignore it, whatever the record timestamp says.
- Value differs from `sf_base_value`: Salesforce changed this field. Actor is `LastModifiedById`. Event time is the field's exact change time if Salesforce Field History is available (assumption), otherwise `LastModifiedDate`.
- A changed field then goes through the normal ordering rule (section 7), and only matters against a portal edit if the portal also changed the same field after `sf_base_value` was set.

`LastModifiedDate` is an upper bound on the real edit time, so the fallback leans toward Salesforce. Mark such history rows `resolved_by = approximate_timestamp` so the decision stays auditable. In the example above, `city` equals the base (Delhi), so it is ignored, and `phone` is applied.

Recovery queries use a saved `LastModifiedDate` checkpoint, page by page. Advance the checkpoint only after a page is fully persisted, and use an overlap window so a boundary update is not missed. This depends on Salesforce exposing a reliable query for records changed during the outage.

## 9. Sync-loop prevention

Consider this sequence:

- Portal changes city to **Noida** at 10:05:00.
- Salesforce is then changed to **Pune** at 10:05:01.
- The echo of the portal's **Noida** update arrives at 10:05:02.

The Noida echo must be identified and dropped. It must not be applied over Pune, create a history row as a new user edit, or enqueue another outbound job.

Use an integration-user identity together with an outbound job/correlation match. If Salesforce can return a correlation ID, match it to the originating job. If it cannot, match the integration-user event against the recently sent record, fields and values. Integration-user identity alone is not sufficient.

**Main loop rule:** any change applied from a Salesforce webhook or Salesforce recovery query never creates an outbound job. Only an accepted portal-originated edit creates an outbound job, and the one corrective job from section 7, which re-sends the portal's winning value after a Salesforce edit lost. That job stops once `sf_base_value` equals the winner, because the echo then carries no change.

**Backstop:** an incoming value equal to the stored current value is a no-op. It creates no history row and no job, so even an unrecognised echo cannot start a cycle.

## 10. Six-hour Salesforce outage and recovery arithmetic

Pending outbound jobs are stored in PostgreSQL, not in worker memory. A process restart therefore does not lose queued work. Failed calls remain pending with attempt count and next retry time.

Assumptions:

- Peak portal edit rate: **20 edits/second** (each one costs one Salesforce API call). Peak Salesforce edit rate is also 20/s, but those edits cost no calls outbound; they only drive the recovery reads below. Database write load at peak is about 40 transactions/second across both directions.
- Salesforce API target: **60 requests/second**.
- Salesforce outage: **6 hours = 21,600 seconds**.
- Recovery query page size: **200 changed records**.
- Conservative calculation: every portal edit requires one outbound Salesforce request. Batching or merging repeated edits could reduce the number of calls.

### Outbound backlog

`20 edits/s × 21,600 s = 432,000 edits`

When Salesforce returns, new edits continue at 20/s while outbound work can be sent at 60 requests/s. Net backlog reduction is:

`60 − 20 = 40 jobs/s`

`432,000 ÷ 40 = 10,800 seconds = 180 minutes`

**180 minutes is a baseline estimate, not a worst-case guarantee.** Merging or superseding repeated edits can make recovery shorter. Recovery reads, retries, other Salesforce API calls, rate-limit responses or a higher-than-assumed edit rate can make it longer.

### Recovery reads

Salesforce-side edits are assumed to run at the same peak of 20/s during the outage, so at most `20 × 21,600 = 432,000` changed records. This is an upper bound: repeated edits to one record count once in the query, so the real page count is lower.

`432,000 records ÷ 200 records/page = 2,160 page requests`

At 60 requests/second, if those reads use the entire API budget first:

`2,160 ÷ 60 = 36 seconds`

These reads share the same Salesforce API limit with outbound writes.

### Drain order and priority lanes

Draining 432,000 jobs in arrival order would put every new edit behind roughly three hours of backlog and break the 30-second target for all of it. Two rules prevent that.

**Rule 1: reconcile before draining backlog.** When the Salesforce API is reachable again:

1. Run the recovery reads (section 8) until the checkpoint reaches the time the API came back. During this phase the backlog lane sends nothing.
2. Re-check every backlog job against the reconciled state. A job whose field lost to a Salesforce change is marked `superseded` and a corrective job is created if needed (section 7).
3. Only then drain the backlog lane.

Sending first and reconciling later would let stale outage-time portal edits overwrite Salesforce changes we have not yet seen. The 36-second read phase below is small enough that this adds almost no delay.

**Rule 2: two lanes, fresh first.** `outbound_jobs` has a `lane` column:

- `fresh`: created while the API is healthy and younger than 30 seconds.
- `backlog`: created during the outage, or older than 30 seconds when drained.

The limiter serves the fresh lane first, up to the full 60 requests/second, and the backlog lane gets whatever is left. New edits arrive at 20/s, so the backlog lane gets `60 − 20 = 40` requests/second, the same 40 jobs/s used in the baseline above. Recovery time is unchanged at `432,000 ÷ 40 = 10,800 s = 180 min`, and fresh edits keep the 30-second target throughout.

Limits of this rule: per-record order (section 6) still holds, so a fresh edit on a record that still has older jobs queued waits for them. Where the fresh edit changes the same field as an older queued job, the older job is marked `superseded` (last write wins), which removes the wait. A fresh edit to a record whose create job is still in the backlog is delayed until that create is sent. Both effects are expected to touch only a small share of fresh edits.

### Simplified combined estimate

For illustration, assume the recovery reads consume the full 60 requests/second first, while portal edits continue arriving at 20/s:

- New edits during 36 seconds of reads: `20 × 36 = 720`
- Backlog after reads: `432,000 + 720 = 432,720`
- Subsequent net drain: `432,720 ÷ (60 − 20) = 10,818 seconds`
- Add the 36 seconds of reads: `10,818 + 36 = 10,854 seconds = 180.9 minutes`

This is a simplified sequential estimate, not a strict upper bound. A concurrent scheduler may interleave reads and writes differently. Retries and other API calls can extend the time. The 30-second sync SLA applies only while both systems are operational; outage catch-up has this separate drain target.

## 11. Three metrics and alert thresholds

The three numbers to watch. "Page" means calling the on-call integration engineer; "warn" means a chat message only.

| Metric | Warn | Page | Why this value |
|---|---|---|---|
| Oldest `fresh`-lane job age | More than 15 s for 1 min | More than 20 s for 1 min | The worst-case budget with two failed attempts is 22.6 s (section 6) and the target is 30 s. Above 20 s, retries are eating the margin before the target is lost |
| Salesforce API error rate (5xx, timeouts, 429) | More than 2% for 5 min | More than 5% for 5 min | Separates a degrading API or a rate-limit problem from the normal trickle of single failures |
| Backlog drain ETA (`backlog` depth ÷ (60 − fresh arrival rate)) | More than 200 min | More than 240 min, or depth not falling for 15 min with the API healthy | 240 min is about 1.3 times the 180-minute baseline, enough to show the drain has stalled or the edit rate is above the assumption |

A 429 response triggers an immediate rate reduction; do not wait for the five-minute alert window.

**Outage mode.** After 30 consecutive failed Salesforce calls, or 60 seconds with no successful call, declare the API down and page once ("Salesforce API unreachable"). While down, the age and ETA alerts are suppressed, because they fire by design. They resume 5 minutes after the first healthy response. Queue depth is no longer an alert on its own: it is a normal part of an outage, and its meaning is carried by the drain ETA.

**Ticket-level signals (no page):** any `dead` job; recovery checkpoint older than 10 minutes while the API is healthy; webhook 5xx rate above 1% over 5 minutes; any `parent_pending` contact older than 1 minute; a rising `close_call` or `not_applied` rate.

## 12. Out of scope

- Deletes.
- Salesforce login screens or authentication UI.
- Portal visual UI design.
- A second region.
- Load testing against real Salesforce.
- Building a production-ready service for this exercise.

If implementation is added later, use a fake CRM rather than real Salesforce, as the assignment requests.
