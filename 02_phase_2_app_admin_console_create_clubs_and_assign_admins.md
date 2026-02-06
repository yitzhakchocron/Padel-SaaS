# Phase 2 — APP_ADMIN console: create clubs and assign admins
## Goal: Create Organizations/Branches and assign admins without manual DB work.
## In-scope
- APP_ADMIN UI:

- Create / list / edit Organizations

- Create / list / edit Branches under an Organization

- Assign Org Admin (OrganizationAdminAssignment)

- Assign Branch Admin (BranchAdminAssignment)

- Decide ONE MVP rule for “admin user not registered yet”:

- Option A (simpler): only assign to existing registered users

- Option B (better): PendingAdminAssignment by email, claimed on signup

## Out-of-scope
- Court management

- Booking/tournaments/payments

## Deliverables
- Admin Console workflows:

- Create org → add branches → assign admins

- Audit log entry (minimum) for creation and assignment actions

## QA / Exit criteria
- Assigning admin changes access on next login

- Multi-tenant safety: cannot assign cross-org improperly

- Evidence: recording creating a club + screenshots of admin lists

---
