# NyayaDesk — Product Blueprint Alignment

> **Document Status:** Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off). Created after reviewing all **18 pages** of the authoritative local reference `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (untracked/ignored via `.gitignore`). Nothing described here is implemented yet, and no final approvals are invented.

## 1. Document Authority & Decision Hierarchy

When documents disagree, resolve conflicts in this order:

1. **Authoritative draft product blueprint (awaiting final sign-off):** `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (dated 31 December 2026; awaiting final formal sign-off as noted on PDF pp. 1, 16, 18).
2. **Recorded mentor-approved additions and decisions:** Specifically, the CDAC Project Engineer's additional requirement for an LLM-assisted, reusable court-source onboarding workflow (see §5 below). Do not add unrecorded instructions.
3. **Project requirements:** [REQUIREMENTS.md](REQUIREMENTS.md) (functional, non-functional, acceptance criteria, and explicitly unverified items).
4. **Architecture, governance, and delivery documentation:** [ARCHITECTURE.md](ARCHITECTURE.md), [DATA_GOVERNANCE.md](DATA_GOVERNANCE.md), [DEVELOPMENT_ROADMAP.md](DEVELOPMENT_ROADMAP.md), [API_CONTRACTS.md](API_CONTRACTS.md), [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md), and ADRs in [decisions/README.md](decisions/README.md).

## 2. Product Vision & What NyayaDesk Is Not

*(Blueprint pp. 1–2, 4, 7, 17)*

**NyayaDesk** is an **evidence-first Indian Legal Intelligence and Research Workspace** connecting:

**Discovery → Verification → Research → Organisation → Analytics**

It is explicitly **not** merely:
- A chatbot for uploaded PDFs (p. 2, p. 17).
- A standalone web scraper (p. 2).
- A generic RAG demonstration (p. 2, p. 17).

**Returning-user workspace loop (p. 4):**
`Sign in → dashboard shows recent matter/folder → resume search or open saved passage → compare authority → save note/report → return later through history or notification.`

**Non-negotiable principles (p. 2, p. 11):**
- Every legal answer exposes the source judgment and relevant page/passage; no invented citations.
- Search, judgment viewing, and saved research remain useful even if the LLM is unavailable.
- History, notes, and private folders are scoped to the authenticated user.
- Coverage limitations, extraction failures, and last successful source checks remain visible.
- No individual case win-probability promise in the MVP; descriptive analytics first.
- NyayaDesk is a research and information tool, not a law firm, advocate, or court, and does not provide legal advice (p. 7, p. 11).

## 3. Target Users & Role-Based Journeys

*(Blueprint pp. 2–3, 7)*

A single shared legal-data and evidence core adapts navigation, defaults, and workspace tools by role:

- **Primary (first iteration hypothesis):** LLB/LLM students and junior advocates / litigators.
- **Secondary:** PhD scholars / researchers and faculty / educators.
- **Later:** General legal learners and institutional teams.

*(Commercial pricing hypotheses on p. 3 — student tier, professional subscription, campus plan, team plan — are unvalidated hypotheses, not proven market demand or MVP features.)*

## 4. Complete Product Module Map (MVP vs. Later)

*(Blueprint pp. 5–6, 13, 17)*

