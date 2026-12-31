# ADR-0006: Search Engine & Hybrid Retrieval Setup

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending RAM/disk measurement and licence check)

## Context
Blueprint pp. 9–10, 18 identify **Elasticsearch** as the target retrieval engine combining BM25/full-text lexical search, structured metadata filters, dense vector fields, and hybrid retrieval over Gold `document_id`/`passage_id` records. Exact Elasticsearch version, licence compatibility, and local RAM/disk footprint (16 GB RAM, ~28.8 GB free `C:` disk baseline) have **not yet been validated**.

## Options Considered

### Option A: Elasticsearch (single-node local, capped JVM heap)
- **Pros:** Matches Blueprint target baseline; strong BM25 + exact-phrase + metadata filter + kNN vector/hybrid support.
- **Cons:** JVM memory footprint and container image size; requires checking exact version/licence terms for hybrid search features.

### Option B: OpenSearch (alternative)
- **Pros:** Apache 2.0 licence; similar BM25 + vector/hybrid capabilities.
- **Cons:** Similar JVM memory/disk footprint to Elasticsearch.

### Option C: `pgvector` + PostgreSQL Full-Text Search (fallback if RAM/disk blocks ES)
- **Pros:** Eliminates a separate JVM search engine container/process; simpler local operations on constrained hardware.
- **Cons:** Diverges from Blueprint target Elasticsearch baseline; weaker out-of-the-box legal lexical/BM25 tuning than ES/OpenSearch.

### Option D: Qdrant / Weaviate (vector-centric alternatives)
- **Pros:** Strong vector indexing.
- **Cons:** Still requires pairing with lexical/BM25 search for exact case citations and statutory sections.

## Decision
**Proposed / TBD.** Target baseline remains **Elasticsearch**, pending Phase 1 verification of exact version, licence, and local disk/RAM fit.

### Pending Phase 1 Go/No-Go Criteria (Do Not Invent Limits Before Measurement)
- Measure container/binary disk footprint, JVM heap cap, and peak combined RAM alongside PostgreSQL, FastAPI, Next.js, and local embedding inference.
- **Go (Option A):** Acceptable local system stability with capped heap and safe free disk headroom.
- **Fallback (Option B/C):** Trigger if licence constraints, disk exhaustion, or memory contention prevent stable single-node Elasticsearch operation.

### Mandatory Isolation & Graceful Degradation Rules
- Elasticsearch stores **only derived public/approved judgment and passage indexes** rebuilt from Gold Parquet — **never** private user notes, folders, search history, or AI messages (which live strictly in PostgreSQL).
- If the embedding service fails at query time, search must **degrade gracefully to BM25 lexical + metadata filtering** with a visible degraded-mode notice (`NFR-11`).

## Consequences
- Index name variables follow canonical terminology (`ELASTICSEARCH_INDEX_DOCUMENTS`, `ELASTICSEARCH_INDEX_PASSAGES` in `.env.example`).
- Exact RRF/hybrid weights and `RETRIEVAL_MIN_SCORE` calibration remain deferred to Phase 4/5 evaluation.

## Validation / Revisit Trigger
- **Validation:** Clean rebuild from Gold Parquet; lexical + vector + hybrid test queries against reviewed query set; simulated embedding outage confirms BM25 fallback works without HTTP 500.
- **Revisit trigger:** Licence mismatch, OOM/paging on laptop, or poor legal-citation recall.
