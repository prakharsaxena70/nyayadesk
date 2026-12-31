# NyayaDesk — Proposed System Architecture

> **Document Status:** **PROPOSED (Not Implemented).** This document describes a provisional target architecture for Phase 1 validation. No components, schemas, pipelines, indexes, or APIs exist yet.

## 1. Architectural Principles

1. **Evidence-first by design:** Every retrieved answer must trace back to an immutable raw artifact via deterministic identifiers and verbatim text spans.
2. **Medallion data layering (Bronze / Silver / Gold):** Separate raw preservation, cleaned/normalized data, and retrieval-ready representations so downstream experiments never mutate source evidence.
3. **Local-first & lightweight:** Prefer embedded files and zero-daemon engines suited to a Windows workstation with limited free storage (~28.8 GB baseline reported in Phase 0).
4. **Replaceable boundaries:** Isolate source connectors, PDF/text extractors, embedding models, vector/keyword indexes, and LLM providers behind clear interfaces.
5. **Fail closed on compliance & grounding:** Halt on access restrictions/CAPTCHAs during ingestion, and abstain during generation when retrieved evidence is insufficient.

## 2. Proposed End-to-End Flow

```mermaid
flowchart LR
    S["Approved Public Sources\n(Unverified — Phase 1)"] --> C["Collection Layer\n(Rate-limited, robots-aware)"]
    C --> B["Bronze Layer\nImmutable Raw Files + Manifests"]
    B --> P["Processing & Quality\n(Extract, Normalize, Dedupe, Validate)"]
    P --> Q["Quarantine / Error Log\n(Unparseable or Flagged Files)"]
    P --> Si["Silver Layer\nNormalized Text + Metadata + Dedup Flags"]
    Si --> G["Gold Layer\nChunked Corpus + Stable Locators"]
    G --> I["Indexing Layer\nKeyword + Vector Index (Provisional)"]
    U["User Research Query"] --> R["Retrieval Layer\nFilter + Hybrid/Semantic Search"]
    I --> R
    R --> E["Evidence Gate\n(Threshold & Sufficiency Check)"]
    E -->|"Sufficient"| L["LLM Synthesis\n(Strict Citation Prompt)"]
    E -->|"Insufficient"| A["Explicit Abstention\n(No Fabrication)"]
    L --> O["Cited Answer + Verbatim Excerpts"]
```

## 3. Data Layers (Bronze / Silver / Gold)

All data layers live outside Git tracking (excluded by `.gitignore`) under a configurable `DATA_ROOT_DIR`.

### 3.1 Bronze Layer — Immutable Raw Storage

- **Purpose:** Preserve exact retrieved artifacts as legal audit evidence so Silver/Gold can always be re-built without re-fetching from court portals.
- **Identity separation:**
  - `artifact_id`: **Content-addressed** identifier derived from the raw file's `sha256` digest (uniquely identifies identical bytes regardless of how many times they are fetched).
  - `ingestion_event_id`: **Append-only** identifier generated per fetch or local import event, referencing `artifact_id`. Re-fetching the same document records a new ingestion event (preserving full audit history) without duplicating the stored raw artifact blob.
- **Contents (proposed):**
  - Original downloaded files (e.g., PDF, HTML, JSON, or dataset snapshots), stored read-only/append-only using hash/ID-based filenames (avoiding Windows `MAX_PATH` failures from long case titles) and organized by `source_id` / batch.
  - Ingestion manifest (`jsonl` or SQLite/DuckDB table) recording: `ingestion_event_id`, `artifact_id`, `source_id`, `source_url_or_ref`, `retrieved_at_utc`, `content_type`, `byte_size`, `sha256`, `http_status` (if fetched), `license_or_terms_note`, and `batch_id`.
- **Guarantees:** Never edited in place during normal pipeline operations. (Exceptional compliance/takedown purging is governed strictly by [DATA_GOVERNANCE.md](DATA_GOVERNANCE.md).)

### 3.2 Silver Layer — Cleansed & Structured Judgments

- **Purpose:** Convert raw files into clean, deduplicated, schema-validated judgment records with explicit extraction quality metadata and traceable normalization lineage.
- **Contents (proposed):**
  - Canonical extracted and normalized text preserving page, section, and paragraph boundaries where technically available.
  - Normalized text provenance fields (`extractor_name`, `extractor_version`, `normalization_version`, `normalized_text_sha256`). Because whitespace, line-break, and ligature normalization alters byte/character sequences relative to a raw PDF, Silver text is traceable to the original Bronze `artifact_id` (`sha256`) **via the recorded extractor and normalization versions**, rather than claiming byte-for-byte identity with raw PDF bytes.
  - Normalized metadata fields (`judgment_id`, `artifact_id`, `court`, `case_title`, `case_number`, `citation`, `decision_date`, `source_id`, `language_hint`, `page_count`). Unavailable fields remain `null` — never guessed.
  - Deduplication fields (`content_hash`, `is_duplicate`, `canonical_judgment_id`).
  - Quality fields (`char_count`, `printable_ratio`, `quality_status`, `quality_flags`).
