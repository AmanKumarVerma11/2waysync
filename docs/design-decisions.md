# Design Decisions and Assumptions

This file records the important choices behind the system design. It is a concise decision log, not a replacement for the full AI chat history.

## Traffic and Salesforce API budget

- Peak traffic assumption: 20 edits/second from the portal and 20 edits/second from Salesforce (40/s combined); quiet traffic: 2 edits/second per side. Only portal edits cost Salesforce API calls; Salesforce-side edits drive the recovery reads after an outage.
- Salesforce's stated hard cap is 100 API requests/second.
- Target 60 requests/second to leave 40 requests/second of headroom.
- Every Salesforce API request counts against the shared limit, including retries and recovery reads.
- Recovery arithmetic assumes one outbound request per portal edit as a conservative baseline. Batching or merging repeated edits can reduce the actual call count.

## Worker concurrency and rate limiting

- Jobs are claimed with `FOR UPDATE SKIP LOCKED`; per record, only the oldest unfinished job is eligible, so same-record updates are delivered in order.
- Shared limiter in PostgreSQL: 6 requests per 100 ms window = 60/s. Short windows keep any sliding second at no more than 66, under the 100 cap. 429 sets a shared `backoff_until`. If the limiter is unreachable, send nothing.
- Latency budget for the 30 s target: worst case with two failed attempts is 22.6 s (1 + 0.2 + 5 + 2 + 0.2 + 5 + 4 + 0.2 + 5).

## Event payload and ordering

- Normal Salesforce webhook payloads contain changed fields only.
- If a full record arrives, diff it against stored values and process only fields that changed.
- Salesforce event ordering uses webhook `occurredAt`.
- Portal ordering uses the timestamp assigned by PostgreSQL when the save is accepted.
- Assume clock skew of no more than one second. Ordering is a strict total order on (timestamp, source rank with Salesforce above portal, tiebreak ID). A "within one second, Salesforce wins" window was rejected because it leaves exact ties undefined and silently favours Salesforce on close calls. Decisions inside the skew window are flagged `close_call`.
- A losing Salesforce edit triggers a corrective outbound job carrying the portal's winning value, so the two sides converge.
- Portal same-field concurrent edits use per-field optimistic versions; a stale save is rejected and shown to the user.

## Persistence and audit

- PostgreSQL is the durable store for portal records, field history, processed webhook IDs, outbound jobs and recovery checkpoints.
- Portal record update, field-history append and outbound-job creation commit atomically.
- Inbound Salesforce event application, history append and processed-event ID commit atomically.
- Field history is append-only. Superseding a job does not mutate the original history row; append a separate row recording the superseding outcome.

## Scale and retention

- Sizing assumption: 5 edits/s average across both sides, 1.5 fields per edit, giving 648,000 `field_history` rows/day (about 237 million/year).
- `field_history` partitioned monthly and never deleted (cold partitions move to cheaper storage); `processed_events` partitioned daily with a 7-day window; completed jobs archived after 30 days.
- Initial load assumes records already exist on both sides: 25,000 read pages at 60/s is about 7 minutes. Creating 5 million records through the API would take about 23.1 hours, so it would run as a separate throttled backlog-lane job.

## Failures and replay protection

- Failed Salesforce calls are classified: transient (retry with backoff), 429 (shared backoff), conflict/409 (reconcile and re-evaluate, not an error), permanent 4xx (job goes `dead` at once, with alert).
- 20 consecutive transient failures on a healthy API also make a job `dead`. Dead jobs do not block other fields of the record; replay creates a new job.
- Webhooks must carry a signed timestamp within 5 minutes of our clock; `eventId` dedupe (kept 7 days) covers replays inside that window.

## Parent/child records

- A contact's outbound job is `blocked` until its customer has a Salesforce ID; it then becomes `pending`.
- An inbound contact whose customer has not arrived is stored with `parent_pending = true`, resolved when the customer webhook arrives or after a 10-second fetch through the shared limiter.
- No foreign key on the Salesforce ID; the portal link is resolved lazily.

## Loop prevention

- Only accepted portal-originated edits create outbound jobs.
- Changes applied from Salesforce webhooks or Salesforce recovery queries never create outbound jobs.
- Echo events are dropped using integration-user identity plus an outbound job/correlation match. Integration-user identity alone is not enough.
- An echo must not overwrite a newer field value or create a new history row/outbound job.

## Outage recovery

- Salesforce changes missed during the outage are recovered by querying records changed since a saved `LastModifiedDate` checkpoint.
- `LastModifiedDate` is record-level, so a recovered field counts as a Salesforce change only if its value differs from the per-field `sf_base_value` (last value known to be in Salesforce). Otherwise a phone edit in Salesforce would revert an unsent portal city edit. Fallback timestamps are marked `approximate_timestamp`.
- Page size: 200 records. Checkpoint advances only after a page is fully persisted, with an overlap window.
- This requires a reliable Salesforce query capability. If unavailable, missed webhook changes may not be recoverable.
- Outbound jobs persist in PostgreSQL and survive worker restarts.
- Baseline backlog after six hours at 20 edits/second: 432,000 edits.
- At 60 outbound requests/second while 20 new edits/second continue, net drain is 40 jobs/second: 432,000 / 40 = 10,800 seconds = 180 minutes.
- This is a baseline, not a worst-case guarantee. Recovery reads, retries and other Salesforce API calls can extend the time; merging/superseding can shorten it.
- Recovery reads for 432,000 records at 200/page require 2,160 requests, or 36 seconds if they use all 60 requests/second.
- Simplified sequential combined estimate: 180.9 minutes, with assumptions documented in the system design.

## Outage drain order

- Reconcile first: recovery reads finish and backlog jobs are re-checked before any backlog job is sent.
- Two lanes: `fresh` jobs are served first, `backlog` gets the rest. With 20 fresh edits/s the backlog still gets 40/s, so the 180-minute baseline is unchanged while new edits keep the 30-second target.
- Same-field fresh edits supersede older queued jobs; a fresh edit on a record whose create is still in the backlog has to wait for it.

## Monitoring

- Three numbers: fresh-lane oldest job age (page at 20 s), Salesforce error/429 rate (page at 5%), backlog drain ETA (page at 240 min).
- The old 1,800-job queue-depth alert was dropped: it fires by design during an outage and had no derivation.
- Outage mode (30 consecutive failures or 60 s without success) pages once and suppresses age/ETA alerts until 5 minutes after recovery.

## Assumptions requiring confirmation

1. Salesforce can query records changed since `LastModifiedDate` across the outage window.
2. Salesforce supports a conditional update or equivalent concurrency check so an outbound write can be rejected if the record changed after our pre-send check. Without it, a race remains; reconciliation reduces but cannot eliminate the risk of overwriting a newer CRM edit.
3. Salesforce supports a stable external-ID mapping for portal-created records, preventing duplicate creates.
4. The webhook signature scheme and secret-rotation process can be agreed with the Salesforce integration owner.
5. Salesforce create webhooks include the fields required to create the portal record; otherwise a full-record fetch is needed.

## Design boundaries

- One backend service with separate webhook-handler and sync-worker roles.
- PostgreSQL `outbound_jobs` is the durable handoff boundary.
- No application code is included because the assignment makes it optional and focuses on design.
- Deletes, UI work, second-region deployment and real Salesforce load testing are out of scope.
