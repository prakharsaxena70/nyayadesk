# NyayaDesk — Development Roadmap

> **Document Status:** Draft — Phase 0 (Documentation Foundation). Aligned to a **seven-day capstone** schedule on a single Windows workstation with limited free storage (~28.8 GB baseline reported in Phase 0). All future phases require approval before execution.

## 1. Phased Implementation Plan

| Phase | Target Window | Objective | Key Deliverables | Dependencies |
| --- | --- | --- | --- | --- |
| **Phase 0: Documentation Foundation** | Day 1 (AM) | Establish isolated workspace, Git/GitHub baseline, and core governance/architecture docs. | `README.md`, `.gitignore`, `.env.example`, `docs/*.md`, `docs/decisions/README.md`, reviewed fixes. | User review & approval *(current gate)*. |
| **Phase 0 Baseline Commit** | Day 1 (AM→PM gate) | Commit the approved, verified Phase 0 documentation baseline to `main` (and push only upon explicit approval). | Clean Phase 0 Git baseline commit (`git status` clean, zero secrets/data tracked). | Phase 0 review approved. |
| **Phase 1: Environment & Source Feasibility** | Day 1 (PM) *(may spill into Day 2 AM)* | Verify local Python/tools/disk headroom; legally validate candidate judgment source(s) (including applicable Indian legal reproduction/data-protection checks); lock all MVP ADRs. | Environment audit note, approved source registry entry (`robots.txt`/terms compliance summary; raw snapshots in `/data/audit/source_terms/`), ADRs `ADR-0001`–`ADR-0007` (source, storage/lexical, extraction/OCR, chunking/locator, embedding/LLM & privacy review, vector index, UI). | Phase 0 baseline committed. |
| **Phase 2: Bronze Ingestion & Provenance** | Day 2 | Build minimal compliant ingestion/import path and immutable Bronze storage with manifests (`artifact_id` vs. `ingestion_event_id`). | Configurable ingest/import script, manifest schema, dry-run & rate-limit/halt logic, small verified sample batch (local, untracked). | Phase 1 approved source & ADRs. |
| **Phase 3: Silver Extraction & Data Quality** | Day 3 | Extract text, parse reliably available metadata, deduplicate, quarantine failures, generate quality report. | Silver pipeline module (pinned `extractor_version`/`normalization_version`), deduplication logic, automated quality validator, quarantine report, reconciliation counts (Bronze → Silver). | Phase 2 Bronze sample. |
| **Phase 4: Gold Layer & Indexing** | Day 4 | Build deterministic citation-linked chunks (`para_start`/`para_end` nullable, `char_start`/`char_end` offsets) and local keyword/semantic index. | Gold chunk schema & generator, lineage verifier, local index builder, corpus stats snapshot. | Phase 3 Silver outputs & quality gate. |
| **Phase 5: Retrieval & Grounded RAG** | Day 5 | Implement single-turn retrieval, evidence threshold gate, strict citation prompt, structural `[chunk_id]` validator, and abstention path. | Retrieval module, RAG orchestrator, citation-ID validator, abstention handling, CLI query runner, manual spot-check of claim support. | Phase 4 Gold index & `ADR-0005` privacy review approved. |
| **Phase 6: Evaluation, Hardening & Optional UI** | Day 6–7 | Execute grounded human-reviewed evaluation set, fix critical defects, polish docs/demo; add thin local UI **only if** core gates pass with time left. | Grounded evaluation report (10–20 in-corpus + 3–5 out-of-corpus queries, manual claim-support review), reproduction steps in `README.md`, optional CLI→UI wrapper, final repo hygiene check. | Phase 5 CLI RAG working end to end. |

> **Schedule note:** Legal source verification in Phase 1 frequently takes longer than half a day. If Phase 1 uncovers major access restrictions or document-scan issues, Days 2–3 may pivot to an approved, legally redistributable open dataset rather than losing capstone days to fragile scraping.

### Explicit MVP Cut-Lines (If Behind Schedule)

When schedule pressure arises inside the seven-day window, cut scope strictly in this order — **never** compromise evidence lineage, legal compliance, citation validation, or evaluation:

1. **Cut first:** Local web UI (retain the CLI query interface only).
2. **Cut second:** Statutory/citation tag extraction (`FR-15`) and OCR fallback (`FR-14`).
3. **Cut third:** Hybrid RRF fusion tuning (ship the simplest validated lexical or semantic baseline).
4. **Never cut:** Source compliance/terms audit & privacy gate, Bronze→Silver→Gold provenance (`artifact_id`, `ingestion_event_id`, `chunk_id`), structural `[chunk_id]` validation, abstention on insufficient evidence, and the grounded human-reviewed evaluation set.

