# B01 Project setup, configuration, CI database, backups

**Branch:** `feature/be-b01-project-setup` · **Depends on:** scaffold · **Status:** see [README](README.md) §2

## Goal
Give every later session a real PostgreSQL 18 with pgvector in CI and on each laptop, a fixed test layout, JSON logs that carry the request ID into jobs, and the shared OpenTelemetry instruments. Write the backup and restore procedure. The scaffold's config, errors, security headers, CORS and CI lint, audit and secret-scan jobs stay as they are.

## FRD IDs and workflow sections
- NFR-05 (no secret in logs, data in an EU or Middle East region, backups included), NFR-07 (per-RFP cost is observable: the shared metric names), NFR-10 (storage and inference settings are installation choices, not code).
- W §3.3 (stack), W §18.1 (errors and retries), W §18.2 (no RFP text in logs), W §18.5 step 6 (daily backups, file versioning, a tested restore).

## Depends on
The scaffold in `Trafquest-backend`: `app/core/config.py`, `app/core/errors.py`, `app/core/logging.py`, `app/core/security.py`, `app/db/base.py`, `app/db/session.py`, `alembic/env.py`, `tests/conftest.py`, `.github/workflows/ci.yml`. B01 extends them. It rewrites none of them.

## Inputs and outputs
| Output | Path |
|---|---|
| Local database | `compose.yaml`, `docker/initdb/01-create-test-db.sql` |
| CI database and migration check | `.github/workflows/ci.yml` (job `lint-test` gains a service and two steps) |
| JSON log format, job context | `app/core/logging.py` |
| Shared metrics | `app/core/metrics.py` |
| Test layout and DB fixtures | `tests/unit/`, `tests/integration/`, `tests/acceptance/`, `tests/fixtures/`, `tests/conftest.py`, `tests/integration/conftest.py` |
| Alembic test hook | `alembic/env.py` |
| Backup and restore procedure | `docs/backup-restore.md` |
| Setting names for later sessions | this file, §Rules 5 |

## Rules
1. **Database image.** `pgvector/pgvector` with a `-pg18` tag pinned to an exact pgvector release and its digest (for example `pgvector/pgvector:0.8.1-pg18@sha256:…`; take the newest 0.8.x at build time). The same image is used in CI and in `compose.yaml`. Reason: one PostgreSQL 18 with `vector` (B02b, B17a) and `pg_trgm` (B02a) available, and the built-in `uuidv7()` (W §3.3, README §3 Data).
2. **Local compose.** One service `db` on port 5432, a named volume, a `pg_isready` health check, user and password from `.env` (placeholders in `.env.example`). The init script creates a second database `trafquest_test`. No API or worker container: developers run `uvicorn` and, from B06b, the worker on the host.
3. **CI.** Job `lint-test` gets a `services.postgres` block with the same image, `POSTGRES_USER=ci`, `POSTGRES_PASSWORD=ci`, `POSTGRES_DB=ci`, port 5432 and a health check. New env for the job: `DATABASE_URL=postgresql+psycopg://ci:ci@localhost:5432/ci`, `TEST_DATABASE_URL` (same server, database `ci`), `TQ_REQUIRE_DB=1`. New steps before `Tests`: `alembic upgrade head`, then `alembic check` (fails when models and migrations differ; empty until B02a). The other jobs do not change.
4. **Test layout** (README §3 Tests).
   - `tests/unit/`: no database, no network. `tests/test_app.py` moves here unchanged.
   - `tests/integration/`: real PostgreSQL. Marked `integration` (registered in `pyproject.toml`, since `--strict-markers` is on). Without `TEST_DATABASE_URL` they are skipped with a reason; with `TQ_REQUIRE_DB=1` a skip becomes a failure, so CI never passes on skipped database tests.
   - `tests/acceptance/`: one test per AC ID, named `test_ac_<prefix>_<nn>_<what>`. They use the integration fixtures.
   - `tests/fixtures/`: builders for invented data only (documents made by code). Never a real RFP, client or person.
   - Fixtures in `tests/integration/conftest.py`:
     - `migrated_engine` (session scope): runs `alembic upgrade head` once on `TEST_DATABASE_URL`.
     - `db`: one connection, an outer transaction, a `Session(join_transaction_mode="create_savepoint")`, rolled back after each test.
     - `empty_database`: creates `tq_<8 hex>` with `CREATE DATABASE`, yields its URL, drops it. B02a and B02b use it for the upgrade, downgrade, upgrade test.
   - `alembic/env.py` uses `config.attributes["connection"]` when a test passes one; otherwise it keeps reading `DATABASE_URL` from settings as now.
