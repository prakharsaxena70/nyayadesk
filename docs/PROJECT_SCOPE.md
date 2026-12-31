# NyayaDesk — Project Scope

> **Document Status:** Draft — Phase 0 (Documentation Foundation). Subject to validation after Phase 1 source feasibility and environment checks.

## 1. Purpose

This document defines the boundaries, target personas, deliverables, and constraints for the initial **NyayaDesk** build, framed as an evidence-first Indian legal intelligence and research workspace under a **seven-day capstone** schedule.

## 2. In-Scope Functionality (Capstone MVP)

The initial capstone scope prioritizes a narrow, end-to-end, auditable vertical slice rather than broad national coverage:

- **Compliant source acquisition (small curated slice):**
  - Identify and verify at least one legally accessible source of Indian court judgments (or a legally redistributable open dataset) that requires no CAPTCHA, authentication bypass, or terms violation.
  - Record complete provenance metadata for every collected file (source identifier, URL or dataset reference, retrieval timestamp, SHA-256 hash, access/licensing note).
- **Bronze → Silver → Gold data pipeline:**
  - **Bronze:** Store immutable raw judgment files/payloads plus ingestion manifests locally.
  - **Silver:** Extract text, normalize whitespace/encoding, parse basic available metadata (case title, court, date, neutral/case citation when reliably present), deduplicate records, and record data quality metrics.
  - **Gold:** Produce analysis-ready judgment records and citation-linked text chunks with stable identifiers linking back to Silver/Bronze records.
- **Indexing and retrieval:**
  - Support keyword and/or semantic retrieval over Gold chunks with basic metadata filtering (e.g., court, year, case title if extracted cleanly).
  - Return ranked candidate passages with exact provenance pointers.
- **Evidence-grounded RAG workflow (single-turn MVP):**
  - Answer standalone natural-language legal research questions strictly using retrieved passages from the local Gold corpus.
  - Attach traceable inline citations (document ID, case title/citation when available, page/paragraph if present/chunk reference, excerpt) to factual claims.
  - Explicitly abstain or warn the user when retrieved evidence does not support an answer.
- **Minimal local workspace interface:**
  - Provide a lightweight CLI or single-user local web UI to query the corpus, inspect cited excerpts, and view basic ingestion/quality statistics.
- **Documentation & validation baseline:**
  - Maintain architecture, requirements, governance, ADRs, and a small reproducible evaluation set created from verified ingested judgments (never fabricated records).

## 3. Out-of-Scope Functionality (Initial Release)

The following capabilities are explicitly **excluded** from the seven-day capstone to protect quality and legal compliance:

- **Comprehensive national coverage:** Ingesting all Supreme Court, High Court, and District Court judgments across India.
- **Real-time court monitoring / live dockets:** Automated scraping of live cause lists, pending case statuses, or filing notifications.
- **Bypassing access restrictions:** Any CAPTCHA solving, anti-bot evasion, session hijacking, credential stuffing, or unauthorized scraping.
- **Legal advice or outcome prediction:** Case outcome forecasting, litigation strategy recommendations, or claiming to replace advocate review.
- **Multi-tenant production platform:** User accounts, RBAC, billing, high-availability cloud orchestration, Kubernetes clusters, or enterprise SSO.
- **Complex legal knowledge graphs:** Automated full-scale precedent/overruling graphs (citation extraction may be explored only as a later enhancement once base parsing is validated).
- **Large-scale multilingual OCR / translation:** Full OCR pipelines across degraded regional-language scans (deferred due to disk, compute, and time constraints).
- **Fine-tuning custom LLMs:** Training or fine-tuning domain-specific language models locally.
- **Multi-turn conversational RAG:** Session memory, follow-up coreference resolution, and cross-turn citation grounding (explicitly deferred post-capstone so the seven-day MVP can focus on auditable single-turn Q&A).

## 4. User Personas

| Persona | Primary Goal | Key Need from NyayaDesk | Out-of-Scope Expectation |
| --- | --- | --- | --- |
| **Law Student** | Understand doctrines, prepare case briefs, locate quotable passages. | Clear excerpts linked to exact judgments and pages; readable explanations. | Guaranteed exam answers or legal representation. |
| **Advocate** | Rapidly shortlist relevant precedents and verify exact phrasing. | Reliable citation traceability, metadata filtering, zero hallucinated citations. | Comprehensive real-time digest of every Indian court. |
| **Legal Researcher** | Inspect reproducible subsets and trace how data was cleaned. | Provenance manifests, deduplication transparency, consistent IDs. | Enterprise-scale bulk archive hosting. |
| **Academic** | Analyze judicial reasoning across structured corpora. | Auditable Bronze/Silver/Gold outputs and transparent extraction error rates. | Automated peer-review-grade statistical inference out of the box. |
| **General Legal Learner** | Read accessible explanations of court holdings. | Plain-language synthesis clearly separated from verbatim court text. | Personalized legal advice for a specific dispute. |

## 5. Project Boundaries

- **Jurisdiction focus:** Indian court judgments only (exact court/time window selected after Phase 1 legal access audit).
- **Deployment boundary:** Single-user local execution on a Windows development workstation (`C:\dev\nyayadesk`).
- **Legal boundary:** Only publicly and legally accessible primary judgments or compliant open datasets. Unclear licensing or restricted portals are deferred, not bypassed.
- **Epistemic boundary:** System answers must be grounded exclusively in retrieved indexed passages; unsupported claims must trigger abstention rather than speculative generation.
- **Data storage boundary:** Raw PDFs, generated datasets, vector indexes, and model caches remain local and **untracked by Git**.
- **Repository boundary:** All project work stays inside `C:\dev\nyayadesk`. Unrelated repositories on the same machine are never modified.

## 6. Seven-Day Capstone Constraints

| Constraint | Description | Impact on Scope |
| --- | --- | --- |
| **Schedule (7 days)** | End-to-end documentation, data pipeline, indexing, RAG, evaluation, and demo within seven days. | Forces a small, high-quality vertical slice over breadth or polish. |
| **Disk capacity (~28.8 GB free baseline)** | Limited free storage on `C:` reported during Phase 0 environment setup. | Caps raw corpus size, favors lightweight embedded tools (e.g., Parquet/SQLite/DuckDB), discourages large local LLM weights or heavy container images. |
| **Single developer workstation** | Windows 10/11 local machine without guaranteed dedicated GPU or cloud budget. | Prefer CPU-friendly extraction/indexing and API-based or compact local inference options (decided in Phase 1). |
| **Source availability uncertainty** | Court portals change layouts, enforce rate limits, or gate downloads behind CAPTCHAs. | Requires a Phase 1 feasibility check and fallback to compliant pre-published open datasets if direct collection is restricted. |
| **Compliance & ethics** | Zero tolerance for terms violations, CAPTCHA bypass, fabricated citations, or leaking secrets/PII. | Documentation and governance gates precede collector implementation. |

## 7. Scope Change Control

Any proposed expansion beyond the capstone MVP (e.g., adding a second court source, OCR, or a hosted frontend) must:

1. Be justified against remaining capstone time and disk budget.
2. Pass the governance checks in [DATA_GOVERNANCE.md](DATA_GOVERNANCE.md).
3. Be recorded in [REQUIREMENTS.md](REQUIREMENTS.md) and, where architectural, in `docs/decisions/`.
