# Architecture Diagrams

These diagrams are maintained as Mermaid source so they remain editable in GitHub and can be rendered in Markdown previews.

The same diagrams were rendered interactively during design review. The Mermaid account reached its saved-diagram limit, so the canonical editable source is kept in this repository.

## 1. Overall system architecture

Shows the two systems, their independent databases, HTTPS call directions, and the single backend service with webhook-handler and sync-worker roles.

```mermaid
flowchart LR
  subgraph SF["Salesforce CRM"]
    SU["Sales user"]
    SDB[("Salesforce database")]
    SAPI["Salesforce record API"]
    SU --> SDB
    SDB --> SAPI
  end
  subgraph PORTAL["Tequity Operations Portal"]
    PU["Portal user"]
    APP["Portal application"]
    WH["Webhook handler"]
    WORKER["Sync worker"]
    DB[("PostgreSQL")]
    JOBS[("Durable outbound_jobs")]
    PU --> APP
    APP --> DB
    APP --> JOBS
    WH --> DB
    JOBS --> WORKER
    WORKER --> DB
  end
  SDB -->|"HTTPS webhook"| WH
  WORKER -->|"HTTPS create / update"| SAPI
```

## 2. Bidirectional sync sequence

Shows the inbound webhook transaction and the outbound portal-edit job lifecycle.

```mermaid
sequenceDiagram
  autonumber
  participant SF as Salesforce
  participant WH as WebhookHandler
  participant DB as Postgres
  participant PU as PortalUser
  participant APP as PortalApp
  participant Q as OutboundQueue
  participant W as SyncWorker

  SF->>WH: Send HTTPS webhook
  WH->>WH: Verify signature and event ID
  WH->>DB: Apply winning fields and append history
  WH->>DB: Save processed event ID
  WH-->>SF: Acknowledge after commit

  PU->>APP: Submit portal edit
  APP->>DB: Check expected field version
  APP->>DB: Save record and append history
  APP->>Q: Enqueue outbound job in same transaction
  W->>Q: Claim pending job
  W->>DB: Check whether edit is still current
  W->>SF: Call Salesforce create or update API
  SF-->>W: Return success or failure
  W->>Q: Mark complete or schedule retry
```

## 3. Conflict resolution and loop prevention

Shows the distinct handling for Salesforce-originated changes, portal-originated changes, and confirmed Salesforce echoes.

```mermaid
flowchart TD
  A["Incoming field change"] --> B{"Origin?"}
  B -->|"Salesforce webhook"| C["Compare (timestamp, source rank, tiebreak ID) with stored field order"]
  B -->|"Salesforce recovery read"| R{"Value differs from sf_base_value?"}
  R -->|"No"| S["Not a change; ignore"]
  R -->|"Yes"| C
  C --> D{"Does incoming change win?"}
  D -->|"No"| E["Append history: not_applied"]
  E --> E2["Enqueue corrective job with portal winning value"]
  D -->|"Yes"| F["Apply field + append history"]
  F --> G["Do not enqueue outbound job"]

  B -->|"Portal save"| H["Check expected per-field version"]
  H --> I{"Version current?"}
  I -->|"No"| J["Reject stale save; show current value, actor and time"]
  J --> K["Append history: not_applied"]
  I -->|"Yes"| L["Apply field + append history"]
  L --> M["Create durable outbound job"]

  N["Salesforce echo of portal write"] --> O["Match integration user + job/correlation"]
  O --> P{"Confirmed echo?"}
  P -->|"Yes"| Q["Drop echo; never apply values"]
  P -->|"No"| C
```

## 4. Six-hour outage and recovery

Shows durable queueing during the outage, checkpointed recovery reads, shared API rate limiting, and backlog drain.

```mermaid
flowchart TD
  A["Salesforce API unavailable"] --> B["Portal edits continue"]
  B --> C["Persist field history + outbound_jobs in PostgreSQL"]
  C --> D["Worker retries later; jobs survive restart"]
  D --> E["Salesforce API recovers"]
  E --> F["Query changed records since LastModifiedDate checkpoint"]
  F --> G["Read pages of 200; persist page before advancing checkpoint"]
  G --> H["Reconcile: only fields that differ from sf_base_value are Salesforce changes"]
  H --> H2["Re-check backlog jobs; mark superseded where they lost"]
  H2 --> I["Fresh lane first, backlog gets the rest, through shared 60 req/s limiter"]
  I --> J["429: shared backoff; retain work"]
  J --> I
  I --> K["Drain backlog; monitor fresh-lane job age, error rate and drain ETA"]
```
