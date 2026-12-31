# Architecture Decision Records (ADRs)

This directory stores **Architecture Decision Records** for NyayaDesk. Each ADR captures a single significant architectural, data-engineering, tooling, or governance decision along with its context, alternatives considered, trade-offs, and consequences.

> **Current Status:** Phase 0 (Documentation Foundation). No ADRs have been accepted yet; all technology choices in [../ARCHITECTURE.md](../ARCHITECTURE.md) remain provisional pending Phase 1 validation.

## Planned ADR Backlog (Phase 1)

| Planned ID | Topic | Status | Decision Needed |
| --- | --- | --- | --- |
| `ADR-0001` | Primary Judgment Source & Legal Access Basis | Proposed (TBD) | Select compliant court source or open legal dataset after terms/`robots.txt` check and applicable Indian reproduction/data-protection verification. |
| `ADR-0002` | Bronze / Silver / Gold Storage & Lexical Search Engine | Proposed (TBD) | Choose one primary store: SQLite (with FTS5) vs. DuckDB + Parquet (avoid carrying both unless justified). |
| `ADR-0003` | Document Extraction Strategy & OCR Policy | Proposed (TBD) | Choose lightweight PDF extractor and confirm whether OCR is deferred. |
| `ADR-0004` | Chunking Strategy & Stable Citation Locator Scheme | Proposed (TBD) | Define paragraph/page-aware vs. fixed window chunking, nullable `para_start`/`para_end`, `char_start`/`char_end` coordinate space, and `chunk_id` format. |
| `ADR-0005` | Embedding & LLM Provider (Local vs. API) + Privacy Gate | Proposed (TBD) | Balance citation fidelity, disk usage (~28.8 GB free baseline), cost, latency, and **mandatory pre-API privacy review** before sending judgment text externally. |
| `ADR-0006` | Vector Index Selection | Proposed (TBD) | Choose zero-dependency exact search (NumPy/SQLite) vs. FAISS vs. LanceDB/ChromaDB for MVP scale. |
| `ADR-0007` | MVP User Interface | Proposed (TBD) | Choose CLI-only (default cut-line baseline) vs. minimal local UI (e.g., Streamlit or FastAPI + thin HTML). |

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
