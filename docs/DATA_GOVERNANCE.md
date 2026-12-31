# NyayaDesk — Data Governance & Compliance Policy

> **Document Status:** Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off — aligned to authoritative draft blueprint pp. 11–12 and CDAC mentor addition). Applies immediately to all future source evaluation, collection, storage, processing, analytics, and RAG work.

## 1. Guiding Principle

NyayaDesk is an **evidence-first and compliance-first** research workspace. No dataset size target, feature deadline, or capstone milestone justifies bypassing legal, technical, or ethical access boundaries.

## 2. Court-Source Provenance

Every judgment or document entering the **Bronze** layer must carry verifiable provenance:

- `ingestion_event_id`: Unique append-only identifier for the specific fetch or local import event.
- `artifact_id`: Content-addressed identifier derived from the raw file's `sha256` hash (links duplicate fetch events to one immutable artifact).
- `source_id`: Stable identifier linking to an entry in the approved source registry.
- `source_url_or_ref`: Exact download URL, archive path, or open dataset identifier and version.
- `retrieved_at_utc`: ISO-8601 UTC timestamp of acquisition.
- `sha256`: Cryptographic hash of the immutable raw artifact.
- `byte_size` and `content_type`: Basic integrity metadata.
- `license_or_terms_note`: Summary reference to the governing license, public-domain status, or terms reviewed at ingestion time.
- `batch_id`: Run identifier linking the artifact to the specific collector execution log.

Derived records in **Silver** and **Gold** must preserve foreign keys (`artifact_id`, `document_id`, `page_id`, `passage_id`) and text normalization provenance (`extractor_version`, `normalization_version`, `normalized_text_sha256`) back to Bronze so any citation surfaced to a user is auditable end to end.

## 3. Data Licensing & Access Restrictions

> **Important:** Availability of a document on a public webpage does **not** automatically imply unrestricted automated scraping or redistribution rights.

Before approving any source in Phase 1:

1. **Verify legal basis & Indian statutory obligations:** Confirm whether the source comprises primary court judgments eligible for research use or an open dataset with an explicit license (e.g., Creative Commons, Open Government License, or equivalent terms). In Phase 1, explicitly verify applicable **Indian legal reproduction rules and data-protection obligations** directly against primary statutory text or authoritative legal guidance — do not assume permissions or exemptions without checking.
2. **Distinguish primary text from editorial additions:** Headnotes, proprietary publisher summaries, commercial annotations, and copyrighted commentary must **not** be ingested or redistributed without explicit authorization.
3. **Check redistribution limits:** While the capstone repository is private and raw data stays out of Git, any future sharing or public demo must confirm redistribution rights for both raw files and substantive excerpts.
4. **No unsupported API assumptions:** Do not assume an Indian court portal exposes a public API until verified from official documentation or direct lawful inspection.

## 4. `robots.txt` and Website Terms Compliance

For any web-based source evaluated for automated retrieval:

- Inspect the site's `robots.txt` and Terms of Use / Privacy Policy before writing a collector. **Note (Blueprint p. 11):** `robots.txt` alone is **not** legal permission to scrape or redistribute content.
- **Audit evidence storage (do not commit Terms HTML):** Store raw fetched `robots.txt` or Terms snapshots locally inside the ignored directory `/data/audit/source_terms/` (never committed to Git, avoiding accidental redistribution of copyrighted webpage HTML). Commit only a concise **compliance summary record** in [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md) or `ADR-0001` noting: source URL, UTC retrieval timestamp, local snapshot `sha256`, relevant `Disallow`/`Crawl-delay`/terms summary, approval status, and reviewer sign-off.
- Honor all `Disallow`, `Crawl-delay`, and user-agent directives.
- Identify automated requests honestly using a descriptive `User-Agent` (configured via `COLLECTOR_USER_AGENT` in local `.env`).
- If a site prohibits automated scraping or requires explicit permission, **do not scrape it**. Seek an authorized bulk download, official channel, or compliant open dataset instead.

## 5. Rate Limiting & Operational Courtesy

Any approved HTTP collector must implement conservative defaults:

- Single-threaded or strictly bounded concurrency (default: `1` concurrent request during capstone).
- Configurable minimum delay between requests (placeholder baseline in `.env.example`: `3` seconds; increase if required by `Crawl-delay` or site behavior).
- Bounded per-run request cap (`COLLECTOR_MAX_REQUESTS_PER_RUN`) so a bug cannot hammer a public judicial server.
- Explicit request timeouts and conservative backoff; **stop immediately** on repeated `5xx`, `429 Too Many Requests`, or `403 Forbidden` responses.

## 6. No CAPTCHA or Authentication Bypass

The following actions are **strictly prohibited** across all NyayaDesk code, scripts, and tooling:

- Solving, outsourcing, or automating CAPTCHAs, proof-of-work gates, or anti-bot challenges (e.g., Turnstile, reCAPTCHA, hCaptcha).
- Circumventing authentication walls, session checks, IP blocks, paywalls, or geo-restrictions.
- Spoofing browser fingerprints or disguising automated traffic to evade site controls.
- Accessing undocumented or private backend endpoints without authorization.

