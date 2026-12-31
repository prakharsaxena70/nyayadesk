# NyayaDesk — Source Registry (Template)

> **Document Status:** Template — Phase 1 Pending. **No court source is approved yet.** Do not run automated ingestion against any source until its entry reaches `status: approved` with verified legal/terms review and human sign-off (`DATA_GOVERNANCE.md` §§2–4, `ADR-0001`).

## Governance Rules
- Store raw fetched `robots.txt`, Terms of Use, or Privacy Policy HTML locally inside the **ignored** folder `/data/audit/source_terms/` — **never commit raw Terms HTML**.
- Commit **only** the concise compliance summary record below (URL, UTC timestamp, local snapshot SHA-256, key restrictions, sign-off).
- Remember: **`robots.txt` alone is not legal permission** to scrape or redistribute content (Blueprint p. 11).

## Registry Table

| `source_id` | Name / Court | URL / Origin | Access Method | Legal / Terms & Indian Statutory Check | `robots.txt` & Anti-Bot Check | Local Snapshot SHA-256 | Adapter Config (`ADR-0008`) | Status | Reviewed By / UTC Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `delhi_hc_proposed` | Delhi High Court *(Blueprint proposed candidate)* | `TBD — verify official URL in Phase 1` | `TBD (HTTP vs. open dataset fallback)` | **UNVERIFIED** — check Terms, primary-judgment reproduction rules, and data-protection obligations. | **UNVERIFIED** — check `robots.txt`, CAPTCHA, login walls, rate limits. | `TBD` | `TBD` | **`PENDING AUDIT`** | `None yet` |

## Per-Source Entry Template (Copy for Each Evaluated Source)

```markdown
### Source: `<source_id>`
- **Display Name:**
- **Origin / Official URL:**
- **Access Method:** `http_adapter` | `open_dataset_import` | `manual_sample`
- **Status:** `pending_audit` | `rejected_blocked` | `approved` | `paused_drift` | `retired`
- **Legal Basis & Terms Summary:** (No copyrighted headnotes/editorial additions; verify applicable Indian legal reproduction & data-protection obligations.)
- **`robots.txt` URL (`robots_txt_url`):** `https://<approved-domain>/robots.txt` (or `N/A — offline open dataset import`)
- **`robots.txt` Summary:** (`Disallow`, `Crawl-delay`, `User-Agent` notes; checked UTC timestamp)
- **CAPTCHA / Login / Paywall Present?:** `yes` (STOP — do not bypass) | `no` | `unverified`
- **Local Audit Snapshot Path:** `/data/audit/source_terms/<source_id>_<yyyymmdd>.*` (ignored by Git)
- **Local Audit Snapshot SHA-256:**
- **Rate-Limit Policy:** concurrency=`1`, min_delay=`3s+`, max_requests_per_run=`25` (or stricter)
- **Redistribution / Attribution Notes:**
- **Onboarding Proposal Origin:** `manual` | `llm_assisted` (if LLM-assisted, attach `ADR-0008` checklist & sample validation result)
- **Human Sign-Off:** `<reviewer name/id>` | `<UTC ISO-8601 timestamp>`
- **ADR Reference:** `ADR-0001`
- **Last Drift / Health Check (UTC):**
```

## Change & Drift Log

| UTC Date | `source_id` | Event | Action Taken | By |
| --- | --- | --- | --- | --- |
| *(None yet)* | — | — | — | — |
