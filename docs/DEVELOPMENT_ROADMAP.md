# NyayaDesk — Development Roadmap

> **Document Status:** Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off — aligned to Blueprint pp. 13–15, 18 and CDAC mentor addition). **Timeline decision unresolved:** seven-day demonstrator vs. staged 2–3 week MVP pending mentor/owner agreement. All implementation phases require approval before execution.

## 1. Blueprint Seven-Day Execution Sequence (Conditional on Access, Setup & Timeline Decision)

| Day / Phase | Workstream | Key Deliverables / Exit Evidence | Owner (TBD) | Dependencies |
| --- | --- | --- | --- | --- |
| **Phase 0 (Completed)** | Documentation foundation, baseline commits (`9ce8b36`, `01e62e5`), audit remediation | Committed docs + [PRODUCT_BLUEPRINT_ALIGNMENT.md](PRODUCT_BLUEPRINT_ALIGNMENT.md), [API_CONTRACTS.md](API_CONTRACTS.md), [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md), `ADR-0001`–`ADR-0008` drafts; `reference/` PDF ignored. | TBD | Review & approval *(current gate)*. |
| **Day 1 — Phase 1** | Source audit (**Delhi High Court proposed**), terms/access & Indian legal reproduction/data-protection check, freeze [API_CONTRACTS.md](API_CONTRACTS.md), env & RAM/disk measurement, finalize `ADR-0001`–`ADR-0008` *(incl. Go/No-Go triggers & timeline decision)* | Source decision (`ADR-0001`), sample records, compliance summary ([SOURCE_REGISTRY.md](SOURCE_REGISTRY.md)), hardware measurements recorded, contracts frozen. | TBD | Phase 0 review approved. |
| **Day 2 — Phase 2** | Acquisition adapter (human-approved config if LLM-assisted), PDF download, incremental fetch, raw metadata, retries & provenance | Repeatable deterministic ingestion run, immutable Bronze artifacts (`artifact_id` + `ingestion_event_id`), ingestion logs. | TBD | Day 1 source & `ADR-0001`/`ADR-0008`. |
| **Day 3 — Phase 3** | PDF extraction (`PyMuPDF`/`pdfplumber`; OCR fallback flagged), page records, normalisation, deduplication, Parquet Silver/Gold zones | Quality report: pages, failures, metadata checks, reconciliation counts (Bronze → Silver → Gold). | TBD | Day 2 Bronze batch & `ADR-0003`. |
| **Day 4 — Phase 4** | Passage structuring (stable `document_id`/page locator/`passage_id`, nullable `para_start`/`para_end`, offsets per `ADR-0004`), embeddings, **Elasticsearch** indexing & hybrid retrieval | Reviewed query set, stable `passage_id`, reproducible index build. | TBD | Day 3 Parquet outputs & `ADR-0004`/`ADR-0006`. |
| **Day 5 — Phase 5** | **LangChain** RAG, untrusted-input prompts, structural citation validation, human claim-support spot-check & abstention | Grounded responses, unanswerable query tests (100% abstention target), `ADR-0005` privacy gate completed if external API used. | TBD | Day 4 Elasticsearch index & `ADR-0005`. |
| **Day 6 — Phase 6** | **FastAPI + PostgreSQL + Next.js**: basic login/profile, **Home dashboard** (recent activity), search, judgment/PDF viewer (cited page nav), AI Research Desk, basic history/save & user isolation, **Admin** run logs view | One authenticated end-to-end journey + `User A` cannot access `User B`'s private data; run logs visible. | TBD | Day 5 RAG API & [API_CONTRACTS.md](API_CONTRACTS.md). |
| **Day 7 — Phase 7** | **CaseLens** descriptive charts (sample size/date range/coverage/limitations), **Help & trust** limitations/feedback page, integration, QA, docs & demo | Demo, limitations/feedback visible, manually reviewed evaluation report, handover & clean `git status`. | TBD | Day 6 authenticated end-to-end journey. |