5. **Configuration split.** Deployment values (secrets, endpoints, model IDs, limits that need a restart) are environment variables in `app/core/config.py` and `.env.example`. Values an engineer changes in Admin (review band, confidence bands, OCR page threshold, session and sign-in limits) live in the `setting` table (B02a, seeded by B04, edited in B20). B01 fixes the environment names below. Each owning session adds its fields, defaults and validation, in `config.py` and `.env.example` in the same PR. B01 adds none of them.

| Area | Names | Added and filled by |
|---|---|---|
| Worker | `WORKER_CONCURRENCY`, `JOB_MAX_ATTEMPTS`, `JOB_RETRY_BASE_SECONDS` | B06b |
| Storage | `STORAGE_BACKEND` (`object_store` or `local_fs`, the `storage_backend` enum), `STORAGE_BUCKET`, `STORAGE_LOCAL_ROOT`, `UPLOAD_MAX_BYTES` | B06a |
| OCR | `DOCUMENTAI_PROJECT_ID`, `DOCUMENTAI_LOCATION` (`eu`), `DOCUMENTAI_PROCESSOR_ID`, `OCR_MAX_CONCURRENCY` | B07 |
| Inference | `DEPLOYMENT_MODE` (`cloud` or `local`), `VERTEX_PROJECT_ID`, `VERTEX_LOCATION` (`eu`), `GEMINI_MODEL`, `GEMINI_SECOND_READ_MODEL` (empty = off), `EMBEDDING_MODEL`, `EMBEDDING_DIMENSIONS`, `AI_MAX_CONCURRENCY`, `AI_TIMEOUT_SECONDS` | B09 |
| Cost | `GEMINI_PRICE_INPUT_PER_MTOK_USD`, `GEMINI_PRICE_OUTPUT_PER_MTOK_USD`, `AI_COST_LIMIT_USD_PER_RFP`, `AI_COST_LIMIT_USD_PER_PAGE`, `AI_COST_LIMIT_USD_MAX` | B09 |

6. **Request ID into jobs.** `app/core/logging.py` gains `job_id_var` (default `-`) and a context manager `job_context(job_id, request_id)` that sets both context variables and resets them on exit. The enqueue side (B06b) copies `request_id_var.get()` into `background_job.request_id`. The worker wraps each task in `job_context(row.id, row.request_id)`, so its log lines and its `audit_entry.request_id` carry the request that started the job (README §3 Observability).
7. **JSON logs.** The formatter writes one JSON object per line with `ts`, `level`, `logger`, `msg`, `request_id`, `job_id`, plus `exc_type` on errors. It uses the standard `json` module, keeps `_ContextFilter` and `redact()`, and adds no dependency. This makes the scaffold's key=value lines match README §3 ("structured JSON logs").
8. **Metrics.** `app/core/metrics.py` gets a meter from the pinned `opentelemetry-api` (`metrics.get_meter("trafquest")`) and creates the shared instruments once. Sessions import them; they never create their own copy of these.

| Instrument | Kind, unit | Attributes | Recorded by |
|---|---|---|---|
| `tq.job.stage.duration` | histogram, s | `job_kind`, `stage`, `outcome` | B06b runner |
| `tq.ai.tokens` | counter, tokens | `purpose`, `direction` (`input`, `output`) | B09 |
| `tq.ai.cost` | counter, USD | `purpose` | B09 |
| `tq.failures` | counter | `code` | `app/core/errors.py` handlers (B01), job failures (B06b) |

   Without an SDK the API calls are no-ops. Exporting needs `opentelemetry-sdk` and an exporter, which are new dependencies. No exporter is added (BQ31): the Admin health screen (B20) shows the platform's health, and the instruments stay in place for a later tool.