| # | Module | Key Capabilities (Blueprint) | Classification | PDF Page |
| --- | --- | --- | --- | --- |
| 1 | **Identity & access** | Sign up/in/out, verification, reset, sessions, profile, roles, preferences. | **MVP:** basic auth/profile.<br>**Later:** SSO/MFA/org accounts. | pp. 4–5, 11, 13 |
| 2 | **Home dashboard** | Recent searches, viewed judgments, saved items, folders, quick actions, corpus status. | **MVP:** recent activity.<br>**Later:** personalisation. | pp. 4–5, 17 |
| 3 | **Global legal search** | Autocomplete, keyboard nav, typo tolerance, exact phrase, title/number, party, citation, judge, court, statute, issue. | **MVP:** keyword/metadata/semantic for available fields.<br>**Later:** advanced query. | pp. 4–5, 8, 13 |
| 4 | **Search result intelligence** | Snippets, matched passages, filters, sort, deduplication, relevance signals. | **MVP:** snippets/filters/pagination.<br>**Later:** ranking explainability. | pp. 5, 8 |
| 5 | **Judgment Library** | Verified metadata, original PDF viewer, page navigation, extracted text, source URL, timestamp, extraction status. | **MVP:** PDF + metadata + page text.<br>**Later:** annotations. | pp. 4–5, 13, 17 |
| 6 | **AI Research Desk** | Ask, explain, summarise, extract issues/holdings, authorities, case brief, follow-ups. | **MVP:** grounded Q&A/summary.<br>**Later:** specialist modes (see Open Tension §8 on follow-up chat). | pp. 4–5, 8, 13 |
| 7 | **Compare authorities** | Side-by-side facts, issues, holdings, treatment, court/date, passages. | **MVP (per p. 5):** selected-case comparison *(not itemized in p. 13 7-day table — see §8)*.<br>**Later:** treatment graph. | pp. 5, 8, 13 |
| 8 | **My Workspace** | Projects/matter folders, saved judgments/passages, notes, tags, bookmarks, exports. | **MVP:** folders/bookmarks/notes.<br>**Later:** private uploads/team sharing. | pp. 4–5, 13, 17 |
| 9 | **History & continuity** | Search, AI, and document history; reopen, rename, delete; timestamps. | **MVP:** per-user history.<br>**Later:** advanced filters/retention. | pp. 4–5, 8, 13 |
| 10 | **CaseLens analytics** | Court/year/issue distributions, validated outcomes if labelled, timelines, citation stats, clusters, coverage. | **MVP:** descriptive charts w/ sample size & coverage.<br>**Later:** validated ML (no win-probability in MVP). | pp. 4–5, 12–13 |
| 11 | **Admin & operations** | Connector health, ingestion runs, failed PDFs, index status, support, audit events. | **MVP:** run logs.<br>**Later:** admin console. | pp. 6, 17 |
| 12 | **Help & trust** | Tutorial, FAQ, glossary, limitations, feedback, source coverage page. | **MVP:** limitations/feedback.<br>**Later:** help centre. | pp. 6, 17 |
| 13 | **Student Study Workspace** | Case briefs, IRAC, moot research, reading lists, flashcards/MCQs, citation practice. | **Later** | p. 5 |
| 14 | **Advocate Workspace** | Matter folders, issue-wise authorities, contrary cases, chronology, hearing prep, client reports. | **Later** (requires privacy review) | p. 5 |
| 15 | **Academic Research Workspace** | Topic explorer, judicial evolution, notebook, citation network, gap hypotheses, bibliography. | **Later** (requires reliable corpus links) | p. 5 |
| 16 | **Legal Pulse** | Curated legal/court news, categories, source links, related judgments, saved topics. | **Later** (copyright/source controls) | p. 5 |
| 17 | **Case Portfolio & alerts** | Track selected cases, verified status changes, new judgments, last checked/source. | **Later** (verified identifier matching) | p. 6 |
| 18 | **Reports & sharing** | Case brief, research memo, authority list, client-safe PDF, expiring/revocable links. | **Later** (access controls & audit) | p. 6 |
| 19 | **Notifications** | In-app/email alerts for saved cases, folders, system notices. | **Later** (opt-in & throttling) | pp. 4, 6 |
| 20 | **Plans & billing** | Free/Pro/institutional plans, usage, checkout, invoices, subscription state. | **Later** (Razorpay test mode first) | p. 6 |

**Screen inventory reference (p. 17):** Landing, Authentication, Role onboarding, Dashboard, Search, Judgment detail, AI Desk, Compare, Workspace, History, CaseLens, Settings, Admin.

## 5. Additional Engineering Requirement — Mentor's LLM-Assisted Source Onboarding

> **Provenance:** Additional engineering direction communicated by the **CDAC Project Engineer**. It **complements** the blueprint's court-adapter layer (PDF p. 9); it does **not** replace the full legal research workspace with a scraper or chatbot demo. No additional unrecorded mentor instructions are assumed.

