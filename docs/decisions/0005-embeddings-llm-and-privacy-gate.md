# ADR-0005: Embedding Model, LLM Provider & Mandatory Privacy Gate

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Mandatory gate before any external API call)

## Context
NyayaDesk requires:
1. An **embedding model** for dense/hybrid retrieval in Elasticsearch (`BGE-small` and `E5` are Blueprint p. 10 local candidates to benchmark — **neither is approved yet**).
2. An **LLM** for LangChain-orchestrated, evidence-grounded synthesis in the AI Research Desk.

Blueprint p. 10 emphasizes that no paid API is required if local open-source models meet quality needs, while noting the **16 GB RAM** and **~28.8 GB free disk** baseline constraints. Meanwhile, Indian court judgments may contain sensitive personal data (names of minors, sexual-offense victims, matrimonial litigants, medical details, addresses, phone numbers, identity numbers).

## Options Considered

### Option A: Local embeddings (`Sentence Transformers` — `BGE-small` vs. `E5`) + External LLM API
- **Pros:** Zero prompt egress for corpus indexing; strong citation-following quality from hosted LLM; avoids multi-GB local LLM downloads on constrained disk/RAM.
- **Cons:** External LLM calls incur API cost/quota, network dependency, and **mandatory privacy review** before sending any judgment excerpts externally.

### Option B: Local embeddings + Local quantized LLM
- **Pros:** Fully offline; zero external API cost or third-party data retention exposure.
- **Cons:** Multi-GB model downloads and slow CPU inference strain 16 GB RAM and ~28.8 GB free disk; citation-following reliability must be tested carefully.

### Option C: External embedding API + External LLM API
- **Pros:** Minimal local CPU/disk footprint.
- **Cons:** Sends the entire indexed corpus externally (highest privacy/cost/quota exposure) and breaks offline re-indexing.

## Decision
**Proposed / TBD.** No embedding model or LLM provider is approved yet. Complete benchmarking and sign off on the **mandatory privacy review checklist** below before enabling any external API on real court judgment text.

## Mandatory Pre-API Privacy Review Gate (Required Before Option A/C on Real Data)
- [ ] Provider data-retention, logging, and zero-training terms reviewed and documented.
- [ ] Corpus sensitivity check completed (assess presence of minors, victim identities, matrimonial matters, medical/financial records, addresses, phone/ID numbers).
- [ ] Mitigation selected and approved (corpus filtering to non-sensitive subsets, lightweight PII redaction before egress, or local-only processing).
- [ ] API timeout (`LLM_TIMEOUT_SECONDS`) configured so core non-AI workflows degrade gracefully (`NFR-11`).
- [ ] Reviewer sign-off recorded with UTC date.

## Consequences
- No external API keys or real judgment text egress occur until the checklist above is complete and this ADR is `Accepted`.
- `EMBEDDING_MODEL` in `.env.example` remains a benchmark candidate placeholder until approved here.

## Validation / Revisit Trigger
- **Validation:** Retrieval benchmark (`Hit@k`, latency, RAM footprint) comparing candidate models on real sample passages; citation-ID + human claim-support evaluation on chosen LLM; graceful-degradation test with LLM/embedding endpoint disabled.
- **Revisit trigger:** Provider terms change, unacceptable latency/RAM usage, or poor citation faithfulness.
