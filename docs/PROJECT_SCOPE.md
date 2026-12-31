# NyayaDesk — Project Scope

> **Document Status:** Phase 0 Baseline (Committed at `01e62e5`; Awaiting Phase 1 Sign-Off — aligned to authoritative draft blueprint `NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf`, pp. 1–7, 12–13, 15). Subject to Phase 1 access validation and formal approval.

## 1. Purpose

This document defines the boundaries, target user segments, **seven-day capstone MVP**, and **out-of-scope / later evolution** for **NyayaDesk** — an evidence-first Indian Legal Intelligence and Research Workspace connecting **Discovery → Verification → Research → Organisation → Analytics** (not merely a PDF chatbot or standalone scraper).

See [PRODUCT_BLUEPRINT_ALIGNMENT.md](PRODUCT_BLUEPRINT_ALIGNMENT.md) for the full 20-module product feature map and document hierarchy.

## 2. In-Scope Functionality (Seven-Day Capstone MVP)

*(Conditional on legal source access and local setup — Blueprint p. 13)*

- **One permitted court connector (Delhi High Court proposed, unverified):**
  - Validate terms, `robots.txt`, and access restrictions first before building/running collection; incremental fetch, raw preservation, provenance, and ingestion logs.
  - Design-time mentor-added **LLM-assisted reusable source onboarding** workstream (proposal → sample validation → human approval → deterministic execution; never autonomous bypass).
- **Bronze → Silver → Gold Data Lake (Parquet):**
  - **Bronze:** Immutable raw PDFs/payloads, source URL, UTC timestamp, `artifact_id` (`sha256`), `ingestion_event_id`, fetch outcome.
  - **Silver:** Page-level PDF text extraction (OCR fallback flagged where required), normalized text/metadata, deduplication, extraction quality report.
  - **Gold:** Search-ready documents, citation-linked passages with stable IDs (`document_id`, `page_id`, `passage_id`), embeddings, and descriptive analytics datasets in Parquet.
- **Elasticsearch lexical + vector/hybrid retrieval:**
  - Keyword/exact, metadata-filtered, semantic, and hybrid retrieval with snippets, matched passages, filters, pagination, and deduplication.
- **LangChain evidence-grounded RAG (AI Research Desk — MVP slice):**
  - Grounded Q&A / summary with inline document/page/passage citations and explicit abstention when evidence is insufficient.
  - Structural citation-ID validation + manual human review of semantic claim support (*Follow-up chat:* default excluded from initial demonstrator; open decision under `ADR-0008`).
