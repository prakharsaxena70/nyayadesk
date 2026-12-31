# ADR-0008: LLM-Assisted Source Onboarding & Follow-Up Chat Scope

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending mentor/team sign-off)

## Context
This ADR tracks two distinct open decisions:
1. **Mentor's additional engineering requirement (CDAC Project Engineer):** An LLM-assisted, reusable court-source onboarding workflow complementing the blueprint's court adapters (PDF p. 9). It does **not** replace the legal research workspace, must **not** bypass CAPTCHAs/auth/website restrictions, and must **not** claim a universal scraper works on every court portal.
2. **Follow-up chat scope (Blueprint internal tension):** PDF p. 8 lists *"Follow-up chat"* under AI Research Desk modes, while PDF p. 5 frames MVP as *"grounded Q&A/summary; later specialist modes"*.

## Part A — LLM-Assisted Source Onboarding Workflow & Proposed Config Schema

### Required 6-Step Design-Time Workflow
1. **Analyse a permitted court source** (legal basis, `robots.txt`, terms, page/PDF structure, update pattern).
2. **LLM proposes source-specific extraction config or adapter** (treated as **untrusted draft output**).
3. **Validate proposed extraction against representative samples** (metadata accuracy, page mapping, failure flags, deduplication).
4. **Require human review and approval** before activating (explicit sign-off in [../SOURCE_REGISTRY.md](../SOURCE_REGISTRY.md)).
5. **Run deterministic, auditable collection after approval** (no live LLM deciding runtime crawl actions).
6. **Monitor failures, schema/layout drift, source restrictions, and provenance** (halt & trigger re-validation on drift or blocks).

### Proposed Source Adapter Configuration Schema (YAML — Draft / TBD)
> **Declarative-only rule:** Prefer declarative YAML/JSON configs parsed by a trusted, deterministic Python runner. **Never automatically execute or `eval` LLM-generated Python code**; any custom adapter code proposed by an LLM requires manual security/code review before running.

```yaml
source_id: "example_court_id"           # stable slug matching SOURCE_REGISTRY.md
schema_version: "0.1"
status: "draft"                         # draft | validated | approved | paused | retired
proposal_origin: "llm_assisted"         # manual | llm_assisted
legal_basis_ref: "ADR-0001"
terms_snapshot_sha256: "<sha256>"       # local snapshot in /data/audit/source_terms/
access_policy:
  user_agent_env_var: "COLLECTOR_USER_AGENT"
  robots_txt_url: "https://example.gov.in/robots.txt"
  respect_robots_txt: true              # MUST be true; reviewer verifies not weakened
  request_timeout_seconds: 20
  max_concurrency: 1
  min_delay_seconds: 3
  max_requests_per_run: 25
  stop_on_http_statuses: [403, 429]
  stop_on_captcha_or_login: true        # MUST be true
discovery:
  allowed_domains: ["example.gov.in"]   # strict allowlist; prevents SSRF/off-site drift
  listing_url: "https://example.gov.in/judgments"
  pagination_rule: "<css_or_param_spec>"
extraction_rules:
  pdf_link_selector: "<selector>"
  metadata_fields:
    case_title: "<selector_or_null>"
    case_number: "<selector_or_null>"
    decision_date: "<selector_or_null>"
    citation: "<selector_or_null>"
drift_thresholds:                       # numeric values TBD after initial approved baseline run
  max_empty_listing_runs: 1
  max_null_metadata_ratio: null         # TBD in Phase 2
  max_extraction_failure_ratio: null    # TBD in Phase 2
  last_drift_check_utc: null
sample_validation:
  sample_count: 0                       # TBD in Phase 1 (e.g., 5–10 representative records)
  validation_report_ref: "<local_path>"
  passed: false
approval:
  approved_by: null                     # human reviewer name/id required before status=approved
  approved_at_utc: null
  notes: ""
```

### Indirect Prompt-Injection Security Review Checklist (Mandatory Before Approval)
Because external court webpage HTML/PDF text fed to an LLM during onboarding is **untrusted input**, a human reviewer must verify the LLM-proposed config/code:
- [ ] Does **not** weaken or disable `respect_robots_txt`, `stop_on_captcha_or_login`, `request_timeout_seconds`, rate limits, or `max_requests_per_run`.
- [ ] Restricts `allowed_domains` strictly to the approved official court host(s) (no unexpected redirects/egress/SSRF).
- [ ] Contains no arbitrary shell commands, credential handling, CAPTCHA/anti-bot evasion, or obfuscated selectors/code.
- [ ] Uses declarative YAML/JSON parsed by trusted code — no auto-executed or `eval`'d LLM-generated Python.
- [ ] Maps missing metadata safely to `null` instead of hallucinating static values.

### Drift & Failure Monitoring Signals
- Sudden spike in empty/null metadata fields or HTTP `403`/`429`/redirect/CAPTCHA hits.
- Change in PDF link match count (e.g., 0 links returned on a previously populated listing page).
- Rise in extraction failures / empty text ratio vs. prior approved run baseline.
- Any drift event sets connector status to `paused` and requires re-validation + human re-approval.

## Part B — Follow-Up Chat Open Decision
- **Option A:** Default **exclude** Follow-up chat from the initial demonstrator; ship reliable single-turn citation-grounded Q&A (`FR-10`) first, and add Follow-up chat in Blueprint Phase 1.
- **Option B:** Include minimal Follow-up chat inside MVP with strict session-context isolation (`user_id`-scoped), fresh re-retrieval per turn, and prohibition on citing prior assistant text as evidence.

## Decision
**Proposed / TBD.** Each independent decision below requires its own explicit approval during Phase 1 (approving one does not implicitly approve the other):
- [ ] **Part A — LLM-assisted source onboarding workflow, YAML schema, prompt-injection checklist & drift thresholds** — `Proposed / TBD`
- [ ] **Part B — Follow-up chat scope** (`Option A: default exclude` vs. `Option B: minimal MVP with per-turn re-retrieval`) — `Proposed / TBD`

## Consequences
- No LLM-proposed adapter config can run in production/capstone ingestion without `status: approved` and human reviewer metadata.
- Single-turn grounded Q&A remains the guaranteed baseline until Follow-up chat is explicitly approved.

## Validation / Revisit Trigger
- **Validation:** Controlled onboarding dry-run passes sample validation, indirect prompt-injection review checklist, and drift-halt simulation.
- **Revisit trigger:** Onboarding a second court source (Blueprint Phase 3) or user feedback requesting multi-turn follow-ups.
