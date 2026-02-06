# Phase 5 — Booking core without payments (availability engine + OpenMatch base)
## Goal: Build the booking engine end-to-end without PSP dependency.
## In-scope
- Booking UX (as specified):

- choose court type (indoor/outdoor)

- choose date

- show hour blocks within OperatingHours

- selection assigns a random available court of that type (no court picking)

- confirm booking

- Booking states:

- REQUESTED → CONFIRMED (no payment yet; confirm immediately for MVP phase)

- OPEN_MATCH base:

- create open match with open slots available (0–3)

- OpenMatch listing shows reserved count

- Full matches hidden from listing

- BookingParticipant:

- creator reserves spots_reserved
- joiner can reserve 1–3 spots
- enforce total spots ≤ 4 (transaction-safe)

## Out-of-scope
- PSP payments and credits
- Tournament module

## Deliverables
- Booking creation flow working
- Open match discovery and join flow working
- Basic cancellation (no credits yet)

## Data Contract additions (Booking core without payments)
Add:
- Booking (FK → Branch, Court, User)
- OpenMatch (PK/FK booking_id)
- BookingParticipant (PK booking_id + user_id)

Constraints (explicit):
- No overlapping bookings for the same court/time (implementation via constraint or transaction logic—document which you want)
- Sum of reserved spots per booking ≤ 4 (transaction-level constraint)
- booking_type enum values fixed

Indexes:
- booking search: (branch_id, date, start_time)
- court availability: (court_id, date, start_time)
- participants: (booking_id), (user_id)
## QA / Exit criteria
- No overlapping bookings for same court/time

- Court assignment respects court type and status

- OpenMatch never exceeds 4 reserved spots (concurrency test)

- PRIVATE bookings never appear in open match listings

- Evidence: E2E recording (create booking + create open match + join open match)

---
