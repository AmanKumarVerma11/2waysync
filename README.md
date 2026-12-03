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
- Per-field last-write-wins on a strict total order (timestamp, source rank, tiebreak ID), with a portal-side optimistic concurrency check and a corrective job so both sides converge.
- Outage recovery diffs against the last value known to be in Salesforce (`sf_base_value`), because `LastModifiedDate` is record-level.
- Contact jobs wait for their customer's Salesforce ID; inbound contacts can arrive before their customer.
- A shared PostgreSQL limiter allows 6 requests per 100 ms window (60/s, never more than 66 in any second) under the 100/s cap.
- After an outage: reconcile first, then drain, with a fresh lane served ahead of the backlog (baseline drain 180 minutes).

## Assignment

The original assignment asks for a few-page design document, the full unedited AI chat history, and a Git repository retaining every commit. The chat history is linked from [chat-history](chat-history/README.md). The commit history records each design revision as its own commit.

## Walkthrough

The intended walkthrough order is: assumptions, system boundaries, architecture, sync paths, conflict and loop rules, then outage-recovery arithmetic.