- **Quarantine path:** Corrupt PDFs, empty text extractions (e.g., scanned images with no text layer), or malformed encodings are routed to a quarantine report with failure reason rather than silently dropped.
- **Candidate storage format:** Parquet files queried via DuckDB, or SQLite tables (to be finalized in Phase 1).

### 3.3 Gold Layer — Retrieval-Ready Chunks & Lineage

- **Purpose:** Serve fast, deterministic, citation-linked text units for search, RAG, and evaluation.
- **Contents (proposed):**
  - Chunk table containing: `chunk_id` (deterministic hash of `judgment_id` + locator + `chunking_version`), `judgment_id`, `artifact_id`, `chunk_index`, `page_start` (nullable), `page_end` (nullable), `para_start` (nullable), `para_end` (nullable), `section_label` (nullable), `char_start`, `char_end`, `text`, `text_sha256`, `normalization_version`, `chunking_version`.
  - **Character offset coordinate space:** `char_start` and `char_end` are **0-based, end-exclusive Unicode character offsets** into the parent Silver judgment's **canonical normalized text** (identified by `judgment_id`, `normalization_version`, and `normalized_text_sha256`). Re-slicing that exact Silver string with `[char_start:char_end]` must reproduce the Gold chunk text verbatim.
  - Denormalized filter fields (e.g., `court`, `decision_year`, `case_title`, `citation`) to avoid expensive runtime joins.
  - Corpus statistics snapshot (counts by court/year/status, total bytes, index build metadata).
- **Guarantees:** Every Gold chunk traces unambiguously back to one canonical Silver judgment (pinned normalization version) and one content-addressed Bronze `artifact_id` (`sha256`).

## 4. Pipeline & Runtime Stages

### 4.1 Collection & Ingestion
- Source adapters implement a uniform contract driven by an approved source registry.
- Enforces configurable rate limits, timeouts, per-run caps, and `robots.txt` compliance.
- Immediately aborts on HTTP `403`, `429`, login redirects, or CAPTCHA challenges.
- Supports offline/local import of legally redistributed open datasets as a primary or fallback ingestion path.

### 4.2 Processing, Deduplication & Quality Validation
- Extracts text deterministically; logs extractor version for reproducibility.
- Normalizes Unicode/line breaks carefully without destroying paragraph numbers or legal citation tokens.
- Runs exact (`sha256`) and logical/normalized deduplication before promoting to active Gold records.
- Produces a batch quality summary before indexing proceeds.

### 4.3 Storage & Indexing
- Separates tabular/text storage from vector embeddings so embeddings can be regenerated cheaply when testing different models.
- Supports two complementary retrieval modes (provisional):
  - **Lexical / keyword search:** Crucial in legal research for exact case names, statutory section numbers, phrases, and citations.
  - **Dense semantic search:** Captures conceptually similar passages when phrasing differs.
- Optional **Reciprocal Rank Fusion (RRF)** or weighted hybrid merge can be evaluated in Phase 5 after testing simpler baselines first.

### 4.4 Retrieval & Evidence-Grounded RAG Workflow (Single-Turn MVP)

> **Scope note:** The seven-day MVP implements **single-turn Q&A** (each query is answered independently from fresh retrieval). Multi-turn conversation state, follow-up coreference resolution, and cross-turn citation grounding are deferred post-MVP.

1. **Query intake:** Accept a standalone user question and optional metadata filters (e.g., court, year).
2. **Candidate retrieval:** Retrieve top-`k` Gold chunks with scores and metadata.
3. **Evidence sufficiency gate:** Filter out chunks below a calibrated threshold (metric and threshold determined in Phase 5); if none remain, return an **abstention response** without calling the LLM to fabricate an answer.
4. **Grounded synthesis:** Pass the user query and numbered, delimited source excerpts to the configured LLM with strict instructions to:
   - Use **only** facts present in the provided excerpts.
   - Cite exact `[chunk_id]` markers for every factual claim.
   - Distinguish quoted court language from brief synthesis.
   - State explicitly when the provided excerpts do not fully answer the question.
5. **Citation-ID validation (structural post-check):** Verify that every `[chunk_id]` emitted by the model exists in the retrieved chunk set, and attach the authoritative verbatim excerpt (from canonical normalized Silver/Gold text), page/paragraph/section locator, and source metadata directly from the Gold/Silver store (never trusting the model to re-type citations from memory).
   - **Important limitation:** Structural `[chunk_id]` membership checking prevents **fabricated citation IDs**, but does **not** prove **semantic claim support** (i.e., that a specific claim actually follows from the cited excerpt). During the MVP, semantic claim support is verified via **manual human review** against the attached verbatim excerpts on the Phase 5/6 evaluation set (and shown side by side for user verification). Automated entailment/NLI verification is deferred post-MVP.