**Required workflow (separate engineering workstream):**
1. **Analyse a permitted court source** (legal basis, `robots.txt`, terms, page/PDF structure, update pattern).
2. **LLM proposes source-specific extraction configuration or adapter** (selectors, pagination hints, metadata field mapping, error/stop patterns).
3. **Validate proposed extraction against representative samples** (check extracted metadata, page mapping, failure flags, and duplicates).
4. **Require human review and approval** before activating the configuration/adapter (recorded in source registry / ADR).
5. **Run deterministic, auditable collection after approval** (no live LLM deciding runtime crawl actions; full provenance, rate limits, immutable raw storage).
6. **Monitor failures, schema changes, source restrictions, and provenance** (re-trigger review/re-validation when layout or terms drift).

**Hard safety guardrails:**
- The LLM must **never** autonomously bypass CAPTCHAs, authentication walls, access controls, rate limits, or website restrictions.
- Do **not** claim that a universal scraper can automatically handle every Indian court portal.
- Source approval remains mandatory before collection (`DATA_GOVERNANCE.md` §§3–6).

## 6. Bounded Seven-Day MVP vs. Post-Capstone Evolution

### Seven-Day Capstone MVP Boundary (PDF p. 13 — conditional on access and setup)
- **In MVP:** One permitted court connector (**Delhi High Court proposed**, subject to access validation first); incremental fetch, raw preservation, provenance & ingestion logs; Bronze/Silver/Gold + PDF extraction + page text + Parquet; Elasticsearch lexical + vector/hybrid retrieval; LangChain RAG with judgment/page citations & abstention; FastAPI + PostgreSQL + Next.js (login, profile, search, judgment viewer, AI desk, basic history/save); basic CaseLens descriptive charts with coverage/sample size.
- **Explicitly Out of MVP:** All-India coverage or every portal; unrestricted crawling or CAPTCHA bypass; production lakehouse, Airflow, Databricks, or cluster; perfect search or complete citation graph; autonomous legal advice or zero hallucinations; billing, enterprise SSO, client portal, native mobile; **individual case win-probability predictions**.

### Post-Capstone Product Evolution (PDF p. 15)
| Blueprint Phase | Product Increment | Gate to Proceed |
| --- | --- | --- |
| **0 — Capstone MVP** | Single-source acquisition, searchable corpus, evidence-backed AI desk, basic account/history and analytics. | End-to-end workflow and source/evidence tests pass. |
| **1 — Reliable workspace** | Better ranking, folders/notes, case comparison, exportable briefs, tutorial, profile/settings. | Interviews confirm recurring workflows; privacy and quality mature. |
| **2 — Professional workflows** | Advocate matter workspace, researcher notebook, sharing, verified case portfolio, alerts, client-safe reports. | Permissions, source coverage, and reliability validated. |
| **3 — Coverage & intelligence** | More court connectors, citation graph, Legal Pulse, expanded analytics, carefully evaluated ML. | Source permissions, corpus quality, and evaluation understood. |
| **4 — Commercial platform** | Institutional accounts, billing, administration, support, monitoring, and governance. | Retention, willingness to pay, and unit economics demonstrated. |

### Product Metrics to Measure (PDF p. 15 — Definitions Only, Not Current Claims)
| Dimension | Example Metric |
| --- | --- |
| **Activation** | New users completing a first search and opening a source judgment. |
| **Research success** | Reviewed queries where relevant authority/passage is found and verified. |
| **Evidence quality** | Citation validity, page mapping accuracy, unsupported-claim rate. |
| **Retention** | Users returning to saved folders, history, or active projects. |
| **Workspace value** | Saved judgments/passages per active user; repeat folder/note use. |
| **Reliability** | Ingestion success, extraction failure, index freshness, API errors. |
| **Commercial** | Conversion, churn, support, and infrastructure/model cost per active user. |

*(Outcome taxonomy note: CaseLens outcome charts require a validated outcome taxonomy separating interim orders, settlements, withdrawals, and procedural disposals from final merits outcomes — **status: pending** real corpus inspection.)*

## 7. Target Architecture Baseline & Core Entities

*(Blueprint pp. 9–10, 14, 17–18)*

