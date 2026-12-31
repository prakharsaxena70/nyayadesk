# NyayaDesk

> **Status:** Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off — Pre-implementation). No application code, data pipeline, ingestion scripts, search index, API, UI, or RAG components have been built yet.

> **Authoritative Blueprint:** `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (18 pages; untracked/ignored in Git). See [docs/PRODUCT_BLUEPRINT_ALIGNMENT.md](docs/PRODUCT_BLUEPRINT_ALIGNMENT.md) for full hierarchy, MVP vs. future mapping, and page traceability.

## Document Authority & Decision Hierarchy

1. **Authoritative draft product blueprint (awaiting final sign-off):** `NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf`.
2. **Recorded mentor-approved additions and decisions** (CDAC Project Engineer's LLM-assisted reusable court-source onboarding workflow).
3. **Project requirements** ([docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)).
4. **Architecture, governance, and delivery documentation** ([docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DATA_GOVERNANCE.md](docs/DATA_GOVERNANCE.md), [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md), and [docs/decisions/README.md](docs/decisions/README.md)).

## Project Overview

**NyayaDesk** is an **evidence-first Indian Legal Intelligence and Research Workspace** connecting:

**Discovery → Verification → Research → Organisation → Analytics**

It is designed to collect legally accessible Indian court judgments (starting with one permitted source — **Delhi High Court proposed**, subject to access validation), process and organize them through a Bronze/Silver/Gold data lake pipeline, index them for lexical/vector/hybrid retrieval, and provide an authenticated workspace combining search, original PDF verification, citation-backed RAG research, saved folders/notes/history, and descriptive CaseLens analytics.

NyayaDesk is **not** merely a chatbot for uploaded PDFs, a standalone web scraper, or a generic RAG demonstration.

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
3. **Traceable retrieval:** Index structured metadata and legal passages (`document_id`, `page_id`, `passage_id`) with persistent pointers back to the source document, page, and nullable paragraph/character span.
4. **Evidence-grounded RAG:** Generate concise, citation-backed research answers and explicitly abstain or flag uncertainty when supporting evidence is insufficient or absent.
5. **Resource-conscious engineering:** Fit within a constrained local Windows development environment (~28.8 GB free disk baseline reported at setup) and a seven-day capstone delivery window.

## Intended Users

**Product priority (Blueprint p. 3, unvalidated hypothesis):** *Primary:* law students and junior advocates. *Secondary:* legal researchers and faculty. *Later:* general legal learners and institutional teams.

- **Law students:** Exploring landmark cases, issue spotting, and preparing case briefs with verifiable passages.
- **Advocates:** Quickly narrowing relevant judgments by metadata, legal issues, or quoted excerpts before performing full primary-source review.
- **Legal researchers:** Building reproducible, auditable subsets of judgments for doctrinal or empirical study.
- **Academics:** Examining citation patterns, judicial reasoning evolution, and structured judgment corpora.
- **General legal learners:** Reading plain-language explanations anchored to actual court excerpts rather than unverified summaries.

> **Disclaimer:** NyayaDesk is a research and educational tool. It does not constitute legal advice, and AI-generated syntheses must always be verified against the official primary court record.

## Planned Capabilities (Not Yet Implemented)

All capabilities below are **planned** and **not yet implemented**. See [docs/PRODUCT_BLUEPRINT_ALIGNMENT.md](docs/PRODUCT_BLUEPRINT_ALIGNMENT.md) for the full 20-module map separating **MVP** from **Later** evolution:

- **Compliant judgment acquisition & provenance:** Incremental collection from one permitted source (Delhi High Court proposed, unverified), raw PDF preservation, source URL, UTC timestamp, and SHA-256 hash.
- **Additional mentor requirement — LLM-assisted source onboarding:** Reusable workflow where an LLM proposes source-specific extraction configs/adapters, validated on representative samples, approved by a human, and executed deterministically without bypassing access controls.
- **Bronze → Silver → Gold Data Lake:** Page-level PDF extraction, normalization, deduplication, quality scoring, and Parquet storage.
- **Authenticated workspace core:** Basic login, profile, role selection, dashboard, per-user folders/bookmarks/notes, and private history.
- **Search, verification & evidence-grounded AI:** Global hybrid search (lexical + vector + filters), original PDF viewer navigated to cited pages, LangChain-based AI Research Desk with citations and abstention, and structural + human claim-support validation.
- **CaseLens descriptive analytics:** Corpus coverage, volume/distribution charts with sample size, date range, source coverage, and limitations (no individual win-probability predictions in MVP).
- **Later product evolution (Blueprint Phases 1–4):** Student Study Workspace, Advocate Workspace, Academic Research Workspace, Legal Pulse, Case Portfolio & alerts, Reports & sharing, Notifications, and Plans & billing.

## Target Technology Direction (Provisional Until Validated)

Per the authoritative blueprint (pp. 9–10, 13, 18), target architecture baseline (start lean; validate RAM/disk before launching heavy services concurrently):

- **Acquisition:** Python (`Requests` + `BeautifulSoup`; `Scrapy` if crawl complexity grows; `Playwright` only if permitted/needed) + LLM-assisted onboarding workstream (design-time proposal only).
- **Data Lake & processing:** Local filesystem Bronze/Silver/Gold + plain **Parquet**; Pandas for small MVP (PySpark/MinIO/Delta Lake only if scale justifies); `PyMuPDF`/`pdfplumber` + `Tesseract` OCR fallback.
- **Search & retrieval:** **Elasticsearch** candidate (BM25 + vector + filters + hybrid; benchmark version/licence; alternatives: OpenSearch, Qdrant/Weaviate, `pgvector`).
- **AI orchestration & embeddings:** **LangChain** orchestration with independent validation; local **Sentence Transformers** (`BGE-small`/`E5` candidates; no paid API required if local meets quality).
- **Application backend & DB:** **FastAPI** + **PostgreSQL** (users, roles, folders, notes, sessions, history).
- **Frontend & packaging:** **Next.js + TypeScript**; Docker Compose with resource limits.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/decisions/README.md](docs/decisions/README.md) for trade-offs, lean local fallback considerations, and open decisions.

## Current Development Status

| Phase | Description | Status |
| --- | --- | --- |
| Phase 0 | Workspace isolation, Git/GitHub baseline, documentation foundation & blueprint alignment (`9ce8b36`, `01e62e5`) | **Completed (Awaiting Phase 1 sign-off)** |
| Phase 1 | Source audit (Delhi High Court proposed), terms/access check, schema/env & ADR lock-in | Not started |
| Phase 2 | Acquisition adapter, Bronze raw storage & provenance | Not started |
| Phase 3 | Silver PDF extraction, page text, normalisation, deduplication & Parquet zones | Not started |
| Phase 4 | Gold passage structuring, embeddings, Elasticsearch indexing & hybrid retrieval | Not started |
| Phase 5 | LangChain RAG, citations, evidence validation & abstention | Not started |
| Phase 6 | FastAPI + Next.js core workspace (login, search, viewer, AI desk, history/save) | Not started |
| Phase 7 | CaseLens descriptive analytics, integration, QA, docs & demo | Not started |

## Documentation Index

- [docs/PRODUCT_BLUEPRINT_ALIGNMENT.md](docs/PRODUCT_BLUEPRINT_ALIGNMENT.md) — Product vision, 20-module map, MVP vs. Later, mentor addition, PDF traceability matrix, open decisions.
- [docs/PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md) — MVP boundaries, user segments/journeys, out-of-scope list, seven-day constraints.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — Functional/non-functional requirements, acceptance criteria, unverified requirements.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Target architecture baseline, Bronze/Silver/Gold + Parquet, Elasticsearch + LangChain + FastAPI + PostgreSQL + Next.js, LLM-assisted onboarding, open questions.
- [docs/DATA_GOVERNANCE.md](docs/DATA_GOVERNANCE.md) — Provenance, licensing, robots.txt/terms, rate limits, no-bypass rules, prompt-injection & PII/secrets handling.
- [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) — Blueprint-aligned seven-day demonstrator vs. staged 2–3 week option, cut-lines, post-capstone evolution, risks, resource constraints.
- [docs/API_CONTRACTS.md](docs/API_CONTRACTS.md) — Draft integration contracts (`Document`, `Passage`, `Search`, `RAG`, `Workspace`, `Admin`, `CaseLens`, `Trust`).
- [docs/SOURCE_REGISTRY.md](docs/SOURCE_REGISTRY.md) — Compliant court-source registry template (no source approved yet).
- [docs/decisions/README.md](docs/decisions/README.md) — Architecture Decision Record (ADR) index and `ADR-0001`–`ADR-0008` drafts.

## How to Contribute

This repository is currently private and in its initial documentation phase. There are **no runnable commands or installed dependencies yet**. Before contributing code or data workflows:

1. **Review documentation first:** Read [docs/PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md), [docs/DATA_GOVERNANCE.md](docs/DATA_GOVERNANCE.md), and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
2. **Never commit secrets or raw datasets:** Copy `.env.example` to `.env` locally (once configuration is defined). `.env`, downloaded PDFs, generated datasets, and model caches are excluded by `.gitignore`.
3. **Record significant design changes:** Document architectural choices and trade-offs as ADRs under `docs/decisions/` before implementing them.
4. **Keep changes verifiable and compliant:** Do not add scrapers that bypass access controls, CAPTCHAs, or terms of service. Include clear validation steps with every functional change.
5. **Respect branch hygiene:** Work via focused commits or branches off `main` (Phase 0 history on `main`: `9ce8b36`, `01e62e5`).