6. **Display & audit log:** Present the answer alongside expandable authoritative source excerpts and an explicit legal-research disclaimer.

## 5. Proposed Technology Options & Trade-offs (All Provisional)

| Component | Provisional Options | Pros | Cons / Risks | Initial Lean (Unconfirmed) |
| --- | --- | --- | --- | --- |
| **Runtime** | Python 3.11+ | Mature data/PDF/RAG ecosystem; easy local scripting. | Exact installed version not yet verified on machine. | Python virtual env (`.venv`) |
| **Metadata & Tabular Engine** | **A:** DuckDB + Parquet<br>**B:** SQLite | **A:** Fast analytical queries, compact columnar files.<br>**B:** Zero extra analytics binary, built-in FTS5 full-text search, Python stdlib. | **A:** No native full-text parity with FTS5.<br>**B:** Less suited for large analytics aggregations. | Evaluate SQLite (w/ FTS5) vs. DuckDB + Parquet in Phase 1 |
| **PDF Extraction** | **A:** `pypdf` / `pymupdf` (`fitz`)<br>**B:** `pdfplumber`<br>**C:** OCR (e.g., Tesseract) | **A:** Fast, lightweight on CPU.<br>**B:** Better table/layout fidelity.<br>**C:** Handles scanned PDFs. | **A/B:** Fail on image-only scans.<br>**C:** Slow on CPU and adds disk footprint/binaries. | Lightweight text extractor first; defer OCR unless required |
| **Vector Index** | **A:** LanceDB / ChromaDB (embedded)<br>**B:** FAISS (file-backed)<br>**C:** Brute-force NumPy/SQLite vectors | **A:** Convenient metadata filtering.<br>**B:** Very fast, tiny.<br>**C:** Zero extra dependencies for small corpora (<10k chunks). | **A:** Higher install/disk footprint and version churn.<br>**B:** Requires separate metadata store. | Start minimal (NumPy/SQLite or lightweight embedded store) sized to capstone corpus |
| **Embeddings** | **A:** External embedding API<br>**B:** Small local sentence-transformer | **A:** Zero local model disk/GPU needed.<br>**B:** Offline, zero prompt egress, no API cost. | **A:** API cost + data leaves machine + network needed.<br>**B:** Model weights (~100 MB–1 GB+) consume disk/RAM & CPU time. | Decide in Phase 1 based on API availability & free disk |
| **LLM Inference** | **A:** External LLM API<br>**B:** Small local quantized model (e.g., Ollama) | **A:** High citation-following accuracy, zero local disk burden.<br>**B:** Full offline privacy. | **A:** Cost/rate limits + privacy considerations.<br>**B:** Multi-GB model downloads & weak CPU speed conflict with ~28.8 GB free disk. | Prefer API option if key/budget available; validate in Phase 1 |
| **UI / Interface** | **A:** CLI only<br>**B:** Streamlit / Gradio<br>**C:** FastAPI + static HTML | **A:** Fastest to build & test.<br>**B:** Quick side-by-side citation UI.<br>**C:** Cleaner API boundary. | **B/C:** Extra dependencies and UI polish time inside 7-day cap. | CLI core first + minimal Streamlit/HTML UI if schedule allows |

## 6. Decisions Made vs. Open Questions

### Provisional Phase 0 Directions (Pending Phase 1 ADR Confirmation)
- Use a **Bronze / Silver / Gold** local data layout excluded from Git.
- Enforce **strict post-generation citation verification** using authoritative IDs from the Gold layer.
- Support **abstention** as a first-class response path.
- Avoid heavy infrastructure (Docker/Kubernetes/cloud clusters/external DB daemons) during the seven-day capstone.

### Open Architectural Questions (Tracked for Phase 1 ADRs)
1. **Source strategy:** Direct compliant fetch from an official portal vs. legally redistributable open Indian judgment dataset (or both)?
2. **Tabular & lexical store:** SQLite (with FTS5) alone, or DuckDB + Parquet + separate lexical index?
3. **Chunking strategy:** Fixed overlapping windows vs. paragraph/section-aware legal chunking? (Depends on PDF structure of the chosen source.)
4. **Embedding & LLM provider:** External API vs. local model, and associated privacy/cost/disk trade-offs?
5. **Vector store choice:** Zero-dependency exact search vs. FAISS vs. LanceDB/ChromaDB given the actual capstone chunk count?
6. **OCR necessity:** Do target source documents require OCR, or can the capstone restrict itself to machine-readable judgments?
7. **Interface choice:** CLI-only vs. lightweight local web UI for the capstone demo?

See [docs/decisions/README.md](decisions/README.md) for how these will be formalized as Architecture Decision Records.
