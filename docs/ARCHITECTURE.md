# NyayaDesk — Proposed System Architecture

> **Document Status:** **PROPOSED (Not Implemented) — Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off).** Target baseline follows `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (pp. 9–10, 14, 17–18) plus the CDAC mentor's LLM-assisted source onboarding requirement. **Do not install all infrastructure at once; complete Phase 1 RAM/disk measurements (`ADR-0002`, `ADR-0006`) before launching heavy services.**

## 1. Architectural Principles

1. **Evidence-first by design:** Every retrieved answer exposes source judgment (`document_id`) and page/passage locator (`page_id`, `passage_id`) tracing back to an immutable raw artifact (`artifact_id`).
2. **Medallion Data Lake (Bronze / Silver / Gold, Parquet):** Separate raw preservation, cleaned/normalized page records, and curated retrieval/analytics datasets so reprocessing never mutates source evidence.
3. **Start lean, scale when justified:** Avoid premature enterprise complexity (no Airflow, Databricks, Spark, MinIO, or Delta Lake until scale justifies; guard 16 GB RAM and ~28.8 GB free `C:` disk baseline).
4. **Separation of system-of-record vs. retrieval:** **PostgreSQL** owns transactional user/auth/workspace/history state; **Elasticsearch** serves lexical/vector/hybrid judgment retrieval; **local Parquet lake** holds raw/processed corpora. Neither silently becomes the other's source of truth.
5. **Fail closed on compliance, security & grounding:** Halt on CAPTCHAs/access blocks; treat document text as untrusted input; isolate private data by `user_id`; abstain when evidence is insufficient.
6. **Non-AI usefulness:** Search, original PDF viewing, and saved workspace research remain functional even when the LLM is unavailable.

## 2. Target Six-Layer Architecture (Blueprint pp. 9–10)

| Layer | Target Blueprint Components | Responsibility | Lean Local Note |
| --- | --- | --- | --- |
| **1. Source & Acquisition** | Python court adapters (`Requests` + `BeautifulSoup`; `Scrapy` if needed; `Playwright` only if permitted); LLM-assisted onboarding workstream (design-time only). | Fetch permitted metadata/PDFs incrementally with provenance & retries. | One permitted source (**Delhi High Court proposed**, unverified). |
| **2. Raw / Processed Data Lake** | Local filesystem Bronze/Silver/Gold; plain **Parquet**; `PyMuPDF`/`pdfplumber`; `Tesseract` OCR fallback; Pandas. | Preserve raw PDFs, extract page text, normalize, dedupe, curate datasets. | Defer MinIO, Delta Lake, and PySpark until scale requires. |
| **3. Search & Retrieval** | **Elasticsearch** candidate (BM25/full-text, filters, vector fields, hybrid retrieval). | Index judgments/passages and return evidence with stable IDs. | Benchmark exact version/licence & RAM; alternatives: OpenSearch, Qdrant/Weaviate, `pgvector`. |
| **4. AI Orchestration** | **LangChain** orchestration; local **Sentence Transformers** (`BGE-small`/`E5` candidates); LLM; independent evidence validation service. | Retrieve, assemble untrusted-delimited context, generate cited output, validate IDs & abstention. | Local embeddings reduce API dependency; external API requires `ADR-0005` privacy gate. |
| **5. Application Services** | **FastAPI**; **PostgreSQL**; auth/session; search/RAG/workspace/history/analytics APIs. | Manage users, roles, folders, notes, history, CaseLens summaries, run logs. | Strict server-side `user_id` scoping on all private objects. |
| **6. Experience & Operations** | **Next.js + TypeScript**; responsive UI; Docker Compose with resource limits. | Landing, Auth, Dashboard, Search, Judgment/PDF viewer, AI Desk, Workspace, History, CaseLens, Settings, Admin logs. | Start with core MVP screens; avoid concurrent memory-heavy services on 16 GB RAM. |

## 3. End-to-End & Application Data Flows

```mermaid
flowchart LR
    subgraph Onboarding["Design-Time Only (Mentor Addition)"]
        MA["Analyse Permitted Source"] --> LLM["LLM Proposes Config/Adapter"] --> VAL["Validate on Samples"] --> REV["Human Review & Approval"]
    end
    REV -.->|"Approved config"| C
    S["Approved Court Source\n(Delhi HC proposed — unverified)"] --> C["Collection Layer\n(Deterministic, rate-limited)"]
    C --> B["Bronze Lake\nImmutable Raw PDFs + Manifests"]
    B --> P["Processing & Quality\n(PyMuPDF/pdfplumber, OCR flag, Dedupe)"]
    P --> Q["Quarantine / Error Log"]
    P --> Si["Silver Lake (Parquet)\nPage Text + Metadata + Provenance"]
    Si --> G["Gold Lake (Parquet)\nDocuments, Passages, Embeddings, Analytics"]
    G --> ES["Elasticsearch\n(BM25 + Vector + Hybrid)"]
    G --> CL["CaseLens Descriptive\nAnalytics Datasets"]
    U["Authenticated User\n(Next.js + TS)"] --> API["FastAPI Services"]
    API <--> PG["PostgreSQL\n(Users, Roles, Folders, Notes, History)"]
    API <--> ES
    API --> RAG["LangChain RAG\n(Untrusted Context + Evidence Gate)"]
    RAG --> EV["Structural Citation-ID Validator\n+ Abstention Check"]
    EV --> API