If a target resource introduces a CAPTCHA, login requirement, or access block, the collector must **log the block and stop**.

This rule applies equally to the **LLM-assisted source onboarding workflow** (mentor addition, `ADR-0008`): the LLM may only propose configs/adapters for permitted sources and must **never** generate, suggest, or execute autonomous CAPTCHA, authentication, rate-limit, or access-control bypasses. Human review must specifically check for **indirect prompt injection** from untrusted source HTML trying to weaken `robots.txt`, rate limits, domain allowlists, or stop-on-block rules.

## 7. Data Quality, Deduplication & Auditability

- **Preserve raw evidence (with exceptional compliance override):** During normal pipeline operations, never overwrite or delete original Bronze artifacts during cleaning or deduplication. Removal of Bronze data is permitted **only** as an exceptional compliance/takedown override (see §8.2 and §9), and must be recorded in an audit log entry.
- **Separate raw from curated:** Track extraction status, parser versions, and quality flags explicitly in Silver.
- **Transparent deduplication:** Deduplicate exact file hashes (`sha256`) and logical/normalized judgment duplicates in Silver/Gold while retaining lineage links to all duplicate Bronze artifacts.
- **Quarantine, don't conceal:** Unparseable, encrypted, truncated, or image-only PDFs are logged to quarantine with explicit reasons rather than silently dropped.
- **No fabricated records:** Never invent mock court judgments, placeholder citations, or synthetic benchmark results and present them as real legal data.
- **Deterministic passage lineage:** Re-running processing with the same code and config must reproduce stable identifiers (`document_id`, `page_id`, `passage_id`) and reconcilable record counts across Bronze, Silver, and Gold.
- **No unvalidated legal-status or outcome claims (Blueprint pp. 11–12):** Do not label a judgment "current", "binding", or "good law" without reliable data and a validated process. Do not mix interim orders, settlements, withdrawals, and procedural disposals with final merits outcomes without a validated outcome taxonomy (**outcome taxonomy status: pending**).
- **Untrusted document & HTML input (Blueprint p. 8):** Extracted judgment text (RAG) **and** fetched court HTML/pages (LLM-assisted onboarding) are untrusted input and must never override LLM system instructions or trigger unauthorized tools.

## 8. Protection of Secrets & Personal Information

### 8.1 Secrets Management
- API keys, tokens, credentials, and private emails must **never** be committed to Git, embedded in source code, or written to documentation/logs.
- `.env` and credential files are blocked via `.gitignore`; only placeholder values appear in `.env.example`.
- Rotate any secret immediately if accidental exposure is suspected.

### 8.2 Personal Information & Sensitive Court Content
Even public court judgments may contain sensitive personal details (e.g., names of minors, victims of sexual offenses, matrimonial litigants, medical details, residential addresses, phone numbers, or identity numbers):

- **Data minimization:** Ingest only the subset of judgments needed for the research scope. Where feasible, prefer anonymization-compliant or non-sensitive benchmark subsets (e.g., constitutional/public-law/commercial matters) during initial development and demos.
- **Respect anonymization orders:** Do not attempt to re-identify redacted parties or publish personal data outside lawful court records.
- **Mandatory external API privacy review (hard gate):** **Before** sending any judgment text or passage to a third-party embedding or LLM API, complete and record a privacy review in `ADR-0005` covering: (a) provider data-retention, logging, and model-training terms; (b) likelihood of sensitive personal data in the selected corpus; and (c) required mitigation (corpus filtering, lightweight PII redaction, or switching to local-only processing). External API calls must not be enabled on real judgment text until this gate is signed off.
- **App & search isolation (security baseline):** Private user data (folders, notes, saved items, search history, AI messages) stays strictly in **PostgreSQL** scoped by `user_id` and must **never** be indexed into shared Elasticsearch judgment/passage indexes. Hash passwords with **Argon2id** or **bcrypt**; restrict `CORS_ALLOWED_ORIGINS`; enforce CSRF protection if using cookies; serve original PDFs strictly via server-side `document_id` lookup (never client file paths).
- **Local storage hygiene:** Keep raw corpora, intermediate text, and vector stores exclusively inside ignored local paths under `C:\dev\nyayadesk`. Do not sync raw corpora to public buckets or unrelated repositories.
- **Exceptional deletion / takedown handling:** If a source license changes, a court issues a redaction/takedown notice, or restricted/unlawful data is ingested accidentally, execute a **compliance purge override**: remove the affected artifacts from Bronze, derived Silver/Gold tables, and rebuilt indexes; record a concise non-sensitive purge log (`batch_id`/`artifact_id`, reason, UTC timestamp, scope removed) without retaining the purged personal data.

## 9. Incident & Compliance Escalation

If an ingestion run encounters unexpected errors, sensitive unredacted data, terms changes, or suspected secret exposure:

1. **Stop** the affected script/pipeline immediately.
2. **Quarantine** the affected batch (do not promote to Gold/index).
3. **Document** what happened and what source/file was involved.
4. **Remediate** (remove/purge restricted data, rotate credentials, update source registry) before resuming.