> **Unresolved timeline & team-size decision:** Blueprint p. 14 assumes a four-person workstream model (Product, Data/Lake, Search/AI, App/UX + Shared QA). Choosing between a **7-day demonstrator target** (with cut-lines below) and a **staged 2–3 week MVP build** for a single primary developer remains **pending mentor/owner agreement**. Do not downgrade `MUST` requirements silently without explicit approval.

### Explicit MVP Cut-Lines (If Behind Schedule or Resource-Constrained)

1. **Default excluded / open decisions (pending explicit approval to pull in):** **Compare authorities** (`ADR-0007`, Blueprint p. 5 vs. p. 13) and **Follow-up chat** (`ADR-0008`, Blueprint p. 8 vs. p. 5).
2. **Simplify if approved:** Keep **Home dashboard**, **Admin run logs**, and **Help & trust limitations/feedback** as minimal/lightweight views while preserving core `MUST` contracts; defer optional `FR-14`/`FR-15` and hybrid RRF tuning beyond simplest validated baseline; pause non-essential containers when low on RAM/disk.
3. **Never cut:** Source compliance/terms audit & privacy gate, Bronze→Silver→Gold provenance (`artifact_id`, `ingestion_event_id`, `document_id`, `page_id`, `passage_id`), user-isolation auth check, structural citation-ID validation, abstention on insufficient evidence, CaseLens limitations/no-predictions rule, and manually reviewed evaluation set.

### Post-Capstone Evolution (Blueprint p. 15)
- **Blueprint Phase 1 — Reliable workspace:** Better ranking, richer folders/notes, case comparison, exportable briefs, tutorial, profile/settings.
- **Blueprint Phase 2 — Professional workflows:** Advocate workspace, researcher notebook, sharing, verified case portfolio, alerts, client-safe reports.
- **Blueprint Phase 3 — Coverage & intelligence:** More court connectors, citation graph, Legal Pulse, expanded analytics & carefully evaluated ML.
- **Blueprint Phase 4 — Commercial platform:** Institutional accounts, billing, administration, support, monitoring & governance.

## 2. Testing & Validation Checkpoints

Each phase ends with an explicit pass/fail checkpoint before moving on:

- **Checkpoint 0 (Phase 0 — current):** Foundation/alignment docs, `ADR-0001`–`ADR-0008` drafts, `API_CONTRACTS.md`, and `SOURCE_REGISTRY.md` internally consistent; no secrets; `.gitignore` verified; reference PDF untracked/ignored.
- **Checkpoint 1 (End of Day 1):** Delhi High Court (or fallback) legality/terms reviewed with zero CAPTCHA/auth bypass; exact RAM, Python version, and free disk measured with Go/No-Go triggers recorded in `ADR-0002`/`ADR-0006`; `ADR-0001`–`ADR-0008` accepted; timeline/ownership decision recorded; [API_CONTRACTS.md](API_CONTRACTS.md) frozen.
- **Checkpoint 2 (End of Day 2):** For any LLM-proposed source adapter/configuration (`FR-18`), representative sample validation and **recorded human approval** exist *before* deterministic runtime execution begins. Small raw batch lands in Bronze with valid manifest (`artifact_id` + `ingestion_event_id`); 100% SHA-256 match; second run does not create uncontrolled duplicates; zero bypass behavior.
- **Checkpoint 3 (End of Day 3):** Page-level text extracted to Parquet; failed/OCR records remain visible with processing status; duplicate detection verified; quality report reconciles `total = passed + warned + quarantined`.
- **Checkpoint 4 (End of Day 4):** Every Gold `passage_id` resolves to parent Silver `document_id`/`page_id` and Bronze checksum; Elasticsearch index builds cleanly from scratch; reviewed query set & stable `passage_id` verified.
- **Checkpoint 5 (End of Day 5):** Structural validator confirms 100% emitted `[passage_id]` citations exist in retrieved set; human review checks semantic claim support; unanswerable queries trigger abstention with zero fabricated citations.
- **Checkpoint 6 (End of Day 6):** FastAPI + PostgreSQL + Next.js core journey works end to end (incl. minimal **Home dashboard** recent activity and **Admin** ingestion/run logs view); `User A` cannot access `User B`'s private notes/folders/history; non-AI search/viewing works with LLM **and** embedding services disabled (BM25 fallback verified).
- **Checkpoint 7 (End of Day 7):** CaseLens charts display sample size, date range, source coverage, and limitations (zero win-probability predictions); **Help & trust** limitations/feedback notice visible; fresh-run reproduction check passes; `git status` clean of secrets/PDFs/datasets; demo & handover docs complete.

