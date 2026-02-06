# Phase 9 — Notifications (minimum operational)
## Goal: Reduce friction and operational load during pilot.
## In-scope (choose one channel first: email OR in-app)
- Notifications for:

- booking confirmed/cancelled

- payment confirmed/failed

- tournament created announcement

- open match missing players at T-X (if enabled)

- Deduplication (no repeated spam)

## Out-of-scope
- Full messaging system / chat

- Push notifications (unless trivial in stack)

## Deliverables
- Notification triggers wired to events

- Admin toggle (optional) for noisy notifications

## Data Contract additions (Notifications)
If notifications are in-app, add:
- Notification(id, user_id, type, payload_json, status, created_at, read_at?)

If email-only, you may skip a table but should at least log “sent” events (AuditLog or NotificationLog).

## QA / Exit criteria
- Correct triggers, no duplicates on retries

- Evidence: test inbox logs or staging logs

---

## Recommended agent roles per phase (Antigravity workflow)
- Builder Agent: implements only in-scope tasks; produces code diffs and updates the Phase Artifact task list.

- Verifier/QA Agent: runs QA checklist; produces evidence (screenshots/recordings, test logs); opens issues.

- Integrator (you or a dedicated agent): reviews diffs, confirms scope compliance, merges.

Optional from Phase 4 onward:
- Docs-as-Built Agent: generates support/journeys documentation strictly based on what works in staging (never documents unreleased behavior).

---

If you want, next I can convert each phase into a copy-paste “Phase Contract Artifact” template (one prompt per phase), including:
- stop conditions

- explicit “allowed files”

- and the exact QA steps the Verifier agent must run.

ERD document (PUML) — Full MVP