```

**Application data flow (Blueprint p. 9):**
`Browser → Next.js → FastAPI → PostgreSQL` (users, sessions, folders, notes, saved items, history, preferences) and `FastAPI → Elasticsearch` (search/retrieval). Original PDFs and processed Parquet data remain in the Data Lake / object store; PostgreSQL stores references and application metadata only.

## 4. Data Layers (Bronze / Silver / Gold — Local Parquet Lake)

All data layers live outside Git tracking (excluded by `.gitignore`) under a configurable `DATA_LAKE_ROOT`.

### 4.1 Bronze Layer — Immutable Raw Storage

- **Purpose:** Preserve exact retrieved artifacts as legal audit evidence so Silver/Gold can always be re-built without re-fetching from court portals.
- **Identity separation:**
  - `artifact_id`: **Content-addressed** identifier derived from the raw file's `sha256` digest (uniquely identifies identical bytes regardless of how many times they are fetched).
  - `ingestion_event_id`: **Append-only** identifier generated per fetch or local import event, referencing `artifact_id`. Re-fetching the same document records a new ingestion event (preserving full audit history) without duplicating the stored raw artifact blob.
- **Contents (proposed):**
  - Original downloaded files (e.g., PDF, HTML, JSON, or dataset snapshots), stored read-only/append-only using hash/ID-based filenames (avoiding Windows `MAX_PATH` failures from long case titles) and organized by `source_id` / batch.
  - Ingestion manifest (append-only `jsonl` or Parquet manifest table in the Bronze zone) recording: `ingestion_event_id`, `artifact_id`, `source_id`, `source_url_or_ref`, `retrieved_at_utc`, `content_type`, `byte_size`, `sha256`, `http_status` (if fetched), `license_or_terms_note`, and `batch_id`.
- **Guarantees:** Never edited in place during normal pipeline operations. (Exceptional compliance/takedown purging is governed strictly by [DATA_GOVERNANCE.md](DATA_GOVERNANCE.md).)

### 4.2 Silver Layer — Cleansed & Structured Documents

- **Purpose:** Convert raw files into clean, deduplicated, schema-validated document and page records with explicit extraction quality metadata and traceable normalization lineage.
- **Contents (proposed):**
  - Canonical extracted and normalized page-level text (`page_id`, `document_id`, `page_number`, `text`, `extraction_quality`) preserving page, section, and paragraph boundaries where technically available.
  - Normalized text provenance fields (`extractor_name`, `extractor_version`, `normalization_version`, `normalized_text_sha256`). Because whitespace, line-break, and ligature normalization alters byte/character sequences relative to a raw PDF, Silver text is traceable to the original Bronze `artifact_id` (`sha256`) **via the recorded extractor and normalization versions**, rather than claiming byte-for-byte identity with raw PDF bytes.
  - Normalized metadata fields (`document_id`, `artifact_id`, `court`, `case_title`, `case_number`, `citation`, `decision_date`, `source_id`, `language_hint`, `page_count`). Unavailable fields remain `null` — never guessed.
  - Deduplication fields (`content_hash`, `is_duplicate`, `canonical_document_id`).
  - Quality fields (`char_count`, `printable_ratio`, `quality_status`, `quality_flags`).
- **Quarantine path:** Corrupt PDFs, empty text extractions (e.g., scanned images with no text layer), or malformed encodings are routed to a quarantine report with failure reason rather than silently dropped.
- **Storage role:** Plain **Parquet** files (processed with Pandas for MVP; PySpark only if batch scale justifies). Parquet serves **document/page data lake storage**; transactional user/app records live in **PostgreSQL**, and search/retrieval indexes live in **Elasticsearch**.

### 4.3 Gold Layer — Retrieval-Ready Passages & Analytics Datasets

- **Purpose:** Serve fast, deterministic, citation-linked passage units for Elasticsearch indexing, RAG, and CaseLens descriptive analytics.
- **Contents (proposed):**
  - Passage table containing: `passage_id` (deterministic hash of `document_id` + locator + `chunking_version`), `document_id`, page locator (`page_id` if single-page, or `page_ids[]`/`start_page_id` if multi-page — **Proposed / TBD in `ADR-0004`**), `artifact_id`, `passage_index`, `page_start` (nullable), `page_end` (nullable), `para_start` (nullable), `para_end` (nullable), `section_label` (nullable), `char_start`, `char_end`, `text`, `text_sha256`, `normalization_version`, `chunking_version`.
  - **Character offset coordinate space (pending `ADR-0004`):** `char_start` and `char_end` are **0-based, end-exclusive Unicode character offsets** into either (a) the single Silver `page.text` (Option A: single-page passages) or (b) a persisted canonical document-level concatenated normalized text string (Option B: multi-page passages). Re-slicing the exact target string pinned by `normalization_version` and `normalized_text_sha256` with `[char_start:char_end]` must reproduce the Gold passage text verbatim.
  - Denormalized filter fields (e.g., `court`, `decision_year`, `case_title`, `citation`) to avoid expensive runtime joins.
  - CaseLens descriptive analytics datasets and corpus statistics snapshot (counts by court/year/status, total bytes, index build metadata, sample size, date range, limitations).
- **Guarantees:** Every Gold `passage_id` traces unambiguously back to one canonical Silver `document_id` / page record (pinned normalization version) and one content-addressed Bronze `artifact_id` (`sha256`).

## 5. Pipeline & Runtime Stages

### 5.1 Collection & Ingestion (incl. Mentor's LLM-Assisted Onboarding Workstream)
- Source adapters implement a uniform contract driven by [SOURCE_REGISTRY.md](SOURCE_REGISTRY.md) (`Delhi High Court` proposed as first candidate, unverified).
- **LLM-assisted source onboarding (separate design-time workstream — schema & checklist in `ADR-0008`):**
  1. Analyse a permitted court source (terms, `robots.txt`, DOM/PDF structure).
  2. LLM proposes source-specific extraction configuration or adapter code (treated as **untrusted draft output**).
  3. Validate extraction against representative sample judgments/pages.
  4. Require **human review and approval** before activation (including **indirect prompt-injection review** checking that untrusted source HTML did not weaken `robots.txt`, rate limits, domain allowlists, or CAPTCHA halts).
  5. Run **deterministic, auditable collection** after approval (no autonomous LLM crawl loop).
  6. Monitor failures, schema/layout drift, source restrictions, and provenance (pause & re-validate on drift).
  - *Hard constraint:* The LLM must never bypass CAPTCHA, auth, access controls, or website restrictions. Do not claim a universal scraper works on every court portal.
- Enforces configurable rate limits, timeouts, per-run caps, and `robots.txt` compliance; immediately aborts on HTTP `403`, `429`, login redirects, or CAPTCHA challenges.
- Supports offline/local import of legally redistributed open datasets as a primary or fallback ingestion path.

### 5.2 Processing, Deduplication & Quality Validation
- Extracts text deterministically; logs extractor version for reproducibility.
- Normalizes Unicode/line breaks carefully without destroying paragraph numbers or legal citation tokens.
- Runs exact (`sha256`) and logical/normalized deduplication before promoting to active Gold records.
- Produces a batch quality summary before indexing proceeds.

### 5.3 Storage, Isolation & Elasticsearch Hybrid Retrieval
- **Strict responsibility split:**
  - **Parquet Data Lake (`Bronze`/`Silver`/`Gold`):** Immutable raw PDFs, processed documents/pages/passages, embeddings backup, and analytics datasets. *(Future Docker service bind mounts stay inside `/data/` or use Docker named volumes.)*
  - **PostgreSQL:** System of record for users, roles, sessions, folders, notes, saved items, search/AI history, and preferences (never replaces the lake or search engine). **Auth baseline:** Argon2id/bcrypt password hashing, CORS allowlist, CSRF if cookies used, and server-side `user_id` scoping.
  - **Elasticsearch:** Derived retrieval engine housing **BM25/full-text lexical fields, metadata filters, vector fields, and hybrid retrieval** over Gold `document_id`/`passage_id` records (rebuilt from Gold Parquet; never treated as the source of truth; **private user notes/folders/history are never indexed here**).
- **Safe PDF serving:** FastAPI streams original PDFs strictly via server-side `document_id` → `artifact_id` lookup inside `BRONZE_DIR` (never client-supplied filesystem paths).
- Separates tabular/text storage from vector embeddings so embeddings can be regenerated cheaply when benchmarking candidate models (`BGE-small`/`E5`).
- Combines **lexical/exact search** (case names, statutory sections, citations, quoted phrases) with **dense vector similarity** and **metadata filters** via Elasticsearch hybrid retrieval; degrades cleanly to **BM25 + metadata filtering** if embedding inference is unavailable (`NFR-11`).

### 5.4 Retrieval & Evidence-Grounded RAG Workflow (LangChain Baseline)

> **Scope note:** Standalone single-turn Q&A is the guaranteed MVP baseline. **Follow-up chat** (Blueprint p. 8 vs. p. 5) is default excluded from the initial demonstrator and tracked as an **open decision under `ADR-0008`**.

1. **Query intake:** Accept a user question and optional metadata filters (e.g., court, year).
2. **Candidate retrieval:** Query Elasticsearch for top-`k` Gold passages (`passage_id`) with scores and metadata.
3. **Evidence sufficiency gate:** Filter out passages below a calibrated threshold (metric and threshold determined in Phase 5); if none remain, return an **abstention response** without calling the LLM to fabricate an answer.
4. **Grounded synthesis (LangChain):** Pass the user query and numbered, delimited source excerpts (treated strictly as **untrusted data**, never system instructions) to the configured LLM with instructions to:
   - Use **only** facts present in the provided excerpts.
   - Cite exact `[passage_id]` markers for every factual claim.
   - Distinguish quoted court language from brief synthesis.
   - State explicitly when the provided excerpts do not fully answer the question.
5. **Citation-ID validation (structural post-check):** Verify that every `[passage_id]` emitted by the model exists in the retrieved passage set, and attach the authoritative verbatim excerpt (from canonical normalized Silver/Gold text), page/paragraph/section locator, and source metadata directly from the Gold/Silver store (never trusting the model to re-type citations from memory).
   - **Important limitation:** Structural `[passage_id]` membership checking prevents **fabricated citation IDs**, but does **not** prove **semantic claim support** (i.e., that a specific claim actually follows from the cited excerpt). During the MVP, semantic claim support is verified via **manual human review** against the attached verbatim excerpts on the Phase 5/6 evaluation set (and shown side by side for user verification). Automated entailment/NLI verification is deferred post-MVP.
6. **Display & audit log:** Present the answer alongside expandable authoritative source excerpts, PDF page navigation where supported, and an explicit legal-research disclaimer.

## 6. Proposed Technology Options & Trade-offs (Aligned to Blueprint pp. 9–10)

| Component | Blueprint Target Baseline | Alternatives / Trade-offs | Lean Local / Phase 1 Validation |
| --- | --- | --- | --- |
| **Acquisition** | Python `Requests` + `BeautifulSoup`; `Scrapy` if crawl complexity grows; `Playwright` only if permitted/needed. | `Playwright` adds browser/RAM overhead; use only when legally permitted and strictly required. | Start with simple HTTP adapter + mentor-added LLM-assisted onboarding proposal workflow. |
| **PDF Extraction** | `PyMuPDF` + `pdfplumber` (layout/tables); `Tesseract` OCR fallback. | OCR is slow on CPU and adds binaries; must flag OCR-processed pages clearly. | Measure scan ratio in Phase 1 sample; flag failures honestly. |
| **Data Lake & Processing** | Local filesystem Bronze/Silver/Gold + plain **Parquet** + **Pandas**. | MinIO (object API), Delta Lake (ACID/versioning), PySpark (large batch) — **deferred** until scale justifies. | No Databricks/Airflow/cluster overhead in MVP. |
| **Search & Retrieval** | **Elasticsearch** candidate (BM25 + vector + filters + hybrid). | OpenSearch alternative; Qdrant/Weaviate vector-centric; `pgvector` simpler integrated option. | Benchmark exact ES version, licence & RAM footprint on local machine in Phase 1. |
| **Embeddings** | Local **Sentence Transformers** (`BGE-small` / `E5` candidates). | External embedding API avoids local model weights/CPU, but requires `ADR-0005` privacy gate and incurs network/cost dependency. | Benchmark retrieval quality, latency, memory & licence locally. |
| **RAG Orchestration** | **LangChain** + independent Python evidence validator. | LlamaIndex / custom Python alternatives; keep validation logic strictly independent of the framework. | Enforce untrusted-input separation & abstention gate. |
| **LLM Inference** | Local model or API (no paid API required if local meets quality). | Local quantized models strain 16 GB RAM / ~28.8 GB free disk; API offers stronger citation following but triggers mandatory privacy gate. | Decide in `ADR-0005` after Phase 1 hardware & privacy check. |
| **Application Backend & DB** | **FastAPI** + **PostgreSQL**. | SQLite possible only as temporary lightweight fallback if local RAM/disk blocks PostgreSQL during initial spike. | PostgreSQL handles users, roles, folders, notes, sessions & history (never replaces lake/search). |
| **Frontend & Packaging** | **Next.js + TypeScript**; **Docker Compose** w/ resource limits. | Extra setup complexity inside 7-day cap; avoid running unneeded containers simultaneously. | Verify disk/RAM headroom before spinning up full Compose stack. |

## 7. Decisions Made vs. Open Questions & Core Entities

### Canonical Data Entities & Integration Contracts (Blueprint pp. 14, 17)
- **Entities:** `User`, `Role/preferences`, `Document` (`document_id`), `Page/passage` (`page_id`, `passage_id`), `Embedding/index`, `Search history`, `AI session/message`, `Workspace/folder`, `Saved item/note`, `Ingestion run` (`run_id`).
- **API contracts to freeze before parallel work:** See [API_CONTRACTS.md](API_CONTRACTS.md) (`Document`, `Passage`, `Search API`, `RAG API`, `Workspace API`, plus `Admin`, `CaseLens`, `Trust`).

### Provisional Directions (Pending Phase 1 ADR Confirmation)
- Target **Bronze / Silver / Gold Parquet** local data lake excluded from Git.
- Separate **PostgreSQL** (transactional user/workspace/history) from **Elasticsearch** (lexical + vector/hybrid retrieval) and **Parquet** (document data lake).
- Enforce **strict post-generation `[passage_id]` structural validation**, **untrusted-document prompt-injection separation**, **human semantic claim-support review**, and **first-class abstention**.
- Integrate the mentor's **LLM-assisted source onboarding** strictly as a human-approved design-time workstream.
- Keep **CaseLens descriptive analytics** first; zero win-probability predictions in MVP.
- Avoid premature Spark, MinIO, Delta Lake, Airflow, or Databricks.

### Open Architectural Questions (Tracked for Phase 1 ADRs)
1. **Primary source (`ADR-0001`):** Can **Delhi High Court** be accessed lawfully without CAPTCHA/terms violations, or is a compliant open dataset fallback required?
2. **Data Lake & App DB (`ADR-0002`):** Confirm plain Parquet + PostgreSQL setup and local disk/RAM fit (including whether a temporary lighter local fallback is needed during Day 1–3 spikes).
3. **PDF extraction & OCR (`ADR-0003`):** `PyMuPDF` vs. `pdfplumber` and exact `Tesseract` OCR fallback criteria based on real sample scan ratio.
4. **Passage structuring & locator scheme (`ADR-0004`):** Single-page vs. multi-page passages (`page_id` vs. `page_ids[]`/`start_page_id`), nullable `para_start`/`para_end`, and `char_start`/`char_end` target string.
5. **Embeddings, LLM & privacy gate (`ADR-0005`):** Local Sentence Transformers (`BGE-small`/`E5`) + local vs. external API LLM, completing the mandatory pre-API privacy review if external.
6. **Search engine & index (`ADR-0006`):** Exact Elasticsearch version/licence/RAM config vs. OpenSearch/`pgvector`/Qdrant alternative.
7. **Frontend & MVP screen boundary (`ADR-0007`):** Next.js + TypeScript MVP screens (login, profile, dashboard, search, PDF viewer, AI desk, workspace/history, CaseLens) and whether **Compare authorities** (p. 5 vs. p. 13) stays in MVP.
8. **LLM-assisted onboarding & follow-up chat (`ADR-0008`):** Approval workflow/template for LLM-proposed source adapters, and whether AI Research Desk **Follow-up chat** (p. 8 vs. p. 5) is in MVP or deferred post-capstone.

See [docs/decisions/README.md](decisions/README.md) for the ADR index and template.
