# Architecture Decision Records (ADRs)

This directory stores **Architecture Decision Records** for NyayaDesk. Each ADR captures a single significant architectural, data-engineering, tooling, or governance decision along with its context, alternatives considered, trade-offs, and consequences.

> **Current Status:** Phase 0 Baseline (Committed; Awaiting Phase 1 Sign-Off). Individual ADR files exist as **Proposed (TBD)** drafts; no ADR has been accepted yet, and all technology choices in [../ARCHITECTURE.md](../ARCHITECTURE.md) remain provisional pending Phase 1 validation.

## Document Authority & Decision Hierarchy

1. Authoritative draft product blueprint: `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (awaiting final sign-off).
2. Recorded mentor-approved additions and decisions (CDAC Project Engineer's LLM-assisted source onboarding addition).
3. Project requirements ([../REQUIREMENTS.md](../REQUIREMENTS.md)).
4. Architecture, governance, and delivery docs ([../ARCHITECTURE.md](../ARCHITECTURE.md), [../DATA_GOVERNANCE.md](../DATA_GOVERNANCE.md), [../DEVELOPMENT_ROADMAP.md](../DEVELOPMENT_ROADMAP.md), [../API_CONTRACTS.md](../API_CONTRACTS.md), [../SOURCE_REGISTRY.md](../SOURCE_REGISTRY.md), and accepted ADRs below).

## Planned ADR Backlog (Phase 1)

| ID | File | Topic | Status | Decision Needed |
| --- | --- | --- | --- | --- |
| `ADR-0001` | [0001-primary-judgment-source.md](0001-primary-judgment-source.md) | Primary Judgment Source & Legal Access Basis | Proposed (TBD) | Validate **Delhi High Court** (proposed) or approved open dataset fallback after terms/`robots.txt` and Indian reproduction/data-protection checks. |
| `ADR-0002` | [0002-data-lake-and-app-db.md](0002-data-lake-and-app-db.md) | Data Lake & Transactional App DB | Proposed (TBD) | Confirm local **Parquet** (Bronze/Silver/Gold) + **PostgreSQL** setup and Phase 1 disk/RAM Go/No-Go criteria vs. fallback options. |
| `ADR-0003` | [0003-document-extraction-and-ocr.md](0003-document-extraction-and-ocr.md) | Document Extraction Strategy & OCR Policy | Proposed (TBD) | Confirm `PyMuPDF`/`pdfplumber` selection and `Tesseract` OCR fallback rules based on real sample scan ratio. |
| `ADR-0004` | [0004-chunking-and-locator-scheme.md](0004-chunking-and-locator-scheme.md) | Passage Structuring & Stable Locator Scheme | Proposed (TBD) | Choose single-page vs. multi-page passages (`page_id` vs. `page_ids[]`/`start_page_id`), nullable `para_start`/`para_end`, and `char_start`/`char_end` coordinate space. |
| `ADR-0005` | [0005-embeddings-llm-and-privacy-gate.md](0005-embeddings-llm-and-privacy-gate.md) | Embedding, LLM Provider & Privacy Gate | Proposed (TBD) | Benchmark local **Sentence Transformers** (`BGE-small`/`E5` candidates) + local vs. external API LLM; complete **mandatory pre-API privacy review** if external. |
| `ADR-0006` | [0006-search-engine-and-hybrid-retrieval.md](0006-search-engine-and-hybrid-retrieval.md) | Search Engine & Hybrid Retrieval Setup | Proposed (TBD) | Confirm **Elasticsearch** exact version, licence, RAM/heap Go/No-Go criteria, and hybrid config vs. alternatives (OpenSearch, Qdrant/Weaviate, `pgvector`). |
| `ADR-0007` | [0007-mvp-ui-auth-and-screen-scope.md](0007-mvp-ui-auth-and-screen-scope.md) | MVP UI, Auth & Screen Scope (`Next.js + TS`) | Proposed (TBD) | Lock Next.js + TypeScript MVP screens, auth (JWT vs. cookie), password-reset scope, and **Compare authorities** (PDF p. 5 vs. p. 13). |
| `ADR-0008` | [0008-llm-assisted-onboarding-and-followup-chat.md](0008-llm-assisted-onboarding-and-followup-chat.md) | LLM-Assisted Source Onboarding & Follow-Up Chat Scope | Proposed (TBD) | Approve onboarding YAML schema, indirect prompt-injection review checklist, drift monitoring, and **Follow-up chat** (PDF p. 8 vs. p. 5). |

## Naming Convention

```text
NNNN-short-kebab-case-title.md
```

Example: `0001-primary-judgment-source.md`

## Lifecycle Statuses

- **Proposed:** Drafted for review; do not treat as finalized.
- **Accepted:** Approved and active guiding constraint.
- **Superseded:** Replaced by a newer ADR (link to successor).
- **Deprecated / Rejected:** Kept for historical context with rationale.

## ADR Template

```markdown
# ADR-NNNN: Short Descriptive Title

- **Status:** Proposed | Accepted | Superseded by ADR-XXXX | Rejected
- **Date:** YYYY-MM-DD
- **Phase:** Phase X

## Context
What problem, constraint, or uncertainty requires a decision? Include verified facts (e.g., disk measurements, source terms, sample metrics).

## Options Considered
### Option A: ...
- Pros:
- Cons:

### Option B: ...
- Pros:
- Cons:

## Decision
Which option is selected and why? (If provisional, state what evidence will confirm or reverse it.)

## Consequences
Positive outcomes, trade-offs, operational/storage impact, and any follow-up updates required in documentation or requirements.

## Validation / Revisit Trigger
How will we verify this decision works, and what condition would trigger revisiting it?
```