## 3. Key Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| **Court portal CAPTCHA, bot-blocking, or prohibitive terms** | High | High | Run Phase 1 legal/access check first; do not bypass; keep compliant open dataset import as an approved fallback path. |
| **Scanned image-only PDFs with poor/no text layer** | Medium–High | High | Measure extractable text ratio early in Phase 1/2 sample; prioritize machine-readable judgments for capstone MVP and defer heavy OCR. |
| **Disk / RAM exhaustion (`~28.8 GB` free `C:`, `16 GB` RAM)** | High | High | **Docker Compose remains the target packaging baseline**, but actual installation and concurrent container use depend on measured disk/RAM headroom in Phase 1 (apply container resource limits, avoid unneeded containers, monitor Docker/WSL2 VHDX growth and corpus size at each checkpoint). |
| **Hallucinated citations or unsupported legal claims** | High (if unguarded) | Critical | Enforce evidence threshold gate, strict untrusted-input prompt, deterministic post-generation `[passage_id]` structural validation, manual human claim-support review, and authoritative verbatim excerpts from Gold/Silver. |
| **Scope creep inside 7-day demonstrator target** | High | High | Freeze MVP core (`FastAPI + Next.js` authenticated end-to-end journey); apply explicit cut-lines (`Compare authorities`, `Follow-up chat`, `FR-14`/`FR-15`, minimal Dashboard/Admin/Help chrome) and escalate to a **staged 2–3 week build** if mentor agrees. |
| **External API cost, quota, or privacy concerns** | Medium | Medium | Evaluate API vs. local options in Phase 1 ADR; test on tiny samples first; verify provider retention terms and avoid sensitive PII where possible. |
| **Windows path/encoding quirks** | Medium | Low–Medium | Use `pathlib`, explicit `encoding="utf-8"`, and test all commands directly in Windows PowerShell. |
| **Accidental commit of secrets or legal datasets** | Low–Medium | Critical | Strict `.gitignore` from Day 0; verify with `git status` and `git check-ignore` before staging any commit. |

## 4. Resource Constraints Summary

- **Workstation:** Single Windows machine, workspace `C:\dev\nyayadesk`.
- **Storage baseline:** ~28.8 GB free on `C:` reported during Phase 0 setup (re-check exact free space in Phase 1 before installing packages or downloading models/data).
- **Storage & memory allocation (separate budgets — numeric limits pending Phase 1 measurement):**
  - **Workspace & corpus footprint (tracked separately):** Python `.venv`, pip/wheel download cache, Bronze/Silver/Gold Parquet corpus (incl. `/data/audit/`), Next.js `node_modules`, and small local embedding model cache — **exact ceiling TBD after Phase 1 measurement**.
  - **Docker / WSL2 & service footprint (tracked separately):** Docker images, Elasticsearch/PostgreSQL volumes, and WSL2 virtual disk growth — **actual installation and concurrent runtime use TBD pending Phase 1 disk and 16 GB RAM checks**.
  - **RAM guardrail (Blueprint p. 10):** Avoid running multiple memory-heavy services concurrently on a 16 GB RAM machine; measure Docker Compose container limits before Day 4/6.
- **Time budget:** Seven-day demonstrator target (pending mentor agreement); a **staged 2–3 week build** may be more realistic for a single developer delivering the full target stack.
