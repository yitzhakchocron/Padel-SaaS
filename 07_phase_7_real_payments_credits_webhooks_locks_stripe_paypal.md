# Phase 7 — Real payments + credits + webhooks + locks (Stripe/PayPal)
## Goal: Monetize bookings and tournaments safely: webhooks, idempotency, no refunds (credits).
## In-scope
- Implement Payment module per spec:

- Payment

- PaymentAllocation

- Credit

- CreditApplication

- Locking:

- lock_expires_at = now + 10 minutes when initiating checkout (creator flows)

- Payment flows:

- PRIVATE_TRAINING: creator pays 100% price_total

- OPEN_MATCH create: creator pays by spots_reserved

- OPEN_MATCH join: joiner pays by spots_reserved

- Tournament registration: user pays tournament price

- Webhooks:

- signature verification

- dedupe provider_event_id

- idempotency_key usage for payment creation

- Cancellation → Credit issuance within policy (no PSP refund)

## Out-of-scope
- Refunds to card

- Chargebacks automation

- Accounting exports

## Deliverables
- PSP integration in test/sandbox mode working in staging

- Webhook receiver endpoint and processing pipeline

- UI: “confirming payment…” state until webhook confirms

## Data Contract additions (Payments + credits + webhooks + locks)
Add:
- Payment
- PaymentAllocation
- Credit
- CreditApplication
Constraints (explicit):
- Payment references either booking or tournament (XOR rule)
Payment.idempotency_key UNIQUE
Payment.provider_event_id UNIQUE (or unique per provider)

- Credit remaining_amount cannot go negative (app-level + transaction checks)

Indexes:
- Payments by booking/tournament
Payments by payer_user_id
Credits by user_id + status

Also define (if not already elsewhere): CancellationPolicy storage (branch defines cutoff hours). If you don’t store it, agents will hardcode.
- CancellationPolicy(branch_id PK, cutoff_hours, created_at, updated_at)
## QA / Exit criteria
- Return success does NOT confirm without webhook

- Duplicate webhook does not duplicate confirmation

- Lock expiry cancels and releases slot; late successful payment does not auto-confirm (flag for manual resolution)

- OpenMatch last-spot concurrency safe (no overbooking; no overcharging)

- Credits:

- issued for amount_paid within policy

- applied partially/fully and persists remaining balance

- Evidence: recordings of payment flows + webhook logs + automated tests

---
