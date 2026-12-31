# ADR-0007: MVP UI, Authentication & Screen Scope (`Next.js + TypeScript`)

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending timeline and security decisions)

## Context
Blueprint pp. 4–6, 11, 13 define an authenticated **Next.js + TypeScript** frontend backed by **FastAPI + PostgreSQL** covering: Landing, Authentication, Role onboarding, Home dashboard (recent activity), Global search, Judgment Library + original PDF viewer (navigating to cited page where supported), AI Research Desk, My Workspace (folders/bookmarks/notes), History, CaseLens descriptive charts, Admin run logs, and Help & trust limitations/feedback.

Three open decisions need explicit sign-off before Day 6 implementation:
1. **Compare authorities** (Blueprint p. 5 lists selected-case comparison as MVP; Blueprint p. 13 omits it from the 7-day build table).
2. **Authentication mechanism** (signed JWT vs. server-side HTTP-only session cookie) and **password reset** scope (no SMTP server exists in local MVP `.env.example`).
3. **Timeline vs. UI scope** (7-day demonstrator vs. staged 2–3 week build — see `DEVELOPMENT_ROADMAP.md` §1).

## Options Considered

### Screen Scope: Compare authorities
- **Option A:** Include minimal selected-case side-by-side comparison in MVP (matches Blueprint p. 5).
- **Option B:** Default exclude from initial demonstrator; move to Blueprint Phase 1 (matches Blueprint p. 13).

### Auth Mechanism
- **Option A:** Server-side opaque sessions via `HttpOnly`, `SameSite=Lax` cookies (+ CSRF protection for state-changing endpoints).
- **Option B:** Short-lived JWT access tokens (+ revocation/logout handling and explicit storage strategy avoiding unsafe `localStorage` risks where possible).

### Password Reset (Local MVP)
- **Option A:** Defer email-based password reset post-MVP (until SMTP/email provider is configured); note explicitly in UI/docs.
- **Option B:** Provide CLI/local-admin dev reset script only (never expose unauthenticated HTTP reset endpoint).

## Decision
**Proposed / TBD.**
- **Baseline security controls (mandatory regardless of auth option):** Password hashing with **Argon2id** or **bcrypt**; strict `CORS_ALLOWED_ORIGINS` allowlist; CSRF protection if cookie auth is chosen; strict server-side `user_id` scoping on all private objects; separate server-side **`is_admin` / operator privilege flag** protecting `/admin/*` endpoints (distinct from research persona roles `Student`/`Advocate`/`Researcher`/`Faculty`/`General learner`, and never client-writable); safe server-side PDF streaming strictly by `document_id` lookup (never client-supplied filesystem paths).
- **Open items awaiting separate explicit approval during Phase 1 (do not bundle into a single implied approval):**
  - [ ] **Compare authorities scope** (`Option A` vs. `Option B`) — `Proposed / TBD`
  - [ ] **Authentication mechanism** (`Option A: HttpOnly cookie` vs. `Option B: JWT`) — `Proposed / TBD`
  - [ ] **Password-reset scope** (`Option A: deferred` vs. `Option B: CLI/local-admin dev script`) — `Proposed / TBD`

## Consequences
- UI screen priority protects core workspace loop (Auth → Search → PDF Verification → AI Research Desk → Save/History → CaseLens) plus minimal Dashboard, Admin run logs, and Help & trust limitations/feedback views.
- No fake "email sent" password reset UI should be shown without a real delivery backend.

## Validation / Revisit Trigger
- **Validation:** End-to-end authenticated journey passes; `User A` cannot read/write/delete `User B`'s private data; PDF path-traversal test fails closed; non-AI workflows work with LLM disabled.
- **Revisit trigger:** External hosting/deployment, SSO/MFA, or team/sharing features (Blueprint Phases 2–4).
