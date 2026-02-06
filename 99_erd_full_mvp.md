# ERD (PUML) — Full MVP

```puml
@startuml
hide circle
skinparam linetype ortho
skinparam shadowing false

' =========================
' Tenancy & structure
' =========================
entity "Organization" as Organization {
  *id : UUID
  --
  name : string
  metadata : json
}

entity "Branch" as Branch {
  *id : UUID
  --
  organization_id : UUID <<FK>>
  name : string
  address : string
  contact : string
  branding : json
}

' =========================
' Identity & profiles
' =========================
entity "User" as User {
  *id : UUID
  --
  email : string <<unique>>
  hash_password : string
  global_role : enum(APP_ADMIN, USER)
  status : enum(active, disabled)
}

entity "UserProfile" as UserProfile {
  *user_id : UUID <<PK, FK(User.id)>>
  --
  phone : string <<unique>>
  name : string
  gender : enum
  level : decimal(2,1)  ' 1.0..5.0 step 0.5
  dominant_hand : enum
}

entity "Membership" as Membership {
  *user_id : UUID <<PK, FK(User.id)>>
  *organization_id : UUID <<PK, FK(Organization.id)>>
  --
  status : enum(ACTIVE, BLOCKED)
  membership_type : enum(NORMAL, PREMIUM)
  created_at : datetime
}

entity "OrganizationAdminAssignment" as OrgAdmin {
  *organization_id : UUID <<PK, FK(Organization.id)>>
  *user_id : UUID <<PK, FK(User.id)>>
  --
  status : enum(active, blocked)
  created_at : datetime
}

entity "BranchAdminAssignment" as BranchAdmin {
  *branch_id : UUID <<PK, FK(Branch.id)>>
  *user_id : UUID <<PK, FK(User.id)>>
  --
  status : enum(active, blocked)
  created_at : datetime
}

' =========================
' Club operations
' =========================
entity "Court" as Court {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  name : string
  type : enum(indoor, outdoor)
  status : enum(ACTIVE, MAINTENANCE, DISABLED)
  is_temporarily_locked : bool
}

entity "OperatingHours" as OperatingHours {
  *branch_id : UUID <<PK, FK(Branch.id)>>
  *weekday : int <<PK>>
  --
  open_time : time
  close_time : time
  closed_flag : bool
}

entity "PricingRule" as PricingRule {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  scope : enum(GLOBAL, COURT)
  court_id : UUID <<FK(Court.id), nullable>>
  court_type : enum(indoor, outdoor) <<nullable>>
  membership_type : enum(NORMAL, PREMIUM) <<nullable>>
  weekday : int <<nullable>>
  time_range : string <<nullable>>
  price_per_hour : decimal
}

' =========================
' Content
' =========================
entity "Post" as Post {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  type : enum
  title : string
  status : enum(DRAFT, PUBLISHED)
  published_at : datetime <<nullable>>
  ' Translation-ready fields:
  language_original : enum(he, en) <<nullable>>
  content_original : text
  content_en : text <<nullable>>
  content_he : text <<nullable>>
  translation_status : enum(NONE, PENDING, DONE, FAILED) <<nullable>>
}

entity "Highlight" as Highlight {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  media : string
  reference : string <<nullable>>
  published_at : datetime
}

' =========================
' Tournaments
' =========================
entity "Tournament" as Tournament {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  name : string
  start_date : datetime
  price : decimal
  reward : string
  min_level : decimal(2,1)
  max_level : decimal(2,1)
  allow_auto_pairing : bool
  registration_cutoff : datetime <<nullable>>
  limit : int <<nullable>>
  status : enum
}

entity "TournamentRegistration" as TournamentRegistration {
  *tournament_id : UUID <<PK, FK(Tournament.id)>>
  *user_id : UUID <<PK, FK(User.id)>>
  --
  partner_user_id : UUID <<FK(User.id), nullable>>
  looking_for_partner : bool
  status : enum(PENDING_PAYMENT, CONFIRMED, CANCELLED)
}

' =========================
' Booking & OpenMatch
' =========================
entity "Booking" as Booking {
  *id : UUID
  --
  branch_id : UUID <<FK(Branch.id)>>
  court_id : UUID <<FK(Court.id)>>
  created_by : UUID <<FK(User.id)>>
  date : date
  start_time : time
  duration : int
  booking_type : enum(PRIVATE_TRAINING, OPEN_MATCH)
  status : enum(REQUESTED, CONFIRMED, CANCELLED)
  payment_status : enum(NONE, PENDING_PAYMENT, PAID, FAILED) <<nullable>>
  price_total : decimal
  lock_expires_at : datetime <<nullable>>
  payment_intent_id : string <<nullable>>
}

entity "OpenMatch" as OpenMatch {
  *booking_id : UUID <<PK, FK(Booking.id)>>
  --
  player_slots : int  ' always 4
  status : enum(OPEN, FULL, CANCELLED)
}

entity "BookingParticipant" as BookingParticipant {
  *booking_id : UUID <<PK, FK(Booking.id)>>
  *user_id : UUID <<PK, FK(User.id)>>
  --
  spots_reserved : int  ' 1..4
  amount_due : decimal
  amount_paid : decimal
  status : enum(RESERVED, CANCELLED)
  created_at : datetime
}

' =========================
' Payments & Credits
' =========================
entity "Payment" as Payment {
  *id : UUID
  --
  booking_id : UUID <<FK(Booking.id), nullable>>
  tournament_id : UUID <<FK(Tournament.id), nullable>>
  payer_user_id : UUID <<FK(User.id)>>
  amount : decimal
  currency : string
  status : enum(PENDING, PAID, FAILED, REFUNDED)
  provider : enum(STRIPE, PAYPAL)
  provider_payment_id : string
  provider_event_id : string <<nullable>>
  idempotency_key : string <<unique>>
  created_at : datetime
}

entity "PaymentAllocation" as PaymentAllocation {
  *id : UUID
  --
  payment_id : UUID <<FK(Payment.id)>>
  allocation_type : enum(BOOKING_PARTICIPANT, TOURNAMENT_REGISTRATION)
  booking_id : UUID <<nullable>>
  booking_participant_user_id : UUID <<nullable>>
  tournament_id : UUID <<nullable>>
  tournament_user_id : UUID <<nullable>>
  amount_allocated : decimal
  created_at : datetime
}

entity "Credit" as Credit {
  *id : UUID
  --
  user_id : UUID <<FK(User.id)>>
  organization_id : UUID <<FK(Organization.id)>>
  source_type : enum(BOOKING_CANCEL, TOURNAMENT_CANCEL)
  source_id : UUID
  original_amount : decimal
  remaining_amount : decimal
  currency : string
  status : enum(ACTIVE, EXPIRED, CONSUMED, REVOKED)
  created_at : datetime
  expires_at : datetime <<nullable>>
}

entity "CreditApplication" as CreditApplication {
  *id : UUID
  --
  credit_id : UUID <<FK(Credit.id)>>
  payment_id : UUID <<FK(Payment.id)>>
  applied_amount : decimal
  created_at : datetime
}

entity "CancellationPolicy" as CancellationPolicy {
  *branch_id : UUID <<PK, FK(Branch.id)>>
  --
  cutoff_hours : int
  updated_at : datetime
}

' =========================
' Optional but recommended
' =========================
entity "AuditLog" as AuditLog {
  *id : UUID
  --
  actor_user_id : UUID <<FK(User.id)>>
  organization_id : UUID <<FK(Organization.id), nullable>>
  branch_id : UUID <<FK(Branch.id), nullable>>
  action : string
  entity_type : string
  entity_id : UUID <<nullable>>
  payload_json : json <<nullable>>
  created_at : datetime
}

entity "Notification" as Notification {
  *id : UUID
  --
  user_id : UUID <<FK(User.id)>>
  type : string
  payload_json : json
  status : enum(NEW, SENT, READ)
  created_at : datetime
  read_at : datetime <<nullable>>
}

' =========================
' Relationships
' =========================
Organization ||--o{ Branch : has
User ||--|| UserProfile : has

Organization ||--o{ Membership : has_members
User ||--o{ Membership : member_of

Organization ||--o{ OrgAdmin : org_admins
User ||--o{ OrgAdmin : assigned

Branch ||--o{ BranchAdmin : branch_admins
User ||--o{ BranchAdmin : assigned

Branch ||--o{ Court : has
Branch ||--o{ OperatingHours : defines
Branch ||--o{ PricingRule : defines
Court  ||--o{ PricingRule : overrides

Branch ||--o{ Post : publishes
Branch ||--o{ Highlight : has

Branch ||--o{ Tournament : hosts
Tournament ||--o{ TournamentRegistration : includes
User ||--o{ TournamentRegistration : registers

Branch ||--o{ Booking : receives
Court  ||--o{ Booking : booked_for
User   ||--o{ Booking : created_by

Booking ||--o| OpenMatch : may_be
Booking ||--o{ BookingParticipant : participants
User ||--o{ BookingParticipant : joins

Booking ||--o{ Payment : billed_by
Tournament ||--o{ Payment : billed_by
User ||--o{ Payment : pays

Payment ||--o{ PaymentAllocation : allocates
Credit ||--o{ CreditApplication : applied_by
Payment ||--o{ CreditApplication : uses_credit

Branch ||--|| CancellationPolicy : has

User ||--o{ AuditLog : acts
Branch ||--o{ AuditLog : logs
Organization ||--o{ AuditLog : logs

User ||--o{ Notification : receives

note right of Payment
XOR constraint:
Exactly one of booking_id or tournament_id must be non-null.
end note

note right of BookingParticipant
For OPEN_MATCH:
Sum(spots_reserved) for RESERVED participants must be <= 4.
Enforce via transaction/locking.
end note

@enduml
```
