# NyayaDesk — Integration API Contracts (Draft)

> **Document Status:** Draft — Proposed (Not Implemented). Aligns to Blueprint p. 14 (*"Integration contracts to agree"*) and canonical entities on p. 17. Freeze these contracts in Phase 1 before parallel backend/frontend/pipeline implementation.

## 1. Common Conventions

- **Base path (provisional):** `/api/v1`
- **Content type:** `application/json` (except original PDF streaming: `application/pdf`).
- **Identifiers:**
  - `document_id`: stable canonical judgment/document identifier.
  - `page_id` / `passage_id`: stable locator identifiers (exact single-page vs. multi-page semantics pending **`ADR-0004`**).
  - `artifact_id`: content-addressed Bronze raw-file hash ID (`sha256`-based).
  - `user_id`: derived exclusively from server-side authenticated session/token — **never trusted from client request bodies/params**.
- **Standard Error Envelope (proposed — non-2xx responses only):**
```json
{
  "error": {
    "code": "SOURCE_UNAVAILABLE | VALIDATION_ERROR | UNAUTHORIZED | FORBIDDEN | NOT_FOUND | RATE_LIMITED | LLM_UNAVAILABLE | EMBEDDING_UNAVAILABLE | INTERNAL_ERROR",
    "message": "Human-readable safe message (no stack traces or secrets).",
    "request_id": "req_..."
  }
}
```
  *(Note: `degraded_mode` is returned on **successful `200 OK` fallback responses** such as BM25-only search when embeddings fail — it is not part of the error envelope.)*
- **Privacy boundary:** Private objects (`folders`, `notes`, `saved_items`, `search_history`, `ai_sessions`) live in **PostgreSQL** scoped by `user_id` and are **never** indexed into shared Elasticsearch judgment/passage indexes.

## 2. Core Contract Summaries (Blueprint p. 14)

### 2.1 Document Contract (`GET /documents/{document_id}`, `GET /documents/{document_id}/pdf`)
- **Fields:** `document_id`, `artifact_id`, `source_id`, `source_url`, `title`, `court`, `decision_date` (nullable), `case_number` (nullable), `citation` (nullable), `page_count`, `extraction_status`, `ocr_used`, `retrieved_at_utc`, `normalization_version`, `coverage_notice`.
- **Safe PDF serving rule:** `GET /documents/{document_id}/pdf` resolves `document_id` → `artifact_id` → validated server-side path strictly inside `BRONZE_DIR`. **Never accept raw filesystem paths from clients.** Return `404` if missing, `403` if access blocked, `Content-Disposition: inline`, and `X-Content-Type-Options: nosniff`.

### 2.2 Passage Contract (`GET /documents/{document_id}/passages`)
- **Fields:** `passage_id`, `document_id`, `page_id` *(or `page_ids[]` / `start_page_id` pending `ADR-0004`)*, `page_start` (nullable), `page_end` (nullable), `para_start` (nullable), `para_end` (nullable), `section_label` (nullable), `char_start`, `char_end`, `text`, `text_sha256`, `extraction_quality`, `provenance`.

### 2.3 Search API (`GET /search` or `POST /search`)
- **Request:** `query`, `mode` (`lexical` | `semantic` | `hybrid`), `filters` (`court`, `year_from`, `year_to`, `document_type`, `extraction_status` — only where verified metadata supports it), `page`/`cursor`, `page_size`.
- **Response:** `items[]` (each: `document_id`, `passage_id`, title, court, date, verified citation/number, snippet, matched passage, source, extraction-quality indicator, score where feasible), `total_estimate`, `degraded_mode` (`true` + `degraded_reason` + user-visible `notice` on `200 OK` if embedding outage forced BM25-only fallback; otherwise `false`), `coverage_notice`.

### 2.4 RAG API (`POST /rag/query`)
- **Request:** `question`, optional `filters`, optional `session_id` *(multi-turn follow-up behavior pending `ADR-0008` open decision)*.
- **Response:** `answer` (or `null` on abstention / failed validation), `abstained` (`true`/`false`), `abstention_reason` (nullable), `retrieved_passage_ids[]`, `citations[]` (authoritative metadata + locator + verbatim Silver/Gold excerpt resolved server-side from cited `passage_id`), `validation_status` (`ids_verified` | `validation_failed` | `abstained`), `semantic_support_note` (explicit reminder that structural ID check does not replace human verification), `disclaimer`.
- **`validation_failed` safe behavior (deterministic fail-closed default):** If any model-emitted `[passage_id]` is missing from `retrieved_passage_ids[]`, **never return the unverified citation or speculative claim**. Return `answer: null`, `abstained: true`, `abstention_reason: "citation_validation_failed"`, `validation_status: "validation_failed"`, and `citations: []` (with a visible notice directing the user to inspect retrieved primary passages directly).
- **Failure behavior:** If LLM is unavailable/times out (`LLM_TIMEOUT_SECONDS`), return `LLM_UNAVAILABLE` cleanly without breaking non-AI Search/PDF/Workspace endpoints (`NFR-11`).

### 2.5 Workspace & History API (`/workspace/...`, `/history/...`, `/auth/...`)
- **Auth (`/auth`):** Signup, login, logout, current profile/role (`JWT` vs. `HttpOnly` cookie pending **`ADR-0007`**; email password reset deferred/stubbed pending SMTP decision).
- **Workspace (`/workspace`):** User-scoped folders, saved documents/passages, notes, tags (`403`/`404` on cross-user access; `User A` must never read/modify/delete `User B`'s data).
- **History (`/history`):** Per-user paginated search history, viewed documents, and AI sessions (reopen, rename, delete).

### 2.6 Operations & Descriptive Analytics Endpoints (MVP Slices)
- **Admin run logs (`GET /admin/ingestion-runs`):** Protected **strictly by server-side `is_admin` / operator privilege** (distinct from research persona roles `Student`/`Advocate`/`Researcher`/`Faculty`/`General learner`; returns `401` if unauthenticated, `403` if non-admin). Read-only summary of `run_id`, `source_id`, start/end UTC timestamps, status, counts (`total`, `passed`, `warned`, `quarantined`), drift alerts, and error summary (`FR-20`).
- **CaseLens descriptive analytics (`GET /caselens/summary`):** Coverage by court/year/document type/extraction status + volume over time; every payload **must** include `sample_size`, `date_range`, `source_coverage`, and `limitations` (`FR-17`). No win-probability endpoints in MVP.
- **Help & trust feedback (`GET /trust/coverage`, `POST /trust/feedback`):** Visible corpus scope, limitations, and last successful source check. `POST /trust/feedback` requires an **authenticated session** (no anonymous spam), enforces **rate limiting** (`RATE_LIMITED` on excess), validates bounded message length, displays a visible **"Do not submit sensitive personal, client, or confidential case details"** notice, and persists records in **PostgreSQL** (`feedback` table associated with server-derived `user_id` and UTC timestamp; users cannot read other users' submissions, and aggregate/review read access is restricted to `is_admin` / operator accounts) (`FR-21`).

## 3. Open Contract Decisions
- Exact single-page vs. multi-page `Passage` schema (`ADR-0004`).
- `session_id` / Follow-up chat behavior (`ADR-0008`).
- Auth token/cookie & CSRF mechanism (`ADR-0007`).
- Pagination style (`page` vs. `cursor`) and exact OpenAPI contract generated from FastAPI once approved.
