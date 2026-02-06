# Phase 6 — Tournaments without payments (registration + partner logic baseline)
## Goal: Enable tournaments registration logic before charging money.
## In-scope
- Admin creates tournament:

- min/max level

- allow_auto_pairing (flag only; advanced bracket may come later)

- registration cutoff timestamp (not boolean)

- capacity limit

- Player:

- view tournaments for current branch

- register if within level range

- set partner_user_id OR looking_for_partner=true

- view “looking for partner” list (no chat yet)

## Out-of-scope
- Tournament fee payment (handled in Phase 7)

- Automatic bracket generation (beyond minimal)

## Deliverables
- Tournament list/detail

- Registration workflow with validations

## Data Contract additions (Tournaments without payments)
Add:
- Tournament (FK → Branch)
- TournamentRegistration (PK tournament_id + user_id, optional partner_user_id FK → User)

Constraints:
- registrant level range validation (app-level)
- capacity enforcement (app-level/transaction-level)
- cutoff timestamp semantics (document exactly)

Indexes:
- (branch_id, start_date)
- (tournament_id) on registration

## QA / Exit criteria
- Out-of-range levels blocked

- Capacity and cutoff enforced

- Looking-for-partner list accurate

- Evidence: tests + recording of tournament registration

---