**Six target logical layers:**
1. **Source & acquisition:** Python court adapters (`Requests` + `BeautifulSoup`; `Scrapy` if crawl complexity grows; `Playwright` only if permitted/needed) + mentor-added LLM-assisted onboarding workstream.
2. **Raw/processed Data Lake:** Local filesystem Bronze/Silver/Gold; plain **Parquet** (MinIO / Delta Lake only if justified later); Pandas for small MVP (PySpark only if batch scale justifies it); `PyMuPDF`/`pdfplumber` + `Tesseract` OCR fallback.
3. **Search & retrieval:** **Elasticsearch** candidate (BM25/full-text + vector + filters + hybrid; alternatives: OpenSearch, Qdrant/Weaviate, `pgvector`; benchmark exact version/licence).
4. **AI orchestration:** **LangChain** orchestration (LlamaIndex/custom alternatives); local **Sentence Transformers** (`BGE-small`/`E5` benchmarked); LLM (no paid API required if local meets quality; external API requires mandatory privacy review); independent evidence validation service.
5. **Application services:** **FastAPI** + **PostgreSQL** (system of record for users, roles, folders, notes, sessions, history — NOT replacing lake/search).
6. **Experience & operations:** **Next.js + TypeScript**, responsive UI, admin/health views, Docker Compose with resource limits.

**Lean start discipline (pp. 9–10, 16, 18):** Do not install heavy enterprise stacks (Spark, MinIO, Airflow, Databricks) prematurely. Avoid running multiple memory-heavy services concurrently on a 16 GB RAM machine; monitor disk space on the constrained Windows host (~28.8 GB free `C:` baseline reported in Phase 0).

**Core canonical data entities (p. 17) & integration contracts (p. 14):**
`User`, `Role/preferences`, `Document` (`document_id`), `Page/passage` (`page_id`, `passage_id`), `Embedding/index`, `Search history`, `AI session/message`, `Workspace/folder`, `Saved item/note`, `Ingestion run` (`run_id`).

*(Phase 0.1 lineage refinements preserved: content-addressed `artifact_id` (`sha256`) separated from `ingestion_event_id`; nullable `para_start`/`para_end`; 0-based `char_start`/`char_end` over canonical normalized Silver text; `extractor_version` & `normalization_version`.)*

## 8. Phase 0 → PDF Traceability Matrix