9. **`GET /health` does not change.** `/health` stays liveness (no database). `/health/ready` keeps `SELECT 1`. Component checks for database, storage and inference are B20 (`POST /settings/deployment/health-checks`). B03 keeps both health routes outside the session check.
10. **`current_user`.** B01 adds no placeholder. Until B03 the only routes are the health routes, and every session with a protected route depends on B03.
11. **Backup and restore** (`docs/backup-restore.md`, W §18.5 step 6). The document has these parts:
    - **Cloud mode:** managed PostgreSQL daily automated backups plus point-in-time recovery, in the same EU or Middle East region as the database (NFR-05). Object versioning and soft delete on the storage bucket. Retention (BQ30, confirmed): 30 days for backups, 7 days for point-in-time recovery. Server logs are kept 30 days.
    - **Local mode (NFR-10):** a nightly `pg_dump --format=custom` and a copy of the `STORAGE_LOCAL_ROOT` folder to a second disk, kept for the same period.
    - **Restore test:** done at installation and after every major upgrade.
      1. Restore into a new instance or database, never over the live one.
      2. `alembic current` equals `alembic heads`.
      3. Row counts of `rfp`, `source_document`, `audit_entry` and `rate_table_version` match the source at backup time.
      4. `GET /health/ready` is 200 against the restored database.
      5. Sign in and open one invented RFP and one of its stored files.
      6. Record the date, the person and the result in the handover checklist.
    - **Who:** backups and keys belong to TrafQuest's project. PragetX access is removed at handover (W §18.5 step 7). Backups hold RFP data, so access follows the same rules as the database.

## Data
- No tables and no migration. `alembic upgrade head` is a no-op until B02a.
- No seed data.

## API
`GET /health` and `GET /health/ready`: unchanged (Rules 9). No frontend session calls them (README §6).

## Background jobs
None. B01 provides `job_context(...)` for B06b.

## Errors
No new `AppError` subclass. The existing handlers add `tq.failures` with the error code. The response body does not change.

## Security and audit
- Compose and CI credentials are placeholders (`ci`/`ci`, `change-me`). `.env` stays git-ignored. Gitleaks keeps scanning.
- JSON logs keep the redaction filter. A unit test proves a password and a DSN password are masked in the JSON output.
- Backups follow NFR-05: same region, TrafQuest-owned.
- No audit rows: B01 writes nothing.

## Scale and performance
- CI: the PostgreSQL service adds about 10 to 20 seconds. The 15-minute job timeout stays.
- Integration tests roll back one transaction per test instead of recreating tables. Only the migration round-trip tests create a database.

## Observability
- Log fields: `ts`, `level`, `logger`, `msg`, `request_id`, `job_id`. No RFP text, password, token or DSN, ever.
- Metrics: the four shared instruments in Rules 8.
- Request ID: from `X-Request-ID` (or generated) in `security.py`, into `background_job.request_id`, back into `request_id_var` in the worker through `job_context`.

## Tests
- **Unit**
  - Each log line is valid JSON with `request_id` and `job_id`.
  - `job_context` sets and then resets both variables.
  - Redaction still masks secrets in JSON lines.
  - The four instruments exist, and recording on them does not raise.
  - An `AppError` response still has the scaffold's shape.
- **Integration**
  - `server_version_num` is 180000 or higher.
  - `SELECT uuidv7()` works.
  - `vector` and `pg_trgm` appear in `pg_available_extensions`.
  - `empty_database` creates and drops a database.
  - The `db` fixture rolls back: a temp table row is gone in the next test.
  - With `TQ_REQUIRE_DB=1` and no URL, the suite fails instead of skipping.
- **Acceptance:** none. B01 covers no AC ID.
- **Fixtures:** none beyond the database fixtures.

## Out of scope
- Tables and migrations (B02a, B02b). Settings fields and their values (sessions in Rules 5).
- Container images for the API and the worker, and the deployment pipeline. No session in README §2 owns them yet (reported).
- OpenTelemetry SDK and exporter (Rules 8). Deployment health checks (B20). The cleanup job (B06b).

## As built (G1, 17 December 2026)
- Image `pgvector/pgvector:0.8.7-pg18` pinned by digest in `compose.yaml` and CI.
- Without Docker, a local PostgreSQL 18 works: a role with `CREATEDB` and the databases `trafquest` and `trafquest_test` (backend README). The `vector` extension test is skipped there; with `TQ_REQUIRE_DB=1` (CI) it fails instead.
- `TEST_DATABASE_URL` is read from the environment or `.env`. Tests in `tests/integration` and `tests/acceptance` get the `integration` marker from their folder.
- Error logs carry `exc_type` only, never the exception text or traceback (it can hold document text).
- Shared API models added here (G1 prompt): `ApiModel`, camelCase `StrictModel`, `Page[T]`, `VersionedBody` and the `PageQuery` dependency (`page` 1, `pageSize` 50, max 200) in `app/api/schemas.py`.

## Done
- [ ] README §7 checklist
- [ ] CI runs integration tests against the pinned pgvector PostgreSQL 18 image, and `alembic check` passes
- [ ] `docker compose up db`, then `pytest`, passes on a clean laptop, with integration tests not skipped
- [ ] `docs/backup-restore.md` written, with the restore test steps
- [ ] Logs are JSON lines, and a job log line shows the request ID that started it
