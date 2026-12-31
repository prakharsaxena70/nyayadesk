# ADR-0001: Primary Judgment Source & Legal Access Basis

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending execution and approval)

## Context
NyayaDesk requires one permitted, verifiable Indian court judgment source for its initial MVP corpus (Blueprint pp. 1–2, 13). Public availability on a webpage does not automatically constitute permission for automated collection or redistribution, and `robots.txt` alone is not legal permission (Blueprint p. 11).

**Delhi High Court** is proposed in the blueprint as the initial candidate, **subject to legal and access validation**. No portal API, scraping permission, or dataset license has been verified yet.

## Options Considered

### Option A: Official Delhi High Court public judgment portal (direct compliant fetch)
- **Pros:** Matches blueprint proposal; primary authoritative source; realistic court-document formatting for testing extraction and provenance.
- **Cons:** Potential Terms of Use restrictions, `robots.txt` limits, CAPTCHA/anti-bot gates, dynamic layout changes, and unknown PDF scan ratio.

### Option B: Legally redistributable open Indian judgment dataset (fallback)
- **Pros:** Explicit license (to be verified), reproducible bulk import without hammering a judicial portal, avoids live scraping breakage during the capstone window.
- **Cons:** Must verify primary-source provenance, licensing, absence of copyrighted headnotes/editorial commentary, and currency/coverage limits.

## Decision
**Proposed / TBD.** Not yet decided. Do not begin automated collection until:
1. Applicable Indian legal reproduction rules and data-protection obligations are verified against primary statutory text or authoritative legal guidance.
2. Source Terms of Use, Privacy Policy, and `robots.txt` are reviewed (raw HTML/`robots.txt` snapshots stored locally in ignored `/data/audit/source_terms/` — never committed).
3. Presence or absence of CAPTCHA/login gates and PDF text-layer quality are checked manually on a small lawful sample.
4. Compliance summary and explicit reviewer sign-off are recorded in [../SOURCE_REGISTRY.md](../SOURCE_REGISTRY.md) and this ADR is updated to `Accepted`.

## Consequences
- Zero unapproved collection scripts will run before this ADR is accepted.
- If Delhi High Court restricts automated access or requires CAPTCHA bypass, NyayaDesk must **stop and pivot to Option B** (never bypass access controls).

## Validation / Revisit Trigger
- **Validation:** Completed entry in [../SOURCE_REGISTRY.md](../SOURCE_REGISTRY.md) with URL, UTC review timestamp, local snapshot SHA-256, legal/terms summary, and explicit human approval.
- **Revisit trigger:** Terms/access change, new CAPTCHA/login gate, HTTP `403`/`429` blocks, or decision to add a second court source (Blueprint Phase 3).
