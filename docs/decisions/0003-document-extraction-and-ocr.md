# ADR-0003: Document Extraction Strategy & OCR Policy

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending real sample inspection)

## Context
Court judgments are predominantly distributed as PDFs of varying quality (clean digital PDFs, complex multi-column layouts, tables, or image-only scans). The blueprint (pp. 9–10) recommends `PyMuPDF` + `pdfplumber` (for layout/tables) with `Tesseract` OCR fallback where required, flagging OCR status clearly. The actual scan ratio of the approved Phase 1 source is **unknown**.

## Options Considered

### Option A: `PyMuPDF` primary extractor + `pdfplumber` for flagged layout/tables
- **Pros:** Fast, CPU-friendly, page-aware extraction; handles text-layer PDFs cleanly with modest disk footprint.
- **Cons:** Produces empty/garbled output on image-only scanned PDFs.

### Option B: Option A + `Tesseract` OCR fallback for empty/low-text pages
- **Pros:** Recovers scanned pages when unavoidable.
- **Cons:** Adds external Windows binary footprint, slow CPU processing, and OCR recognition errors that must be explicitly flagged (`extraction_quality`).

### Option C: Quarantine image-only scans during MVP demonstrator
- **Pros:** Zero OCR binary overhead and faster, higher-precision demonstrator corpus.
- **Cons:** Leaves scanned judgments unsearchable (visible in quarantine/Admin run logs).

## Decision
**Proposed / TBD.** Inspect a representative lawful sample batch from the approved Phase 1 source (`ADR-0001`), measure text-layer availability and scan ratio, and decide between **Option A+B** vs. **Option A+C** (plus minimum character count / printable-text ratio thresholds for `FR-04` and `FR-07`).

## Consequences
- Every Silver page record must persist `extractor_name`, `extractor_version`, `normalization_version`, `normalized_text_sha256`, and `extraction_quality` / OCR flag.
- Corrupt, encrypted, or unparseable PDFs must remain visible in quarantine/Admin run logs (never silently dropped).

## Validation / Revisit Trigger
- **Validation:** Manual spot-check against source Bronze PDFs covering text completeness, page ordering, and absence of silent corruption.
- **Revisit trigger:** Chosen source exhibits higher-than-expected scan prevalence, regional-language scripts, or table extraction failures.
