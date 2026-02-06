# Phase 3 — Club setup: courts, operating hours, pricing rules
## Goal: Make a branch operationally configurable (inventory + availability + pricing).
## In-scope
- Admin (Org/Branch depending on your permission model):

- Courts CRUD (indoor/outdoor, status, is_temporarily_locked)

- OperatingHours CRUD (weekday open/close/closed_flag)

- PricingRules CRUD with deterministic resolution:

- scope GLOBAL or COURT-specific

- COURT-specific overrides GLOBAL

- optional filters: weekday, time range, membership_type, court_type

## Out-of-scope
- Booking engine (only setup)

- Posts, tournaments, payments

## Deliverables
- Admin UI for courts/hours/pricing

- Pricing resolution function with tests and documented precedence

## Data Contract additions (APP_ADMIN console)
Your phase text mentions audit log “minimum” but doesn’t define it. Decide and document:
AuditLog table introduced here.
- AuditLog(id, actor_user_id, organization_id?, branch_id?, action, entity_type, entity_id, payload_json, created_at)

Also: choose one rule for “admin not registered yet” and document the schema impact:
- If you choose PendingAdminAssignment, add:

- PendingAdminAssignment(id, email, target_type(ORG/BRANCH), organization_id?, branch_id?, status, created_at, claimed_user_id?)

- If you choose “existing users only”, then explicitly state: no schema changes needed beyond Phase 1.

## QA / Exit criteria
- Courts in MAINTENANCE/DISABLED not considered available later

- OperatingHours validation (no inverted times)

- Pricing resolution tests cover:

- GLOBAL only

- COURT override

- membership_type filter

- weekday/time-range filter

- Evidence: unit tests + screenshots of admin setup screens

---
