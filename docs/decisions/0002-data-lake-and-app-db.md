# ADR-0002: Data Lake Storage & Transactional Application Database

- **Status:** Proposed (TBD)
- **Date:** 2026-12-31
- **Phase:** Phase 1 (Pending hardware measurement and approval)

## Context
The authoritative draft blueprint (pp. 9–10, 18) separates responsibilities cleanly:
- **Local Bronze/Silver/Gold Data Lake (plain Parquet):** Immutable raw PDFs, processed document/page/passage records, embedding backups, and CaseLens descriptive analytics datasets.
- **PostgreSQL:** Transactional system of record for users, roles, sessions, folders, notes, saved items, search/AI history, and preferences.

The local Windows workstation baseline has a reported **~28.8 GB free on `C:`** and a Blueprint **16 GB RAM** guardrail. Exact current RAM, free disk, and Docker/WSL2 overhead have **not yet been measured**.

## Options Considered

### Option A: Local Parquet lake + PostgreSQL via Docker Compose (resource-limited)
- **Pros:** Matches Blueprint target baseline; reproducible container configuration; clean service isolation.
- **Cons:** Docker Desktop + WSL2 VHDX growth + container images consume substantial disk and memory on a constrained laptop.

### Option B: Local Parquet lake + native Windows PostgreSQL service (no Docker)
- **Pros:** Avoids WSL2/Docker Desktop overhead while keeping PostgreSQL as the real transactional DB.
- **Cons:** Less portable environment setup than Docker Compose.

### Option C: Temporary lightweight local dev fallback (e.g., SQLite for spike only)
- **Pros:** Zero daemon/container overhead if hardware checks block PostgreSQL temporarily.
- **Cons:** Diverges from Blueprint target baseline; must not be misrepresented as final multi-user production storage.

## Decision
**Proposed / TBD.** Target baseline remains **plain Parquet Data Lake + PostgreSQL** (deferring MinIO, Delta Lake, PySpark, Airflow, and Databricks until scale justifies). Docker Compose vs. native PostgreSQL vs. temporary spike fallback will be locked after Phase 1 measurement.

### Storage Layout & Manifest Format (Related to `.gitignore`)
- Store any future Docker bind-mount service data strictly under `/data/` (already ignored via `/data/*`) **or** use Docker named volumes — avoid creating untracked root-level folders such as `./postgres_data` or `./es_data`.
- **Bronze manifest format:** Append-only `jsonl` vs. Parquet manifest table remains **Proposed / TBD** (finalize in Phase 1/2 before writing the ingestion adapter).

### Pending Phase 1 Go/No-Go Criteria (Do Not Invent Limits Before Measurement)
- Measure and record exact free disk on `C:`, total/available RAM, and projected footprint for: (1) workspace/corpus (`.venv`, pip cache, `node_modules`, Parquet lake, model cache) and (2) Docker/WSL2 + container images/volumes.
- **Go (Option A):** Comfortable Windows OS disk and RAM headroom remain with containers capped.
- **Fallback (Option B or C):** Trigger if Docker/WSL2 footprint or concurrent memory usage degrades system stability.

## Consequences
- No Docker images or database servers are installed until Phase 1 measurements are recorded here.
- PostgreSQL never replaces Parquet for raw/processed judgments, and Parquet never stores private user account/session state.

## Validation / Revisit Trigger
- **Validation:** Recorded measurement table in this ADR; clean schema creation and volume persistence test on selected option.
- **Revisit trigger:** Corpus grows beyond single-machine Parquet comfort (evaluate MinIO/Delta Lake/PySpark) or free disk/RAM drops below safe operating headroom.
