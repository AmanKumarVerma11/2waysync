# Two-way Sync: Salesforce ↔ Tequity Operations Portal

A system-design submission for synchronising customer and contact records between Salesforce CRM and the Tequity Operations Portal.

## Deliverables

- [System design](docs/system-design.md)
- [Design decisions and assumptions](docs/design-decisions.md)
- [Architecture diagrams](diagrams/README.md)

## Scope

The design covers bidirectional creates and updates, field-level conflict handling, audit history, duplicate and out-of-order webhook delivery, sync-loop prevention, and recovery from a six-hour Salesforce API outage.

No application code is included: the assignment makes code optional and focuses primarily on the design.

## Key design choices

- One backend service with separate webhook-handler and sync-worker roles.
- PostgreSQL is the durable store and queue boundary.
- Portal-originated changes create durable outbound jobs; Salesforce-originated changes never create outbound jobs.
- Per-field last-write-wins ordering, with an explicit portal-side optimistic concurrency check.
- A shared Salesforce API limiter targets 60 requests/second under the 100 requests/second cap.

## Assignment

The original assignment asks for a few-page design document, the full unedited AI chat history, and a Git repository retaining every commit. The chat-history export will be added separately once supplied.

## Walkthrough

The intended walkthrough order is: assumptions, system boundaries, architecture, sync paths, conflict and loop rules, then outage-recovery arithmetic.
