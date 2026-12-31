# ADR-0004: Passage Structuring & Stable Locator Scheme

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending sample inspection and approval)

## Context
The current architecture defines **page-level text** (`page_id`, `document_id`, `page_number`, `text`) in Silver (Blueprint p. 9, p. 17) while Gold references `passage_id`, singular `page_id`, nullable `page_start`/`page_end`, nullable `para_start`/`para_end`, and 0-based `char_start`/`char_end` offsets. This leaves an ambiguity when a passage crosses a page boundary (`page_start != page_end`): which `page_id` applies, and whether `char_start`/`char_end` index per-page text or concatenated document-level text.

## Options Considered

### Option A: Strictly single-page passages (page-bounded)
- **Schema implication:** Each passage belongs to exactly **one** `page_id` (`page_start == page_end == page_number`); `para_start`/`para_end` remain nullable.
- **Offset coordinate space:** `char_start`/`char_end` are 0-based, end-exclusive Unicode character offsets into **that single Silver page's canonical normalized `text`** (pinned by `page_id`, `normalization_version`, `normalized_text_sha256`).
- **Pros:** Unambiguous PDF viewer jump-to-page link; trivial verbatim slice verification (`page.text[char_start:char_end]`); simple deterministic `passage_id`.
- **Cons:** Sentences/paragraphs split across page breaks are divided into separate passages (mitigated slightly via overlap or adjacent-passage retrieval context).

### Option B: Multi-page passages (cross-page allowed)
- **Schema implication:** Replace singular `page_id` with `page_ids[]` (ordered list) **plus** `start_page_id` / `page_start` / `page_end`; `para_start`/`para_end` remain nullable.
- **Offset coordinate space & `page_boundaries` map:** Silver must additionally persist (and hash) a canonical **document-level concatenated normalized text** with a documented page-separator rule **plus a `page_boundaries` offset map** (e.g., ordered entries of `[page_id, page_number, doc_char_start, doc_char_end]`) so the PDF viewer can still resolve any offset back to the exact page. `char_start`/`char_end` are 0-based, end-exclusive offsets into that exact document-level string.
- **Pros:** Preserves complete multi-page paragraphs and legal reasoning blocks intact for retrieval/RAG.
- **Cons:** More complex offset accounting, `page_boundaries` synchronization, and PDF viewer highlight/jump logic; must keep document-level text in sync with page-level records.

## Decision
**Proposed / TBD.** Final choice between **Option A (single-page)** and **Option B (multi-page)** — as well as chunk/passage sizing (fixed overlapping windows vs. paragraph/section-aware splitting) and exact `passage_id` hash recipe — is deferred until real sample documents from `ADR-0001` are inspected.

## Consequences
- Whichever option is selected, `ARCHITECTURE.md` §4.3, `REQUIREMENTS.md` `FR-08`, and `API_CONTRACTS.md` must be updated to match the exact field names (`page_id` vs. `page_ids[]` / `start_page_id`) and offset target string.
- Normalization version and text hash remain mandatory so offsets stay reproducible and verifiable against canonical Silver text (noting whitespace/ligature differences vs. raw PDF bytes).

## Validation / Revisit Trigger
- **Validation:** 100% of generated Gold passages re-slice their exact canonical Silver target string verbatim using `[char_start:char_end]`, and UI PDF viewer jumps to the cited page where mapping supports it.
- **Revisit trigger:** Retrieval evaluation shows excessive context fragmentation across page breaks (under Option A) or offset/page-mapping drift (under Option B).
