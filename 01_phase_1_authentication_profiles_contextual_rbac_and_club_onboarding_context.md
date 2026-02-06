# Phase 1 — Authentication, profiles, contextual RBAC, and club onboarding context
## Goal: Establish identity, permissions, and the “Organization membership + BranchContext” foundation.
## In-scope
- Auth: email/password login + registration

- User + UserProfile:

- phone unique

- level (1.0–5.0 step 0.5)

- dominant hand, gender, name

- global_role limited to APP_ADMIN / USER

- Contextual role assignments:

- OrganizationAdminAssignment

- BranchAdminAssignment

- Membership at Organization level:

- user chooses Organization → Membership ACTIVE

- BranchContext selection (session/setting):

- user chooses active Branch to operate on

- Post-login routing:

- APP_ADMIN → Admin Console

- ORG/BRANCH Admin → Admin area (with selector if multiple)

- Player → Player area

## Out-of-scope
- Courts/OperatingHours/Pricing

- Booking, OpenMatch, Tournaments

- Payments

## Deliverables
- Screens:

- Login

- Register

- Complete Profile (mandatory fields)

- Choose Organization

- Choose Branch (BranchContext)

- Route guards for each role level

- Membership gate (cannot proceed without organization membership)

## Data Contract additions (Identity + RBAC + Membership + Context)
Add explicit schema list:
- Organization

- Branch (FK → Organization)

- User (unique email, global_role enum)

- UserProfile (unique phone, PK/FK user_id)

- Membership (PK user_id + organization_id)

- OrganizationAdminAssignment (PK org_id + user_id)

- BranchAdminAssignment (PK branch_id + user_id)

Add constraints:
- User.email UNIQUE

- UserProfile.phone UNIQUE

- membership composite PK unique

- admin assignments composite PK unique

Add indexes:
- all FK columns indexed

Seed updates:
- create the baseline graph you listed (APP_ADMIN, ORG_ADMIN assignment, BRANCH_ADMIN assignment, players, memberships)
## QA / Exit criteria
- Phone uniqueness enforced (attempt duplicate → blocked)

- Player cannot access admin routes

- Branch Admin only sees their branches

- Org Admin sees all branches within their org

- Switching BranchContext changes displayed branch-scoped data placeholder

- Evidence: end-to-end onboarding recording + RBAC test report

---