| Existing Phase 0 Doc Position | Blueprint PDF Direction & Page | Required Alignment Action | Classification |
| --- | --- | --- | --- |
| Generic RAG / Q&A pipeline (`README.md`, `PROJECT_SCOPE.md`) | Complete workspace connecting Discovery → Verification → Research → Organisation → Analytics; not just PDF chatbot/scraper (pp. 1–2, 4, 17). | Reframe product definition, returning-user loop, and 20-module map. | **Product vision / MVP core** |
| "Single-user local execution"; user accounts & RBAC excluded (`PROJECT_SCOPE.md` §3) | Basic login, profile, per-user history/folders/notes, and API user-isolation check (`User A cannot read User B's data`) are **in MVP** (pp. 4–5, 11, 13). | Move basic auth/profile/per-user isolation into MVP; keep enterprise SSO/MFA/RBAC/org accounts in Later. | **MVP** |
| Generic "at least one Indian court source" (`PROJECT_SCOPE.md`, `REQUIREMENTS.md`) | **Delhi High Court proposed** as first permitted court connector, subject to access validation (pp. 1–2, 13). | Record Delhi High Court as *proposed, unverified* candidate for `ADR-0001`. | **Open decision (Phase 1)** |
| No mention of LLM-assisted source onboarding | Additional CDAC mentor engineering direction (outside PDF; complements p. 9 court adapters). | Add 6-step LLM-assisted onboarding workstream with human approval + deterministic runtime + no-bypass guardrails. | **Additional mentor requirement** |
| Tech table leans to SQLite/DuckDB + NumPy + CLI/Streamlit (`ARCHITECTURE.md`, `README.md`) | Target baseline: Parquet, Pandas/PySpark-later, PyMuPDF/pdfplumber+Tesseract, Elasticsearch, Sentence Transformers, LangChain, FastAPI, PostgreSQL, Next.js + TS, Docker Compose (pp. 9–10, 13). | Align target architecture to PDF baseline while explicitly distinguishing lean local MVP steps & hardware guardrails. | **Target baseline / Open ADR** |
| Omitted Judgment Library PDF viewer, Home dashboard, My Workspace, History, Admin run logs, Help/trust | Core workspace screens/modules in MVP slice (pp. 4–6, 13, 17). | Add to `PROJECT_SCOPE.md`, `REQUIREMENTS.md`, and `ARCHITECTURE.md`. | **MVP** |
| Omitted CaseLens analytics & win-probability policy | Descriptive CaseLens charts in MVP w/ sample size, date range, coverage, limitations; **no win-probability predictions**; don't mix interim/settlement/withdrawal with final merits outcomes (pp. 2, 5, 12–13, 18). | Add CaseLens requirements, taxonomy guardrail, and explicit decision rule. | **MVP (descriptive) / Later (ML)** |
| Missing untrusted-document prompt-injection defense | *"Treat document text as untrusted input; it cannot override system instructions or trigger tools."* (p. 8). | Add prompt-injection control to `REQUIREMENTS.md`, `ARCHITECTURE.md`, and `DATA_GOVERNANCE.md`. | **MVP** |
| Missing "not current/binding/good law" rule | *"Do not label a judgment current, binding or good law without reliable data and validated process."* (p. 11) + *"robots.txt alone is not legal permission"* (p. 11). | Add explicit rules to `DATA_GOVERNANCE.md`. | **MVP** |
| Generic Day 1–7 CLI-first roadmap (`DEVELOPMENT_ROADMAP.md`) | Conditional 7-day sequence covering source audit → Bronze → Silver/Parquet → Elasticsearch → LangChain RAG → FastAPI+Next.js → CaseLens/QA/demo (p. 13). | Align roadmap sequence with PDF p. 13 while keeping solo-dev/hardware reality, explicit cut-lines, and Phase 0 baseline milestone. | **MVP plan** |
| Internal PDF tension: Compare authorities (`p. 5` MVP vs `p. 13` omitted) | p. 5 marks selected-case comparison as MVP; p. 13 omits it from 7-day build table. | Default excluded from the initial demonstrator; **open decision under `ADR-0007`** to include only if schedule permits. | **Open decision (`ADR-0007`)** |
| Internal PDF tension: Follow-up chat (`p. 8` vs `p. 5`) | p. 8 includes Follow-up chat mode; p. 5 says MVP grounded Q&A/summary & later specialist modes. | Default excluded from the initial demonstrator; **open decision under `ADR-0008`** to include only if schedule permits. | **Open decision (`ADR-0008`)** |
| Internal PDF tension: 4-person team (`p. 14`) vs single workstation | p. 14 assumes 4-person workstreams; current repo setup is single developer workstation with ~28.8 GB free `C:` disk & RAM guardrails (p. 10). | Unresolved decision: 7-day reduced demonstrator vs. staged 2–3 week MVP build, plus explicit ownership assignment. | **Open decision / Delivery risk** |

## 9. Open Decisions & Approvals Still Required

*(Do not treat any item below as approved until recorded in `docs/decisions/`.)*

1. **Formal blueprint sign-off (PDF pp. 1, 16, 18):** Final team/CDAC approval of product definition, first segments, core screens, MVP boundary, and acceptance criteria.
2. **Delhi High Court access & legal check (`ADR-0001`):** Verify terms, `robots.txt`, CAPTCHA/login gates, Indian reproduction/data-protection obligations, and whether fallback to a compliant open dataset is needed.
3. **LLM-assisted onboarding pilot boundary (`ADR-0008`):** Which LLM/workflow drafts source adapter configs, what sample size validates them, and sign-off template for human approval.
4. **Heavy stack feasibility on local laptop (`ADR-0002`, `ADR-0006`):** Check exact RAM and free disk (`~28.8 GB` baseline) before running Elasticsearch + PostgreSQL + Next.js + Docker Compose concurrently; decide whether any component starts lighter locally.
5. **Embedding & LLM provider + privacy review (`ADR-0005`):** Local Sentence Transformers (`BGE-small`/`E5`) + local vs. API LLM, completing the mandatory pre-API privacy gate if any external provider is selected.
6. **Compare authorities & Follow-up chat MVP boundary (`ADR-0007`, `ADR-0008`):** Confirm whether either stays default-excluded from the initial demonstrator (Blueprint Phase 1) or is pulled into MVP.
7. **Timeline & ownership model (PDF p. 14):** Confirm **7-day demonstrator vs. staged 2–3 week MVP build**, and whether implementation is solo or shared across the 4 workstreams.
8. **Integration contracts & source registry ([API_CONTRACTS.md](API_CONTRACTS.md), [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md)):** Review and freeze before parallel implementation.
