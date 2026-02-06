# Phase 4 — Club home feed + announcements + highlights + base i18n (HE/EN)
## Goal: Provide engagement surface and club communication before transactions.
## In-scope
- Player Home (branch-scoped by BranchContext):

- published posts/announcements list

- highlights list

- Admin:

- create/edit post (DRAFT/PUBLISHED)

- publish/unpublish

- HE/EN UI language toggle (RTL/LTR correctness)

## Out-of-scope
- Booking, tournaments, payments

## Deliverables
- Home page per branch

- Admin post editor

- i18n foundation (strings + layout support)

## Data Contract additions (Home feed + posts + highlights + i18n base)
Add:
- Post/Announcement (FK → Branch)

- Highlight (FK → Branch)

If you’re doing “AI translates admin post”, choose one explicit storage design now:
- Store per-language fields (recommended for deterministic display):

- Post.content_original, Post.language_original
- Post.content_en, Post.content_he
- Post.translation_status
 Or introduce PostTranslation(post_id, lang, content, status).

If you don’t pick this, the agent will invent it.
## QA / Exit criteria
- Draft posts are never visible to players

- BranchContext changes the feed content

- HE/EN toggle doesn’t break layout (RTL/LTR)

- Evidence: recordings in both languages + screenshots

---