## 2. Testing & Validation Checkpoints

Each phase ends with an explicit pass/fail checkpoint before moving on:

- **Checkpoint 0 (End of Phase 0 — current):** All 9 foundation files present, internally consistent, no secrets, `.gitignore` verified via `git check-ignore`, no unrelated repos touched.
- **Checkpoint 1 (End of Phase 1):** Source legality/terms reviewed with zero CAPTCHA/auth bypass; Python version and free disk space verified; core ADRs accepted; project disk budget set (provisional target ≤ 3–5 GB).
- **Checkpoint 2 (End of Phase 2):** Small raw batch lands in Bronze with valid manifest records; 100% SHA-256 verification; re-run does not create duplicate manifest chaos; zero blocked/CAPTCHA bypass behavior.
- **Checkpoint 3 (End of Phase 3):** Non-empty text extracted cleanly for machine-readable files; empty/corrupt files quarantined (not silently dropped); duplicate detection verified; quality report reconciles `total = passed + warned + quarantined`.
- **Checkpoint 4 (End of Phase 4):** Every Gold chunk deterministically resolves to parent Silver record and Bronze checksum; index builds cleanly from scratch; sample metadata filter + keyword/semantic queries return expected documents.
- **Checkpoint 5 (End of Phase 5):** Random spot-check of generated citations confirms exact chunk IDs and verbatim excerpts exist in Gold; out-of-corpus test queries trigger explicit abstention with zero fabricated case names.
- **Checkpoint 6 (End of Phase 6):** Fresh-run reproduction test passes on Windows; no secrets, PDFs, or large generated datasets appear in `git status`; final limitations and known gaps documented honestly.

## 3. Key Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| **Court portal CAPTCHA, bot-blocking, or prohibitive terms** | High | High | Run Phase 1 legal/access check first; do not bypass; keep compliant open dataset import as an approved fallback path. |
| **Scanned image-only PDFs with poor/no text layer** | Medium–High | High | Measure extractable text ratio early in Phase 1/2 sample; prioritize machine-readable judgments for capstone MVP and defer heavy OCR. |
| **Disk exhaustion on `C:` (~28.8 GB free baseline)** | Medium | High | Cap raw corpus size aggressively; avoid large local LLM weights or Docker images; keep `.venv` lean; monitor folder sizes at each checkpoint. |
| **Hallucinated citations or unsupported legal claims** | High (if unguarded) | Critical | Enforce evidence threshold gate, strict citation prompt, deterministic post-generation chunk-ID verification, and verbatim excerpt display directly from Gold. |
| **Scope creep inside 7-day window** | High | High | Build CLI vertical slice first; treat web UI polish, OCR, citation graphs, and multi-court expansion as strictly conditional/deferred. |
| **External API cost, quota, or privacy concerns** | Medium | Medium | Evaluate API vs. local options in Phase 1 ADR; test on tiny samples first; verify provider retention terms and avoid sensitive PII where possible. |
| **Windows path/encoding quirks** | Medium | Low–Medium | Use `pathlib`, explicit `encoding="utf-8"`, and test all commands directly in Windows PowerShell. |
| **Accidental commit of secrets or legal datasets** | Low–Medium | Critical | Strict `.gitignore` from Day 0; verify with `git status` and `git check-ignore` before staging any commit. |

## 4. Resource Constraints Summary

- **Workstation:** Single Windows machine, workspace `C:\dev\nyayadesk`.
- **Storage baseline:** ~28.8 GB free on `C:` reported during Phase 0 setup (re-check exact free space in Phase 1 before installing packages or downloading models/data).
- **Suggested capstone storage allocation (provisional ceiling: `≤ 2.5–4.5 GB`, aligned with `NFR-04`):**
  - Python virtual environment + libraries: `≤ 1.0–1.5 GB` (avoid heavy unused ML stacks unless approved).
  - Package download cache (`pip` / wheel cache, clearable after install): `≤ 0.5 GB`.
  - Bronze + Silver + Gold sample corpus (incl. local `/data/audit/` snapshots): `≤ 0.5–1.5 GB`.
  - Index & optional small embedding cache: `≤ 0.5–1.0 GB`.
  - Keep the majority of free disk untouched for Windows OS stability and updates.
- **Time budget:** Seven days total — favor simple, testable, replaceable modules over premature abstractions.
