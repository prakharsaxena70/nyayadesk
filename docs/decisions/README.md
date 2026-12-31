# Architecture Decision Records (ADRs)

This directory stores **Architecture Decision Records** for NyayaDesk. Each ADR captures a single significant architectural, data-engineering, tooling, or governance decision along with its context, alternatives considered, trade-offs, and consequences.

> **Current Status:** Phase 0.2 (Blueprint Alignment). No ADRs have been accepted yet; all technology choices in [../ARCHITECTURE.md](../ARCHITECTURE.md) remain provisional pending Phase 1 validation.

## Document Authority & Decision Hierarchy

1. Approved product blueprint: `reference/NyayaDesk_Final_Product_and_Implementation_Blueprint (2).pdf` (awaiting final sign-off).
2. Recorded mentor-approved additions and decisions (CDAC Project Engineer's LLM-assisted source onboarding addition).
3. Project requirements ([../REQUIREMENTS.md](../REQUIREMENTS.md)).
4. Architecture, governance, and delivery docs ([../ARCHITECTURE.md](../ARCHITECTURE.md), [../DATA_GOVERNANCE.md](../DATA_GOVERNANCE.md), [../DEVELOPMENT_ROADMAP.md](../DEVELOPMENT_ROADMAP.md), and accepted ADRs below).

## Planned ADR Backlog (Phase 1)

| Planned ID | Topic | Status | Decision Needed |
| --- | --- | --- | --- |
| `ADR-0001` | Primary Judgment Source & Legal Access Basis | Proposed (TBD) | Validate **Delhi High Court** (proposed) or approved open dataset fallback after terms/`robots.txt` and Indian reproduction/data-protection checks. |
| `ADR-0002` | Data Lake & Transactional App DB | Proposed (TBD) | Confirm local **Parquet** (Bronze/Silver/Gold) + **PostgreSQL** setup and verify disk/RAM headroom vs. temporary lighter local dev fallback. |
| `ADR-0003` | Document Extraction Strategy & OCR Policy | Proposed (TBD) | Confirm `PyMuPDF`/`pdfplumber` selection and `Tesseract` OCR fallback rules based on real sample scan ratio. |
| `ADR-0004` | Chunking Strategy & Stable Locator Scheme | Proposed (TBD) | Define mapping for `document_id`/`page_id`/`passage_id`, nullable `para_start`/`para_end`, and 0-based normalized-text `char_start`/`char_end`. |
| `ADR-0005` | Embedding, LLM Provider & Privacy Gate | Proposed (TBD) | Benchmark local **Sentence Transformers** (`BGE-small`/`E5`) + local vs. external API LLM; complete **mandatory pre-API privacy review** if external. |
| `ADR-0006` | Search Engine & Hybrid Retrieval Setup | Proposed (TBD) | Confirm **Elasticsearch** exact version, licence, RAM limit, and hybrid config vs. alternatives (OpenSearch, Qdrant/Weaviate, `pgvector`). |
| `ADR-0007` | MVP UI & Screen Scope (`Next.js + TS`) | Proposed (TBD) | Lock Next.js + TypeScript MVP screens (auth, dashboard, search, PDF viewer, AI desk, workspace/history, CaseLens) and resolve **Compare authorities** (PDF p. 5 vs. p. 13). |
| `ADR-0008` | LLM-Assisted Source Onboarding & Follow-Up Chat Scope | Proposed (TBD) | Define human-approval template/validation rubric for LLM-proposed source adapters (mentor addition), and confirm whether **Follow-up chat** (PDF p. 8 vs. p. 5) is MVP or deferred. |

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
