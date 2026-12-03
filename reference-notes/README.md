# Original Handwritten Notes

These notes were supplied as two handwritten pages and are transcribed below for convenient review. They are preliminary brainstorming notes; the final decisions are documented separately in `docs/system-design.md`.

## Page 1 — Two-way sync concept

### Parties and systems

- **Client:** Sales team works in Salesforce CRM.
- **Tequity:** Finance and customer-success staff work in the Operations Portal.
- Both systems hold customer and contact records and have their own databases.

### Example edits

- Finance corrects a billing city in the Operations Portal; the city update is sent to Salesforce.
- A sales person changes a phone number in Salesforce; the phone-number update is sent to the Operations Portal.

### History

Changes made by both finance users and sales people should be logged in history.

### High-level picture

Salesforce and the Operations Portal synchronise in both directions. Each application has its own database, and the sync connects the two systems.

## Page 2 — Requirements and scale

### Records and fields

- **Customers:** customer name, status, owner.
- **Contacts:** contact full name, phone, email, city, owner, customer ID.
- **Scale:** 5 million total customer and contact records.

### Sync requirements

- Creates and updates sync both ways.
- Changes should be visible within 30 seconds (worst case).
- Maintain history/logs.
- Concurrent edits must preserve changes to different fields.
- Same-field conflicts must have one current value while retaining full history.

### Webhooks

- A webhook may be delivered twice: idempotency and deduplication are required.
- Maintain edit order so older events do not incorrectly overwrite newer changes.

### Constraints and consistency

- CRM API limit: 100 requests/second.
- Handle rate limits while retaining pending updates and creates.
- Salesforce outage scenario: 6 hours.
- Two people may edit the same record concurrently; account for race conditions.

## Relationship to the final design

The handwritten notes capture the initial understanding of the problem. The detailed implementation assumptions, conflict policy, loop prevention, durable queue, recovery arithmetic and monitoring thresholds are recorded in the final design document.
