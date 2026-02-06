# Phase 0 — Foundations, reproducibility, and risk control
## Goal: Make the project reproducible, deployable, and reversible from day one.
## In-scope
- Git repo initialization + branching convention

- .env.example created (no secrets), .env excluded from version control

- Local environment bootstrapping

- Staging environment bootstrapping (a live URL)

- Database migrations framework and baseline migration

- Seed script for realistic sample data

- Minimal logging and error capture (at least server-side structured logs)

- Minimal CI checks (lint + smoke tests)

## Out-of-scope
- Any product features (booking, tournaments, payments, i18n)

- Final UI polish

## Deliverables
- README: “Run locally” + “Deploy staging”

- Scripts:

- migrate

- seed

- reset-db (drops & recreates safely in dev only)

- Seed must create:

- 1 Organization

- 1 Branch

- 1 APP_ADMIN user

- 1 ORG_ADMIN assigned

- 1 BRANCH_ADMIN assigned

- 2–4 Player users with profiles

- CI pipeline: lint + minimal smoke test

## Data Contract additions
Purpose: lock the repo conventions and establish the canonical ERD + migration workflow.
Add:
- Canonical ERD location in repo, e.g. /docs/system/ERD.puml

- ERD changelog /docs/system/ERD_CHANGELOG.md

- Schema rules /docs/system/SCHEMA_RULES.md (global invariants)

- Migration framework set up (tooling choice is implementation-specific, but require “migrations are the only source of truth”)

Migration QA:
- migrate from empty DB

- seed

- rollback last migration (dev only)

## QA / Exit criteria
- Fresh clone → run steps in README → app starts locally

- Migrate + seed from empty DB works

- Staging deploy works and contains seeded data

- Evidence: screenshot of staging home + CI output

---