- **FastAPI + PostgreSQL + Next.js core workspace:**
  - **Identity & access:** Basic login, signup/logout, profile, role selection, strict per-user authorisation (`User A` cannot access `User B`'s private data).
  - **Home dashboard:** Recent searches, viewed judgments, saved items, folders, corpus status.
  - **Judgment Library & PDF viewer:** Metadata, original PDF viewer, page navigation to cited page where mapping supports it, extracted text, source URL, extraction status.
  - **My Workspace & History:** Per-user folders, bookmarks, notes, and searchable search/AI/document history.
  - **Admin & Trust (MVP slices):** Run logs, visible limitations/feedback, and corpus coverage notice.
- **CaseLens descriptive analytics (MVP slice):**
  - Corpus coverage by court, year, document type, and extraction status; volume/distribution charts displaying sample size, date range, source coverage, and limitations.
  - *(Note: Blueprint p. 5 marks selected-case **Compare authorities** as MVP, while p. 13 omits it from the 7-day build table; default excluded from the initial demonstrator and tracked as an open decision under `ADR-0007`.)*
- **Validation & documentation baseline:**
  - Manually reviewed test set covering retrieval, grounding, unanswerable questions, and user isolation.

## 3. Out-of-Scope Functionality & Later Product Evolution

Explicitly **excluded from the seven-day MVP** (Blueprint pp. 5–6, 12–13, 15):

- **All-India coverage or every court portal** (later expansion in Blueprint Phase 3).
- **Unrestricted crawling, CAPTCHA bypass, login-wall evasion, or unauthorized scraping** (permanently prohibited).
- **Production lakehouse, Airflow, Databricks, or cluster orchestration** (add only if scale justifies).
- **Perfect search or complete citation/treatment graph** (Blueprint Phase 3).
- **Autonomous legal advice, zero-hallucination claims, or individual case win-probability predictions** (descriptive analytics first; prediction requires validated outcome taxonomy, calibration, bias checks, and human review).
- **Billing, enterprise SSO/MFA, organisation accounts, client portal, native mobile** (Blueprint Phase 4).
- **Later specialist workspace modules (PDF pp. 5–6):**
  - *Student Study Workspace* (IRAC, moot research, reading lists, flashcards/MCQs, citation practice).
  - *Advocate Workspace* (matter prep, contrary cases, chronology, client reports — requires privacy review).
  - *Academic Research Workspace* (topic explorer, judicial evolution, citation network, gap hypotheses, bibliography).
  - *Legal Pulse* (curated legal/court news — requires copyright/source controls).
  - *Case Portfolio & alerts*, *Reports & sharing* (expiring/revocable links), *Notifications*, *Plans & billing* (Razorpay test mode first).
- **Follow-up chat / multi-turn conversational RAG:** Default excluded from the initial demonstrator; **open decision under `ADR-0008`** to include only if schedule permits (Blueprint p. 8 vs. p. 5).
- **Fine-tuning custom LLMs** (Blueprint p. 18: RAG exposes traceable evidence; fine-tuning does not replace retrieval).

## 4. User Personas

**Product priority (Blueprint p. 3, unvalidated hypothesis):** *Primary:* law students and junior advocates. *Secondary:* legal researchers and faculty. *Later:* general legal learners and institutional teams.

| Persona | Primary Goal | Key Need from NyayaDesk | Out-of-Scope Expectation |
| --- | --- | --- | --- |
| **Law Student** | Understand doctrines, prepare case briefs, locate quotable passages. | Clear excerpts linked to exact judgments and pages; readable explanations. | Guaranteed exam answers or legal representation. |
| **Advocate** | Rapidly shortlist relevant precedents and verify exact phrasing. | Traceable, validated citations (no fabricated citation IDs) and metadata filtering. | Comprehensive real-time digest of every Indian court. |
| **Legal Researcher** | Inspect reproducible subsets and trace how data was cleaned. | Provenance manifests, deduplication transparency, consistent IDs. | Enterprise-scale bulk archive hosting. |
| **Academic** | Analyze judicial reasoning across structured corpora. | Auditable Bronze/Silver/Gold outputs and transparent extraction error rates. | Automated peer-review-grade statistical inference out of the box. |
| **General Legal Learner** | Read accessible explanations of court holdings. | Plain-language synthesis clearly separated from verbatim court text. | Personalized legal advice for a specific dispute. |

## 5. Project Boundaries

- **Jurisdiction & corpus focus:** Indian court judgments only; **Delhi High Court proposed** as first permitted connector subject to Phase 1 access/terms validation.
- **Deployment boundary:** Local development workstation (`C:\dev\nyayadesk`) with **per-user authenticated multi-user isolation at the API/DB layer** (MVP supports multiple test/demo users without enterprise org/SSO).
- **Hardware & resource boundary:** Limited local Windows disk (~28.8 GB free `C:` baseline reported in Phase 0) and Blueprint 16 GB RAM guardrail (avoid running unnecessary memory-heavy services concurrently).
- **Legal boundary:** Only publicly and legally accessible primary judgments or compliant open datasets. Unclear licensing or restricted portals are deferred, not bypassed.
- **Epistemic boundary:** System answers must be grounded exclusively in retrieved indexed passages; unsupported claims must trigger abstention rather than speculative generation. No judgment is labelled current, binding, or good law without validated data.
- **Data storage boundary:** Raw PDFs, generated datasets, Parquet zones, vector indexes, and model caches remain local and **untracked by Git**.
- **Repository boundary:** All project work stays inside `C:\dev\nyayadesk`. Unrelated repositories on the same machine are never modified.

## 6. Seven-Day Capstone Constraints

| Constraint | Description | Impact on Scope |
| --- | --- | --- |
| **Schedule (7-day demonstrator vs. 2–3 week staged MVP — unresolved)** | Blueprint p. 13 targets 7 days (conditional on access and setup); a staged 2–3 week build may be more realistic for one developer. **Decision pending mentor/owner agreement.** | Keep confirmed scope distinct from proposed scope; apply explicit cut-lines until timeline is locked. |
| **Disk capacity (~28.8 GB free baseline)** | Limited free storage on `C:` reported during Phase 0 environment setup. | Caps raw corpus size and requires checking container/index/model footprint before installing heavy services. |
| **RAM & CPU guardrails (16 GB baseline)** | Blueprint p. 10 warns against running multiple memory-heavy services concurrently on 16 GB RAM without guaranteed GPU. | Use small local embedding models, batch jobs, and start lean (no Spark/MinIO/Airflow/Databricks). |
| **Team vs. solo capacity** | Blueprint p. 14 describes a 4-person workstream model; local repo setup may execute primarily with one developer. | Require explicit ownership & cut-lines in [DEVELOPMENT_ROADMAP.md](DEVELOPMENT_ROADMAP.md). |
| **Source availability uncertainty** | Court portals change layouts, enforce rate limits, or gate downloads behind CAPTCHAs. | Requires Phase 1 validation of Delhi High Court (and fallback to approved open datasets if blocked). |
| **Compliance & ethics** | Zero tolerance for terms violations, CAPTCHA bypass, fabricated citations, win-probability promises, or leaking secrets/PII. | Governance, privacy, and approval gates precede collector and external API execution. |

## 7. Scope Change Control

Any proposed expansion beyond the capstone MVP (e.g., adding a second court source, OCR, or a hosted frontend) must:

1. Be justified against remaining capstone time and disk budget.
2. Pass the governance checks in [DATA_GOVERNANCE.md](DATA_GOVERNANCE.md).
3. Be recorded in [REQUIREMENTS.md](REQUIREMENTS.md) and, where architectural, in `docs/decisions/`.
