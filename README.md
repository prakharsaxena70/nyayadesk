# NyayaDesk

> **Status:** Phase 0 — Documentation Foundation (Pre-implementation). No application code, data pipeline, ingestion scripts, or RAG components have been built yet.

## Project Overview

**NyayaDesk** is an evidence-first Indian legal intelligence and research workspace. It is designed to collect legally accessible Indian court judgments, process and organize them through a reproducible data engineering pipeline, index relevant legal text and metadata, and support grounded legal research through citation-backed Q&A Retrieval-Augmented Generation (RAG) — with multi-turn conversational follow-ups deferred beyond the initial seven-day MVP.

## Problem Statement

Indian court judgments are published across heterogeneous public portals and document formats (predominantly PDFs with varying layouts and scan quality). Researchers and students frequently face:

- **Fragmented discovery:** Judgments are spread across multiple court websites and archives with inconsistent search capabilities and metadata fields.
- **Unstructured document formats:** Long, multi-column, or scanned PDFs make systematic extraction, comparison, and cross-referencing slow and error-prone.
- **Citation verification burden:** General-purpose AI assistants can fabricate holdings, misquote paragraphs, or invent case citations because answers are not bound to traceable primary sources.
- **Storage and compute constraints:** Individual researchers and students often work on modest laptops where heavy cloud infrastructure or large local model downloads are impractical.

## Vision and Objectives

**Vision:** *An evidence-first Indian Legal Intelligence and Research Workspace where every analytical statement points directly to a traceable, legally sourced judgment excerpt.*

Core objectives:

1. **Legally compliant provenance:** Collect only judgments that are legally accessible without bypassing authentication, CAPTCHAs, or website terms.
2. **Structured data engineering:** Transform raw judgment files into versioned, auditable **Bronze**, **Silver**, and **Gold** data layers with deduplication and explicit quality checks.
3. **Traceable retrieval:** Index structured metadata and chunked legal text with persistent pointers back to the source judgment, page, and paragraph/span.
4. **Evidence-grounded RAG:** Generate concise, citation-backed research answers and explicitly abstain or flag uncertainty when supporting evidence is insufficient or absent.
5. **Resource-conscious engineering:** Fit within a constrained local Windows development environment (~28.8 GB free disk baseline reported at setup) and a seven-day capstone delivery window.

## Intended Users

- **Law students:** Exploring landmark cases, issue spotting, and preparing case briefs with verifiable passages.
- **Advocates:** Quickly narrowing relevant judgments by metadata, legal issues, or quoted excerpts before performing full primary-source review.
- **Legal researchers:** Building reproducible, auditable subsets of judgments for doctrinal or empirical study.
- **Academics:** Examining citation patterns, judicial reasoning evolution, and structured judgment corpora.
- **General legal learners:** Reading plain-language explanations anchored to actual court excerpts rather than unverified summaries.

> **Disclaimer:** NyayaDesk is a research and educational tool. It does not constitute legal advice, and AI-generated syntheses must always be verified against the official primary court record.

## Planned Capabilities

All capabilities below are **planned** and **not yet implemented**:

- Compliant judgment acquisition and provenance logging (source URL, retrieval timestamp, checksum, license/access note).
- Text extraction, normalization, metadata parsing, deduplication, and quality scoring across Bronze → Silver → Gold layers.
- Hybrid or combined metadata filtering and semantic/keyword retrieval over indexed judgment chunks.
- Single-turn, citation-grounded Q&A RAG interface returning answers paired with inline source citations, verbatim passage excerpts, and abstention indicators (multi-turn conversational RAG is deferred post-MVP).
- Lightweight inspection and evaluation workflow (golden question set, citation accuracy checks, pipeline audit reports).

## Technology Direction (Provisional)

No technology choice is locked until validated in Phase 1. Provisional candidates include:

- **Language & runtime:** Python (exact minor version to be confirmed locally in Phase 1).
- **Storage & tabular processing:** Local filesystem layers plus lightweight embedded formats/engines such as Parquet, DuckDB, or SQLite.
- **Document extraction:** Lightweight PDF text extraction libraries first; OCR only evaluated if strictly needed and feasible within local storage/compute limits.
- **Indexing & retrieval:** Embedded vector store and/or full-text search (e.g., SQLite FTS5 + lightweight vector index) rather than always-on server databases.
- **LLM & embeddings:** External API-based provider or small quantized/lightweight local models — to be decided based on cost, privacy, latency, and disk budget.
- **Interface & API:** Minimal local UI/CLI (e.g., Streamlit or FastAPI + thin frontend) scoped to the capstone timeframe.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/decisions/README.md](docs/decisions/README.md) for trade-offs and open decisions.

## Current Development Status

| Phase | Description | Status |
| --- | --- | --- |
| Phase 0 | Workspace isolation, Git/GitHub setup, documentation foundation | **In Progress (Docs created; awaiting review)** |
| Phase 1 | Environment audit, source feasibility & legal access check, ADR lock-in | Not started |
| Phase 2 | Bronze ingestion & provenance logging | Not started |
| Phase 3 | Silver extraction, cleaning, deduplication & quality checks | Not started |
| Phase 4 | Gold curation, chunking & indexing | Not started |
| Phase 5 | Retrieval & evidence-grounded RAG workflow | Not started |
| Phase 6 | Minimal user interface, evaluation & capstone hardening | Not started |

## Documentation Index

- [docs/PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md) — In-scope/out-of-scope boundaries, personas, seven-day capstone constraints.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — Functional/non-functional requirements, acceptance criteria, unverified requirements.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Proposed Bronze/Silver/Gold architecture, RAG workflow, trade-offs, open questions.
- [docs/DATA_GOVERNANCE.md](docs/DATA_GOVERNANCE.md) — Provenance, licensing, robots.txt/terms, rate limits, no-bypass rules, PII/secrets handling.
- [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) — Phased plan, deliverables, checkpoints, risks, resource constraints.
- [docs/decisions/README.md](docs/decisions/README.md) — Architecture Decision Record (ADR) index and template.

## How to Contribute

This repository is currently private and in its initial documentation phase. There are **no runnable commands or installed dependencies yet**. Before contributing code or data workflows:

1. **Review documentation first:** Read [docs/PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md), [docs/DATA_GOVERNANCE.md](docs/DATA_GOVERNANCE.md), and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
2. **Never commit secrets or raw datasets:** Copy `.env.example` to `.env` locally (once configuration is defined). `.env`, downloaded PDFs, generated datasets, and model caches are excluded by `.gitignore`.
3. **Record significant design changes:** Document architectural choices and trade-offs as ADRs under `docs/decisions/` before implementing them.
4. **Keep changes verifiable and compliant:** Do not add scrapers that bypass access controls, CAPTCHAs, or terms of service. Include clear validation steps with every functional change.
5. **Respect branch hygiene:** Work via focused commits or branches off `main` once the Phase 0 baseline commit is approved.
