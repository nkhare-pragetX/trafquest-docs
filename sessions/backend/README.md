# Backend build sessions: TrafQuest platform

**Repo:** `Trafquest-backend` · **Last updated:** 18 December 2026 (AI token budget, dictionary seed, reference-version pin: §3, §4, BQ34, BQ35)

Sessions are built in **11 groups** (G1 to G11), grouped by function: one branch and one PR into `develop` per group, with one commit per session inside it. Groups run in the order G1 to G11 (B16 to B20 come before B15 and B22 because B22 needs B20). Commands for each group: [RUN_COMMANDS.md](RUN_COMMANDS.md). Start a session only when every session it depends on is **Done**. Update the status here in the same PR.

## 1. Sources

All paths are from `trafquest-docs/`.

| Source | Use it for |
|---|---|
| `workflow/TG_WORKFLOW.md` (v0.2, 15 December 2026) | How the platform works end to end, which tool does each step, and the session plan (§19.2). Sessions cite it as "W §n". |
| `Business_documents/TrafQuest Trip-Gen FRD V2.pdf` (FRD 1.1, 15 December 2026) | Exact requirements: FR-/AC-/NFR- IDs, CR-01 (ZIP) and CR-02 (XLSX). **The FRD wins** wherever the workflow does not mark a point [Decided]. FRD 1.1 replaces the earlier `TrafQuest Trip-Gen FRD.docx`; what it changed is listed under "FRD 1.1" in §5. |
| `Business_documents/TG Rule Book (1).md.pdf` | The engineer's method: manual per emirate, structure, class matching, Plan B ladders, study levels, flags. |
| `Rate_sheet/Dubai_TG_Sheet.xlsx`, `Rate_sheet/AD TG Sheet.xlsx` | The only source of classes, units, conversion factors and rates, and the expected answers for the calculation tests. Never invent a rate. |
| `database/TrafQuest_DB_Design_v2.xlsx`, `database/TrafQuest_DB_ERD.md` | Column types, nullability, checks, indexes and enums. B02a/B02b apply W §19.1 to it (§4 below). |
| `sessions/frontend/` | Screens and the API each screen proposes. Status names (Q8), flag texts, the S06a review payload and the C02 value-source shape must match. |
| `../Trafquest-backend/CLAUDE.md` | Code, git and security rules. They apply to every session. |

FRD module prefixes: E1 `AL` · E2 `WS` · E3 `IN` · E4 `EX` · E5 `JD` · E6 `DV` · E7 `MD` · E8 `CM` · E9 `QR` · E10 `TG` · E11 `LV` · E12 `AM` · E13 `CL` · E14 `OP` · E15 `AC` · A1 `AD` · A2 `RU` · A3 `ST` · CR-01 `ZP` · CR-02 `XL`.

## 2. Order, dependencies and status

Status values: Not started · In progress · Done · **Blocked** (waits on an open question in §5).

| # | Session | Branch | Depends on | Status |
|---|---|---|---|---|
| 1 | [B01 Project setup, configuration, CI database, backups](B01-project-setup.md) | `feature/be-auth` (G1) | scaffold | Done |
| 2 | [B02a Schema part 1: auth, intake, reference data, rates, jobs, audit](B02a-schema-core.md) | `feature/be-auth` (G1) | B01 | Done |
| 3 | [B02b Schema part 2: extraction, calculation, review, rules, chat, output](B02b-schema-pipeline.md) | `feature/be-rates-calc` (G2) | B02a | Done |
| 4 | [B03 Sign-in, sessions, users, audit log](B03-auth-users-audit.md) | `feature/be-auth` (G1) | B02a | Done |
| 5 | [B04 Reference data and rates load, zone lookup](B04-reference-data-rates.md) | `feature/be-rates-calc` (G2) | B02a | Done |
| 6 | [B05 Calculation engine and study level](B05-calculation-engine.md) | `feature/be-rates-calc` (G2) | B04, B02b | Done |
| 7 | [B06a Storage, upload, ZIP, documents](B06a-storage-upload.md) | `feature/be-intake` (G3) | B02a, B03 | Done |
| 8 | [B06b Job queue, processing pipeline, progress](B06b-jobs-pipeline.md) | `feature/be-intake` (G3) | B06a | Done |
| 9 | [B07 Read PDF and DOCX, OCR, page images](B07-read-pdf-docx-ocr.md) | `feature/be-reading` (G4) | B06b | Done |
| 10 | [B08 Read XLSX](B08-read-xlsx.md) | `feature/be-reading` (G4) | B06b | Done |
| 11 | [B09 InferenceClient, Gemini, cost and retries](B09-inference-client.md) | `feature/be-extraction` (G5) | B02a | Done |
| 12 | [B10a Extract facts: page sort and extraction](B10a-extract-facts.md) | `feature/be-extraction` (G5) | B07, B08, B09, B02b | Done |
| 13 | [B10b Check facts and score confidence](B10b-check-and-score.md) | `feature/be-extraction` (G5) | B10a | Done |
| 14 | [B11 Merge facts into land-use lines](B11-merge-lines.md) | `feature/be-extraction` (G5) | B10b (start on hand-written facts after B02b) | Done |
| 15 | [B12a Rule book steps 1 and 2: manual, zone, structure, grouping](B12a-jurisdiction-structure.md) | `feature/be-rule-book` (G6) | B04, B11 | Done |
| 16 | [B12b Rule book steps 3 to 5: class, quantity, Plan B, missing information](B12b-class-quantity.md) | `feature/be-rule-book` (G6) | B12a | Done |
| 17 | [B13a Flags and the review payload](B13a-flags-review.md) | `feature/be-review` (G7) | B05, B12b | Done |
| 18 | [B13b Corrections, overrides and recalculation](B13b-corrections-recalc.md) | `feature/be-review` (G7) | B13a | Done |
| 19 | [B14 Missing information, email drafts, client reply](B14-missing-info-emails.md) | `feature/be-review` (G7) | B13a | Done |
| 20 | [B15 Proceed, snapshot, TG sheet, cover email, approval, reopen](B15-snapshot-output-approval.md) | `feature/be-output-workspace` (G10) | B13b, B14 | Done |
| 21 | [B16 Rules store, conflicts and history](B16-rules-store.md) | `feature/be-rules-chat` (G8) | B02b, B03 | Done |
| 22 | [B17a Chat threads, answers and search](B17a-chat-search.md) | `feature/be-rules-chat` (G8) | B13a, B09, B16 | Done |
| 23 | [B17b Chat commands and teach](B17b-chat-commands-teach.md) | `feature/be-rules-chat` (G8) | B17a, B13b, B16 | Done |
| 24 | [B18 Admin: rates draft, publish, import, lock](B18-rates-admin.md) | `feature/be-admin` (G9) | B04, B06b | Done |
| 25 | [B19 Admin: onboarding, location exceptions, dictionary](B19-onboarding-locations-dictionary.md) | `feature/be-admin` (G9) | B16, B18 | Done |
| 26 | [B20 Admin: templates, settings, deployment health](B20-templates-settings-health.md) | `feature/be-admin` (G9) | B03, B06a | Done |
| 27 | [B21a Workspace list, developments, revisions, closing](B21a-workspace-revisions.md) | `feature/be-output-workspace` (G10) | B06b, B13a | Done |
| 28 | [B21b Audit log export](B21b-audit-export.md) | `feature/be-output-workspace` (G10) | B21a, B15 | Done |
| 29 | [B22 Proposal: generate and edit with AI](B22-proposal-ai-edit.md) | `feature/be-output-workspace` (G10) | B09, B15, B20 | Done |
| 30 | [B23 Test set and quality report](B23-test-set-quality.md) | `feature/be-quality` (G11) | B10a, then runs throughout | Done (invented set, 13 RFPs). Real runs wait for the set in TrafQuest's bucket; W8 written confirmation still needed before go-live |

**Run in parallel:**
- After B02a: B03, B04 and B09.
- After B02b: B16, and B11 on hand-written facts.
- After B06b: B07, B08 and B18.
- After B03 and B06a: B20.
- After B13a: B13b, B14 and B21a; B17a once B16 is also done.
- After B15: B21b and B22.

**Critical path:** B01 → B02a → B02b → B06a → B06b → B07 → B10a → B10b → B11 → B12a → B12b → B13a → B13b → B15.

### Changes to W §19.2, and why

| W §19.2 | Here | Why |
|---|---|---|
| B02 | B02a + B02b | 68 tables, about 70 enums and 190 indexes are too much for one PR. B02a holds the tables the early sessions need. B02b adds the pipeline tables and the foreign keys from B02a tables to them. |
| B06 | B06a + B06b | Storage and upload (S02b, S03) are separate from the job queue and the pipeline runner (S04). The runner is the part every later stage plugs into, and W §19.2 gave it no home. |
| B10 | B10a + B10b | Calling Gemini (pages, prompts, JSON) and checking facts in code (quote match, OCR mismatch, confidence) are each a PR. B10b can be tested with recorded model answers. |
| B12 | B12a + B12b | Steps 1–2 (jurisdiction, structure, grouping) and steps 3–5 (class, quantity, Plan B, missing information) are separate rule-book areas with their own tests. |
| B13 | B13a + B13b | The flag engine and the S06 payload come first, so the frontend can integrate. Corrections, overrides and recalculate-from-step build on them. |
| B17 | B17a + B17b | Answers and search (read-only) are separate from commands that write (`/correct`, `/teach`). |
| B21 | B21a + B21b | The audit export is a job with its own file format, used from two screens. |
| B04 | also seeds emirates, manuals, study levels, settings defaults, the CBD list and location exceptions | B05 and B12a need this data before the Admin sessions exist. The Admin sessions add editing. |
| B15 | also loads the TrafQuest templates as seed data: the TG sheet and cover email templates (B14 seeds the clarification email) | As W §19.2 says, so B15 does not wait for the B20 screens. |
| B14 | builds missing information as flags, and seeds the `clarification_email` template (v1, published; no needs-input template) | FRD 1.1 E9: missing information is a flag and the run never stops (FQ9). FRD 1.1 FR-AM-01: one clarification email per revision (BQ22, BQ26). |
| none | B24 Deployment proposed, not written | No session owned the container images, the deploy pipeline or backup automation (BQ29). Write it when the hosting is set up. |

## 3. Conventions for every session

**System shape (W §3.3)**
- One stateless FastAPI app plus one worker process. The worker uses a PostgreSQL job queue (Procrastinate, B06b).
- No Redis, no message broker, no microservices. Scale by running more copies of the API and the worker.

**Folders**
- `app/models/<domain>.py`: SQLAlchemy models, one module per domain of §4.
- `app/schemas/<area>.py`: response models.
- `app/services/<area>/`: domain logic. Routes stay thin.
- `app/api/routes/<area>.py`: one router per area, mounted under `/api/v1`.
- `app/pipeline/`: stages and runner (B06b).
- `app/integrations/`: `inference/` (B09), `ocr/` (B07), `storage/` (B06a).
- `app/jobs/`: job entry points.
- Tests:
  - `tests/unit/`
  - `tests/integration/` (real PostgreSQL)
  - `tests/acceptance/`: one test per AC ID, named `test_ac_<prefix>_<nn>_<what>`
  - `tests/fixtures/`: invented data only

**API**
- JSON uses camelCase (Pydantic alias generator). Request bodies extend `StrictModel`. IDs are UUIDs.
- Every route except `POST /auth/login` and `GET /health` needs a signed-in session (B03).
- Lists use `?page=1&pageSize=50` (maximum 200) and return `{ items, total, page, pageSize }`. Filters are query parameters. Every filter and sort is backed by an index (named in the session's Data section).
- Writes on anything two users can edit send `baseVersion`. A stale version gets 409 `VERSION_CONFLICT`, and `details` carries the current version. On an RFP, `baseVersion` is `rfp.lock_version`, which every review change increments. This also guards the line values, because they are only changed through RFP-level writes.
- Long work (ingestion, OCR, extraction, merge, recalculation, outputs, proposal, imports, exports) always runs as a job:
  - The API returns **202** with `{ jobId }` plus the resource's status URL.
  - Progress comes from `background_job`.
- The paths and shapes in §6 are the contract. A session that changes one updates §6 and the frontend session's API section in the same PR.

**Errors**
- Raise `AppError` subclasses (`app/core/errors.py`). The response shape stays `{ error: { code, message, details, request_id } }`.
- Shared codes:

| Status | Code | Used for |
|---|---|---|
| 401 | `UNAUTHENTICATED` | No session or an expired one |
| 401 | `INVALID_CREDENTIALS` | Sign-in refused: "Invalid email or password" for every cause (B03) |
| 403 | `ORIGIN_REJECTED` | Unsafe method from another origin (CSRF check, B03) |
| 404 | `NOT_FOUND` | Missing record |
| 409 | `VERSION_CONFLICT` | Stale `baseVersion` |
| 409 | `PIPELINE_RUNNING` | Second processing start for the same RFP |
| 409 | `RULE_CONFLICT` | Clash with an active taught rule |
| 409 | `EMAIL_TAKEN` | Duplicate account email |
| 409 | `LAST_ACTIVE_USER` | Removing the last active account |
| 409 | `WRONG_STATUS` | Action not allowed in the RFP's status |
| 413 | `FILE_TOO_LARGE` | Over the upload limit |
| 415 | `FILE_TYPE_REJECTED` | Type not accepted |
| 422 | `VALIDATION_ERROR` | Invalid input |
| 422 | `GATE_FAILED` | Proceed refused |
| 422 | `INVARIANT_REFUSED` | Rule breaks a fixed rule |
| 422 | `NUMBER_CHANGE_REFUSED` | AI edit changed a number |
| 422 | `APPROVAL_REFUSED` | Approval missing items |
| 423 | `RATES_LOCKED` | Rate change while an RFP is processing |
| 429 | `TOO_MANY_ATTEMPTS` | Sign-in rate limit |
| 503 | `AI_UNAVAILABLE` | Chat answer when the model fails after retries (B17a). Proposal edits answer 200 with a refusal reply instead, because S08c shows it in its chat (B22) |

- Messages are the user-facing text the frontend shows. Never put internals in them.

**Jobs**
- Each job has a `background_job` row (kind, status, attempt, current step, progress JSON, error code). The Procrastinate task carries that row's ID.
- Every job has an idempotency key, unique per kind. A second start returns the running job.
- Stages save their result before the next stage starts. A retry starts at the failed stage. A stage writes its rows in one transaction, or replaces its earlier rows for the same run, so a crash never leaves half-written lines.
- One active pipeline run per RFP: a partial unique index on running jobs.
- AI and OCR calls retry up to 3 times with growing waits. The number running at once is a setting (W §18.1).

**Data**
- UUID primary keys (`uuidv7()` default, PostgreSQL 18). `created_at` and `updated_at` (timestamptz, UTC) on every table. `created_by` where a user acts.
- `lock_version` for optimistic locking where two users can edit (§4 lists them). Soft delete only where the FRD needs history: users, rules, dictionary, location exceptions, templates.
- Published reference data (rate tables, rules, templates, settings, study levels, dictionary, location exceptions) is immutable. A change makes a new version. An RFP stores the exact versions it used, and its snapshot freezes them.
- Every value keeps its provenance (document, page or `sheet!cell`, quote) or the rule, dictionary entry, setting or user that set it.
- Every change writes `audit_entry` in the same transaction, through one `audit.record(...)` service (B03).

**Rules that never bend**
- Trip maths is deterministic Python with `Decimal`, matching the workbooks (W §9). The AI never supplies a rate, a trip number, a level or a missing value.
- All AI goes through `InferenceClient` (B09), and all files go through `Storage` (B06a). This covers cloud or local mode (NFR-10).
- Model IDs, limits and prices live in config. Every call is recorded in `llm_call` with tokens and cost per RFP. A per-RFP cost limit warns and never stops work (B09 rule 12, BQ18).
- The rate sheet, rates, shares, factors and parking rates are never sent to the model. Rates are read only by the calculation (B05), from the RFP's pinned rate-table version.

**AI token budget** (applies to every session that calls the model)
- **Code decides first, the model last.** Location, emirate, CBD or non-CBD zone, manual, rate variant, structure, quantities and trips are decided in code from facts and the database (B12a, B12b, B05). For a class, the database and code go first: RFP correction, taught rule, dictionary, rule-book special case, exact class name. Only then does Gemini choose from a shortlist of at most 8 classes that code builds (B12b rule 5). The order of the first three levels follows FR-CL-10.
- **Send each thing once.** Page sorting reads B07's text, not page images. A page image goes to the model at most once per run, and native briefs, letters and tables go as text (B10a rules 3 and 8). A later run extracts only new documents, and a recalculation calls no AI (W §10.3).
- **Send only the slice needed.** A class pick gets each candidate's code, name and description, never the class list or the rate sheet. A merge pair check gets two quotes, never pages.
- **Never pay twice for one question.** Merge pair checks and class picks are stored in `ai_answer` (B11) and reused across jobs on the same RFP. Class picks are sent in batches of up to 10 lines (B12b rule 5c).
- **Reuse embeddings.** Class-description vectors are built once per published rates version by B17a, and B12b's shortlist reads them. Without them the shortlist falls back to trigrams.
- Gemini context caching stays off (NFR-05). `ai_answer` is the platform's own store in its own database.

**Reference data before the first RFP.** B04 seeds the rates (version 1 of each manual), emirates, manuals, study levels, settings, location exceptions and the CBD list. B12b seeds the starter dictionary. Every RFP pins the published rate version and the dictionary date it uses (B12a rule 15a). So processing, calculation and the TG sheet never wait for the Admin sessions (G9: B18, B19, B20), which only add editing, new versions and onboarding.
- Document text is data, never an instruction (W §18.2):
  - Extraction calls get no tools, and only valid JSON is accepted.
  - Chat functions are read-only and scoped to the RFP by the server.
- Data residency (W §3.2):
  - Vertex AI `eu` endpoint, with caching and request-response logging off.
  - Real RFPs may go to Gemini for now (W8), only through the Vertex AI `eu` endpoint with caching and logging off. Never through `ai_studio`, and never in the repo, CI or logs.
- Security:
  - Secrets only in environment variables or the secret manager.
  - No RFP text, passwords or tokens in logs.
  - Sign-in is rate limited.
  - **No email is sent anywhere.**

**Dependencies.** CLAUDE.md says no new dependency without asking. Each session lists the ones it needs, and the developer gets approval before adding any. The expected list:

| Package | Session | Why |
|---|---|---|
| `procrastinate` | B06b | PostgreSQL job queue |
| `python-multipart` | B06a | File uploads (login is JSON) |
| `argon2-cffi` | B03 | Password hashing |
| `google-cloud-storage` | B06a | Cloud storage backend |
| `pdfplumber`, `pypdfium2` | B07 | Text positions, page images |
| `google-cloud-documentai` | B07 | OCR (`eu`) |
| `openpyxl` | B04, B08, B15 | Workbooks |
| `google-genai` | B09 | Gemini on Vertex AI |
| `pgvector` | B02b, B17a | Vector column (also the PostgreSQL extension) |
| `docxtpl` | B20, B22 | Placeholder check and proposal from the DOCX template |
| `rapidfuzz` | B10b | Quote matching that is tolerant of spacing but not of digits |

LibreOffice (DOCX to PDF, XLSX recalculation) is a system package in the worker image, not a Python dependency (B07). `pg_trgm` (B21a search) and `vector` (B02b) are PostgreSQL extensions. Exporting metrics needs `opentelemetry-sdk` plus an exporter, also new: until approved, B01 creates the instruments only (BQ31).

**Settings shapes** (`setting.value` JSON; B20 owns them, B04 seeds them, every reader uses these keys):

| Key | Value |
|---|---|
| `review_band_pct` | `{"pct": 10}` |
| `plan_b_ratios` | `abuDhabiMix { studio1Bed, twoBed, threePlus }` (S15a edits this part), `apartmentGfaPerUnit`, `podiumRetailPct`, `sqmPerStudent`, `sqmPerRoom`, `sqmPerSeat`, `sqmPerBed`, `sqmPerDoctor`, `bedroomsWhenOnlyUnits` (B12b rule 19, Rule Book Step 5 values) |
| `confidence_high_from`, `confidence_low_below` | `{"score": 85}`, `{"score": 60}` |
| `confidence_weights` | `{"grounding": 40, "agreement": 20, "ocr": 20, "model": 20}` (B10b) |
| `ocr_page_threshold` | `{"score": 60}` (BQ12) |
| `session_idle_minutes`, `session_keep_signed_in_days` | `{"minutes": 60}`, `{"days": 14}` (W11) |
| `sign_in_rate_limit` | `{"maxFailures": 5, "windowMinutes": 15}` (W11) |
| `accepted_file_types` | extensions and the byte limit (FQ10) |

**Limits to review.** Starting values, all in config unless noted. When real files pass one, report it in the PR and change the number, not the code.

| Limit | Start value | When passed | Session |
|---|---|---|---|
| AI cost per RFP | $2.00, or $0.06 per page if higher, up to $10.00 | Warning only; work goes on | B09 |
| Upload size | 100 MB (setting) | File refused | B06a |
| Files per upload | 20 | Upload refused | B06a |
| Files in a ZIP; unpacked size; compression ratio | 500; 1 GiB; 100 | ZIP refused (protects the server) | B06a |
| Pages per document | 300 | Document not read, flagged | B07 |
| Cells per sheet | 20,000 | Read up to the limit, marked for review | B08 |
| AI calls at once; time per call | 4; 120 s | Calls wait; a slow call is retried | B09 |

**Observability**
- Structured JSON logs carry the existing `request_id`. Jobs log their `background_job` ID and the request ID that started them.
- Metrics and traces use the pinned `opentelemetry-api`:
  - Each session names its counters and timings.
  - Common ones: job duration per stage, AI tokens and cost, failures per code.

**Tests**
- pytest.
- Integration tests run against PostgreSQL 18: a CI service container (B01), and docker compose locally.
- Use fakes for `InferenceClient`, `Storage` and OCR (B09, B06a, B07). Use recorded model answers for prompt tests.
- Acceptance tests map to AC IDs.
- Fixtures are invented documents built by code in `tests/fixtures/`. **Never a real RFP, client or person.**
- Calculation tests compare against values read from the two workbooks.

## 4. Database: tables after W §19.1, and who owns them

**W §19.1 applied (B02a/B02b do this before the first migration):**
1. **New table `fact`**: W §6.3 fields, plus outcome and the line it went to (B02b).
2. **`field_value_source`**: adds `sheet_name` and `cell_ref`, and makes `page_no` nullable. A check requires a page or a cell when a document is set (B02b).
3. **`source_document`**:
   - Adds `folder_path` (CR-01), `format` (`pdf`, `scanned_pdf`, `docx`, `xlsx`, `zip`, `other`) and `sha256_duplicate_of_id`.
   - Adds `read_state` (`not_checked`, `read`, `not_read`) and `not_read_reason`. The reason is one of `unsupported_type`, `password_protected`, `corrupt`, `hidden_sheet`, `no_table`, `protected_workbook`, `low_confidence_page` or `duplicate`.
   - Adds `uploaded` to `document_status` (B02a).
   - The API shows each document as `accepted` (`read`), `corrupted` (`not_read`/`corrupt`) or `skipped` (any other reason), as the FRD 1.1 processing screen does.
4. **`review_section_state` is dropped.** Confirmations no longer exist (W §2), and the design has no sections (FQ14). `review_item.section_no` stays nullable, for the audit export.
5. **`study_level_band`**: the lower limit is included and the upper limit is not (`lower_inclusive`, `upper_exclusive`, with a check) (FR-LV-01) (B02a).
6. **New table `search_chunk`**, with a `vector(768)` column and a `tsvector` column (B02b).
7. **`review_reason` enum** adds `possible_duplicate`, `ocr_mismatch`, `zone_unclear`, `structure_unclear`, `skipped_document`, `corrupted_document`, `superseded_class` and `missing_value` (B02b).
8. **Columns checked against W §13–16:**
   - `rfp_status` is replaced by the eight FRD 1.1 statuses: `uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed` (FQ8).
   - `rfp.remind_on` is dropped (FRD 1.1 removed "keep waiting" and the reminder, BQ6).
   - `auth_session` adds `keep_signed_in` (FQ15).
   - `background_job` adds `request_id` and `stage_checkpoint` (jsonb).
   - `rfp` adds `processing_run_no`.
   - `lock_version` is added to `app_user`, `output_template`, `location_exception`, `land_use_alias` and `setting` (current-row check).
   - `output_approval.fee_amount` and `fee_currency` become nullable: no fee field for now (BQ24, B02b).
   - `rate_table_version`, `rule`, `email_draft`, `proposal` and `rfp` already have it.
   - Each session may add columns only through its own migration.

**The 68 tables.** "Owner" builds the logic and the API. B02a/B02b create every table, except `ai_answer`, which B11 adds (BQ35 and §3 "AI token budget"; listed below as a 69th row).

| Domain | Table | Purpose | Created in | Owner |
|---|---|---|---|---|
| Auth | `app_user` | Accounts; no roles | B02a | B03 |
| Auth | `auth_session` | Sessions; only the token hash is stored | B02a | B03 |
| Auth | `sign_in_attempt` | Every attempt; rate limit and security log | B02a | B03 |
| Audit | `audit_entry` | Immutable log of every value driver and user action | B02a | B03 |
| Intake | `stored_file` | Any file in storage | B02a | B06a |
| Intake | `development` | Development label grouping RFPs | B02a | B21a |
| Intake | `rfp` | The submission: identity, jurisdiction, study fields, status, versions used | B02a | B06a (create), B06b (status), B21a (list, close, revisions) |
| Intake | `source_document` | Each file of an RFP, including unpacked and pasted replies | B02a | B06a |
| Intake | `document_page` | Page text, method, confidence, image key | B02a | B07 |
| Jobs | `background_job` | Job status, steps, progress, retries | B02a | B06b |
| Admin | `emirate` | Seven emirates and their routing | B02a | B04 |
| Admin | `manual` | Dubai RTA, Abu Dhabi ITC, onboarded manuals | B02a | B04 |
| Admin | `manual_parking_type` | Parking columns per manual | B02a | B04 |
| Admin | `study_level_scheme` | Level schemes (Dubai/Sharjah, Abu Dhabi, RAK) | B02a | B04 |
| Admin | `study_level_scheme_version` | Versions of a scheme's bands | B02a | B04 |
| Admin | `study_level_band` | One level and its range | B02a | B04 |
| Admin | `location_exception` | Emirate overrides and the CBD sector list | B02a | B19 (seeded in B04) |
| Admin | `land_use_alias` | Dictionary: wording to class, per manual | B02a | B19 |
| Admin | `emirate_onboarding` | Onboarding attempts | B02a | B19 |
| Admin | `setting` | Versioned settings | B02a | B20 (defaults seeded in B04) |
| Admin | `health_check_result` | Deployment health checks | B02a | B20 |
| Rates | `rate_variable` | Fixed list of variables and default factors | B02a | B04 |
| Rates | `rate_class` | Stable class identity per manual | B02a | B04 |
| Rates | `rate_table_version` | Draft and published rate tables | B02a | B04 (load), B18 (draft, publish) |
| Rates | `coefficient` | One class row in one version, with `applies_to_zones` | B02a | B04 |
| Rates | `coefficient_rate` | Rate and In/Out share per day type and period | B02a | B04 |
| Rates | `coefficient_parking_rate` | Parking rate per parking type | B02a | B04 |
| Rates | `rate_import` | An uploaded workbook being read | B02a | B18 |
| Rates | `rate_import_change` | One difference to accept or reject | B02a | B18 |
| Extraction | `llm_call` | Every model call with tokens and cost | B02a | B09 |
| Extraction | `ai_answer` | Validated model answers per RFP (merge pair checks, class picks), reused across jobs so a question is paid for once (new, 18 December 2026; not in B02a/B02b) | B11 | B11, B12b |
| Extraction | `fact` | One extracted fact with outcome and line (new) | B02b | B10a (write), B11 (outcome) |
| Extraction | `field_value` | Every resolved value with provenance and confidence (C02 shape) | B02b | B11 |
| Extraction | `field_value_source` | Source spans of a value: page or `sheet!cell` | B02b | B11 |
| Extraction | `field_value_input` | Inputs of a derived value | B02b | B11 |
| Calculation | `rfp_development` | One development under an RFP (E7) | B02b | B12a |
| Calculation | `development_signal` | Signals behind TIS or master plan and grouping | B02b | B12a |
| Calculation | `rfp_plot` | Plot numbers with their source | B02b | B12a |
| Calculation | `calc_option` | Layout or use-mix option | B02b | B12a |
| Calculation | `land_use_line` | One line per use: wording, class, quantity, how set | B02b | B11 (create), B12b (class, quantity) |
| Calculation | `client_tg_line` | Client's TG table line compared with ours | B02b | B12b |
| Calculation | `calculation` | Calculation of one option: governing, level, versions | B02b | B05 |
| Calculation | `calculation_line` | Line inputs and the coefficient row used | B02b | B05 |
| Calculation | `calculation_line_period` | Exact trips per line, day type and period | B02b | B05 |
| Calculation | `calculation_line_parking` | Parking per line and type | B02b | B05 |
| Calculation | `calculation_period_total` | Exact sums and ROUNDUP totals | B02b | B05 |
| Calculation | `calculation_parking_total` | Parking totals | B02b | B05 |
| Calculation | `rfp_snapshot` | Frozen snapshot on proceed | B02b | B15 |
| Review | `review_item` | Flags, missing values, assumptions, recalculation marks | B02b | B13a (B14: missing and assumption kinds) |
| Review | `correction` | RFP-only corrections and clarifications | B02b | B13b |
| Rules | `rule_type` | Rule types per stage | B02b | B16 |
| Rules | `rule` | A taught rule; points at its live version | B02b | B16 |
| Rules | `rule_version` | Append-only rule versions | B02b | B16 |
| Rules | `rule_conflict` | A clash, decided only in Admin | B02b | B16 |
| Rules | `rule_event` | Rule history log | B02b | B16 |
| Rules | `rule_read` | What the chat read before drafting a rule | B02b | B17b |
| Chat | `chat_thread` | One per RFP plus one general thread per user | B02b | B17a |
| Chat | `chat_message` | Messages, commands, context and actions | B02b | B17a |
| Chat | `chat_read_state` | Unread counts | B02b | B17a |
| Chat | `search_chunk` | Text pieces with vector and full text (new) | B02b | B17a |
| Output | `output_template` | TG sheet, proposal and email templates | B02b | B20 (clarification email seeded in B14, the rest in B15) |
| Output | `template_version` | Template versions and placeholder check | B02b | B20 |
| Output | `email_draft` | Clarification, cover and missing-information drafts | B02b | B14 (cover: B15) |
| Output | `generated_output` | Generated files per attempt | B02b | B15 |
| Output | `output_approval` | Approval of a revision | B02b | B15 |
| Output | `proposal` | Generated proposal and its sections | B02b | B22 |
| Output | `proposal_edit` | Each Edit-with-AI change | B02b | B22 |
| Output | `export_job` | Audit-log export | B02b | B21b |
| Output | `export_job_rfp` | RFPs in an export and their label | B02b | B21b |

Procrastinate's own tables are created by its schema, applied as an Alembic migration in B06b. They are not part of the 68.

**Also built into B02a/B02b** (beyond W §19.1, found while writing the sessions):
- `job_kind` gets `recalculation`.
- `rate_table_version` published check allows `published_by` NULL when `source = 'seed'` (B04 seeds before any account exists).
- ROUNDUP checks on period and parking totals use `ceiling(round(x, 6))` (W §9).
- `alias_kind` (`wording`, `exclusion`), `land_use_alias.kind`, `rate_class_id` nullable for exclusions (B19).
- `emirate_onboarding.workbook_file_id`, `levels_file_id`, `rate_import_id` (B19).
- `rfp.status` defaults to `uploaded` (BQ1).
- `review_reason` also gets `location_exception` (W §10.1).
- `app_user` email index is partial (`status <> 'deleted'`), plus a name index for the list sort.
- New enums `document_format`, `document_read_state`, `not_read_reason`, `fact_covers`, `fact_state`, `fact_outcome`, `search_source_kind`.
- `search_chunk` has no vector index at first (exact search after the `rfp_id` filter); B17a adds HNSW if search gets slow.

**Workbooks in `document_page` (B08, 21 December 2026).** A workbook has one `document_page` row per sheet, hidden sheets included, in workbook order: `page_no` is the sheet's position from 1 and `sheet_name` its name. So "page n" of a workbook means "sheet n", and `field_value_source.document_page_id` points at the sheet row while `sheet_name` and `cell_ref` give the exact cell. A sheet that was read is `native` with `text_content` the `{address}: {value}` grid and one `table_cell` block per non-empty cell (`table_ref` the sheet, `row_ref` the row number, `col_ref` the column letter, `value_type`, `merged_from` for a copied header). A sheet not read has `not_read_reason` `hidden_sheet` or `no_table` and no text or blocks. `source_document.page_count` counts every sheet; S04's "Read: {n} sheets" counts the sheets read.

**Columns later sessions add through their own migrations** (each with its downgrade):

| Session | Adds |
|---|---|
| B06a | `source_document.replaces_document_id`; sequence `rfp_reference_seq` |
| B06b | `job_kind` + `intake` (`ADD VALUE IF NOT EXISTS`); `uq_background_job_rfp_id_active_run` |
| B07 | `source_document.rendition_file_id`; `document_page.tiles` |
| B08 | one `document_page` row per sheet: `document_page.sheet_name`, `document_page.not_read_reason` (`hidden_sheet`, `no_table`); unique `(source_document_id, sheet_name)` |
| B10a | `fact.page_type`, `prompt_version`, `prompt_rule_versions`; `document_page.page_type`; `source_document.extracted_at`, `extraction_prompt_version` |
| B10b | `fact.check_status`, `check_detail`, `block_no`; `setting_key` + `confidence_weights` |
| B11 | `land_use_line.merge_key`; `field_value_source.fact_id`; **new table `ai_answer`** (migration `b11_ai_answer`: stored model answers per RFP, also used by B12b; the 69th table, made after B02b was Done) |
| B12a | `line_exclusion_reason` + `phase_not_studied` |
| B12b | `land_use_line.alt_rate_class_id`, `special_case_key`; seed command `app.seed.dictionary` (starter `land_use_alias` rows, BQ34) |
| B13a | `review_item.source_document_id`, `effect`, `sort_key` |
| B13b | `correction.pattern_key` |
| B14 | `email_draft.built_from_sha256` |
| B16 | `rfp.rules_as_of`; `rule_version.active_from`, `active_to`, `applies_to_source_rfp`; sequence `rule_code_seq`; eight `rule_type` rows including `reading_hint` |
| B17a | `chat_message.sources`; `llm_purpose` + `embedding` |
| B17b | `chat_message.card` |
| B19 | sequences `location_exception_code_seq`, `land_use_alias_code_seq` |
| B21a | trigram indexes on `rfp.reference` and `rfp.project_name` (`pg_trgm`) |
| B22 | `proposal.base_stored_file_id`, `fee_basis_clause_inserted`, `out_of_date_reason`; `uq_proposal_rfp_id_revision_no_live` |

## 5. Open questions

IDs:
- **W1–W14** are TG_WORKFLOW §20.
- **FQn** are frontend README §4 items that touch the backend.
- **BQn** are new.

Every question has a default that the backend builds behind the §6 API, so a later answer changes a service, not the contract. A session is **Blocked** only where no safe default exists.

**FRD 1.1 (15 December 2026)** answered or confirmed these: FQ8, FQ9, FQ10, FQ11, FQ14, W5, W12 (partly), W13, BQ1, BQ2, BQ6, BQ22, BQ23, BQ27, BQ28. Four answers changed the earlier default:
- FQ9: missing information no longer stops the run; the line is left out and the result is provisional.
- BQ2: a document added after a calculation re-runs it automatically.
- BQ6: no reminder; `remind_on` is dropped.
- BQ23: a professional figure gets no fee clause; only a kept assumption does.

It also made skipped and corrupted documents blocking flags (resolved by a readable copy or Keep), and removed the S07 screen and the `generation_failed` status. Its "Open question / trade-off" notes were deleted, not answered, so the other questions below stay open.

**Answers of 16 December 2026:**
- Confirmed as built: BQ4, BQ5, BQ7, BQ8, BQ10, BQ12, BQ14, BQ15, BQ17, BQ20, BQ21, BQ28, BQ30, BQ33, W6, W10, W11.
- Answered with a change: BQ3 (backend only, no screen for now), BQ9 (the data exists; real runs are allowed for now, W8), BQ16 (anything not on the CBD list is non-CBD), BQ18 (a warning limit that never stops an RFP), BQ24 (no fee field for now), BQ25 (no wording needed from TrafQuest), BQ26 (generic emails; users add proposal templates in Admin), BQ29 (hosting later, by hand), BQ31 (no outside monitoring tool), BQ32 (the rule book areas are the CBD list), W1, W2, W4 (restaurants follow the TG sheet descriptions), W9, W14 (parking is printed on the TG sheet).
- **These differ from FRD 1.1 and need TrafQuest's agreement:** BQ24 (FR-OP-10 has the engineer enter the fee on the platform), the Yas part of BQ32 (AC-JD-03), and W4 (FR-CM-02 and AC-CM-02 put every Abu Dhabi restaurant except fine dining in 122, with no flag).
- Settled from the FRD or by us: W3, BQ11, BQ13, BQ19.
- Accepted for now, written confirmation from TrafQuest still needed: W8.
- Still open, default kept: W7, W12.

| ID | Question | Build this until answered | Sessions |
|---|---|---|---|
| W1 | Which areas of Al Ain are CBD? | **Answered (16 December 2026):** no document lists the CBD areas of Al Ain (the rule book names CBD areas for Abu Dhabi City only), so Al Ain is non-CBD, the same rule as BQ16. Keep the `zone_unclear` flag only for classes 114, 115, 123, 235, 311, 312, 313, 321, 322, the ones whose rate differs, with trips shown with both rates | B04, B12a, B13a |
| W2 | Is "Others" in the AD TG sheet the Al Dhafra rate set? | **Answered (16 December 2026):** yes. Al Dhafra is the western region of the Abu Dhabi emirate, outside Abu Dhabi City and Al Ain, and FRD 1.1 FR-JD-02 names it as the fifth variant. A plot there uses the row named "Others" when the class has one. A class with a single row for all areas uses that row. Towns of the region can be added on S12 | B04, B12a |
| W3 | Podium retail: rule book 116/115, FRD 112 | **Settled from the sources:** 112, flagged, with trips both ways. The earlier FRD (`TrafQuest Trip-Gen FRD.docx`, E8, now removed; see git history) records "Confirmed with TrafQuest: podium retail defaults to 112 and is flagged"; FRD 1.1 keeps the flag. Shops with their own street access stay 116 (Dubai) or 115 (Abu Dhabi) | B12b, B13a |
| W4 | Fast food and cafés in Abu Dhabi: 123 or 122 | **Answered (16 December 2026):** follow the class descriptions in the AD TG sheet (Details tab). Fine dining is 121, a family or casual sit-down restaurant is 122, clear fast food (quick service, chain, large take-away trade) is 123. Anything unclear or in conflict is flagged with both classes: a café or juice bar (rule book 123, FRD 122), and a drive-through (the sheet describes 123 as "without driveway") | B12b |
| W5 | PNG and JPG uploads? | **Answered (FRD 1.1 FR-WS-02):** no. Any type other than PDF, scanned PDF, DOCX, XLSX and ZIP is refused. Images inside accepted files are read | B06a |
| W6 | Local (offline) mode? | **Confirmed 16 December 2026:** cloud only, no offline version. Keep the `InferenceClient` and `Storage` interfaces. `local_fs` storage exists for development | B06a, B09, B20 |
| W7 | Merge and split line actions have no screen | Build the API (B13b); no screen for now, frontend gap in §6. Merge joins two lines that are the same use; split divides one line into several uses | B13b |
| W8 | Do TrafQuest's Google Cloud terms meet NFR-05? | **Accepted for now (16 December 2026):** we go ahead as if the terms are fine, so real RFPs may be sent to Gemini under the §3 data residency rules. TrafQuest has not confirmed the terms in writing yet; get that before go-live. If the answer is no, real runs stop | B09, B23 |
| W9 | Fine-tuning left out in writing? | **Answered (16 December 2026):** not needed for now. Do not build it | none |
| W10 | Must a user change a password a colleague set? | **Confirmed 16 December 2026:** no. `must_change_password` exists if the answer becomes yes | B03 |
| W11 | Sign-in limits | **Confirmed 16 December 2026:** 60 minutes idle; "Keep me signed in" 14 days; 5 failed tries in 15 minutes, then wait. All are settings | B03, B20 |
| W12 | Revised client pack: same RFP or new? | **Partly answered (FRD 1.1 E2):** a development holds several RFPs over time, so a resubmission is a new RFP under the same development, opened as a revision that carries the prior TIS forward and is marked against the original. A document added on the development page stays in the same RFP | B21a |
| W13 | Where is the CBD list edited? | **Answered (FRD 1.1 A1):** in Admin beside the location exceptions, with a plot-number test that shows the sector read and the CBD result. API `GET`/`PUT /cbd-sectors` and `POST /cbd-sectors/test` (B19); the S12 editor is required | B04, B19 |
| W14 | Parking on the TG sheet? | **Answered (16 December 2026):** show it. Parking is calculated, so the TG sheet prints it in the parking columns the workbooks already have. Review this against the 50 past RFPs and their final TG sheets, then keep or remove it | B05, B15 |
| FQ4 | Rate edits while an RFP is processing | **Decided (FRD FR-AD-09):** edit, import and publish return 423 `RATES_LOCKED` "Rate change is blocked till the current process is completed". "Processing" means a queued or running extraction, recalculation or output job (W §16.1) | B06b, B18 |
| FQ8 | Status names: design labels vs FRD enum | **Resolved (FRD 1.1 E2, data model):** the FRD statuses are now the eight design labels. `rfp.status` holds `uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed`. The API returns `status` only (no `stage` field, no mapping function), and `GET /rfps` filters with `?status=`. A failed generation is not a status (FQ11) | B02a, B06b, B15, B21a, B22 |
| FQ9 | Missing information: FRD early stops and Needs input, or design flags with a provisional result? | **Resolved (FRD 1.1 E9, FR-QR-03, NFR):** the design's way. The run never stops and there is no Needs input status. Each gap is a blocking `review_item` of kind `missing_input` (`kind: 'missing'`); the affected line is left out of the totals, and the totals and level are marked provisional (`result.provisional`, `result.leftOut[]`) until the engineer gives the value with Fix. Keep is not offered on a missing value. Exception: `no_default_manual` (and no emirate found, BQ16) gives no trips or level for that development until resolved. Skipped and corrupted files are blocking flags (`skipped_document`, `corrupted_document`) resolved by adding a readable copy or Keep | B12a, B12b, B13a, B14 |
| FQ10 | Accepted upload types | **Resolved (FRD 1.1 FR-WS-02, CR-01):** PDF, scanned PDF, DOCX, XLSX, ZIP (100 MB). Any other type on its own gets 415 "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files." There is no DWG-specific message. Inside a ZIP it is `skipped` (`unsupported_type`); password-protected files are `skipped` (`password_protected`) | B06a, B07, B08 |
| FQ11 | S07 Generating: a screen or not? | **Resolved (FRD 1.1 E14):** no S07. Proceed returns 202 and the engineer lands on Output (S08). Progress, Cancel and failure with Retry are on the Output screen (S08.7), in `GET /rfps/{id}/output` (`generation: { status, steps, attempt, maxAttempts, error }`). The RFP stays `generate_proposal` after a failure. The `/generation` aliases are dropped | B15, B22 |
| FQ12 | Overrides outside flags (emirate, manual, rate variant, class, grouping) | Build them in the one corrections service (FR-CL-04): jurisdiction fields through `POST /corrections` with a reason; grouping through `PUT /rfps/{id}/grouping` (FR-MD-06, FR-AC-05); include/exclude, merge and split through the line endpoints (W7); the level through `PUT /rfps/{id}/level` (FR-LV-03). These endpoints have no screen yet (§6 gaps) | B13b |
| FQ13 | Admin details the design draws differently | Build the FRD:<br>- S10b diff lists affected RFPs with a count (FR-AD-03)<br>- publish is blocked on empty rates **or** an In share outside 0–1<br>- S12 and S13 saves are blocked on a taught-rule conflict (FR-AD-06)<br>- rule applications are returned as RFP links (AC-RU-05)<br>- the page confidence threshold is a setting (E3)<br>- dictionary entries can be edited and retired (`PATCH /dictionary/{id}`)<br><br>Extra fields are optional in responses, so the current screens still work | B18, B19, B20, B16 |
| FQ14 | FRD text that assumes Review sections (chat header "section", low count per section, teach from the change dialog, "confirmations reset") | **Resolved (FRD 1.1 E4, E13):** no sections. "Confirmations reset" is now "the affected flags reopen and the RFP recalculates from the owning step". Fix opens the chat with the flag context and `/correct` prefilled; confirming closes the flag as Fixed. The chat context is `{ rfpId, screen, flagId? }`. `review_item.section_no` is kept for the audit export only | B13a, B13b, B17a, B17b |
| FQ15 | Keep me signed in | Supported: `POST /auth/login` accepts `keepSignedIn` (default `false`) | B03 |
| BQ1 | Upload, then "Calculate trips" (design S03), or start reading at once? | **Answered (FRD 1.1 FR-WS-04):** processing starts only on Calculate trips. `POST /rfps` stores the files with status `uploaded`; `POST /rfps/{id}/processing` starts the pipeline | B02a, B06a, B06b |
| BQ2 | Late document: read at once or "when you calculate trips"? | **Answered (FRD 1.1 FR-WS-05, AC-WS-05):** a document added before any calculation waits as `uploaded` for Calculate trips. A document added after a calculation is read and the calculation re-runs automatically (the add request enqueues the run), re-flagging only the affected fields. Corrections are never overwritten (W §7.7) | B06a, B06b, B11 |
| BQ3 | Remove a document, edit RFP details (S03): not in the FRD | **Answered (16 December 2026):** backend only for now. Build the endpoints below; the frontend shows no Remove or Edit details button until a later scope. Remove only while the document is `uploaded` (never processed), audited. Edit reference, client and development name while the status is before `approved`, audited, with `baseVersion` | B06a, B21a |
| BQ4 | ZIP upload by signed URL (W §4 step 2) or multipart through the API (frontend S02b)? | **Confirmed 16 December 2026.** Multipart streamed to `Storage` with a 100 MB limit, checked while streaming. It works the same in cloud and local mode, and S02b gets upload progress. Signed URLs are a later optimisation | B06a |
| BQ5 | Audit export: direct download (frontend) or job (W "long work is a job")? | **Confirmed 16 December 2026.** Job: `POST` returns 202 `{ exportId }`; `GET /exports/{exportId}` shows status, and `GET /exports/{exportId}/file` downloads. S02a and S08a show a short "Preparing…" state, then download | B21b |
| BQ6 | Who may set a reminder date ("remind me on")? | **Answered (FRD 1.1 E12):** nobody. "Keep waiting" and the in-app reminder are removed; `rfp.remind_on` is dropped | none |
| BQ7 | One `baseVersion` per RFP or per value? | **Confirmed 16 December 2026.** One per RFP (`rfp.lock_version`), as every frontend write sends one `baseVersion` | B13a, B13b |
| BQ8 | Data kept how long? (sessions, sign-in attempts 90 days, health checks 30 days, page images, job rows) | **Confirmed 16 December 2026.** DB design v2 periods. A daily cleanup job in B06b. RFP data is never purged automatically | B03, B06b, B20 |
| BQ9 | Test set: TrafQuest must provide the 50 past RFPs and their verified trip numbers, and W8 must allow sending them to Gemini | **Answered (16 December 2026):** we already have the 50 past RFPs, each with its final TG sheet as the reference answer. Real runs are allowed for now (W8). Build the harness, metrics and report on invented RFPs first. The real data stays outside the repo | B23 |
| BQ10 | The TG tab of both rate workbooks holds a real past study (analyst, client, project, plot). How do the seed and the TG sheet templates use them? | **Confirmed 16 December 2026:** the backend repo gets a sanitised copy only. The rates, classes and formulas stay exactly as they are: a script blanks the identity cells, and a test checks they are blank. The seed, the golden calculation tests and the B15 templates use that copy. The originals never go into the backend repo | B04, B05, B15 |
| BQ11 | Rows where the workbook's Out ≠ 1 − In: Dubai weekday 141 PHG, AD weekend 333 PM and PHG | **Decided (FRD 1.1 FR-AD-01):** store Out = 1 − In. The reader logs a warning per row | B04, B05, B18 |
| BQ12 | First value of the OCR page threshold | **Confirmed 16 December 2026:** 60 (the Low band edge, W §6.5). It stays a setting | B04, B07, B20 |
| BQ13 | Format of the onboarding "study levels" file (S11) | **Decided, ours:** first sheet with columns `Level`, `From`, `To`; From included, To excluded. Easy to change if TrafQuest has its own file | B19 |
| BQ14 | RAK band edges: Rule Book "≤150 / 151–500" vs W §9 and FR-LV-01 (lower included) | **Confirmed 16 December 2026:** W §9 and FR-LV-01. A figure exactly on a threshold goes to the upper band: 150 trips is ACS 2, not ACS 1 | B04, B05 |
| BQ15 | The model part of the confidence score: the fact schema has no model certainty | **Confirmed 16 December 2026:** 70 on the first valid answer, 50 after the JSON retry (config) | B10b, B23 |
| BQ16 | No emirate found at all, or an Abu Dhabi place the zone resolver cannot place (AC-JD-03: never guess a zone) | No emirate: a blocking flag "Emirate of the plot not found" and no trips for that development, as for `no_default_manual` (FRD 1.1). **Answered (16 December 2026):** anything not on the CBD list counts as non-CBD. A readable sector that is not on the list is non-CBD with no flag (FR-JD-03). When no sector can be read and no listed area is named, non-CBD is also used, but flagged `zone_unclear` with trips shown both ways (AC-JD-03) | B12a, B04 |
| BQ17 | When are ZIPs opened? S03 lists a ZIP's files before "Calculate trips" | **Confirmed 16 December 2026:** a small `intake` job runs stage A right after upload. Upload refuses a corrupt, password-protected or too-large ZIP before anything is created (AC-ZP-05). Limits in config: 500 files, 1 GiB unpacked, compression ratio 100, 20 files per upload, 300 pages per PDF, 20,000 cells per sheet | B06a, B06b, B07, B08 |
| BQ18 | Per-RFP AI cost cap | **Answered (16 December 2026):** a limit, not a stop. When an RFP passes it, work goes on and a warning is logged. The limit is $2.00 or $0.06 per page read, whichever is higher, up to $10.00, all in config. These are starting values: review the RFPs that passed the limit during development and set it again from the real cost in `llm_call` | B09, B06b |
| BQ19 | Narrowing a rule in a conflict: C05 sends only `{ action }` | **Decided (FRD 1.1 FR-RU-02 requires "Narrow new rule"):** the conflict carries `narrowOptions`, the places where the new rule can apply without clashing; Narrow sends the chosen `scope`. Narrow is hidden when there is none | B16 (S16, C05) |
| BQ20 | What counts as a rule clash, and when a new rule starts to apply | **Confirmed 16 December 2026:** a taught rule applies to new RFPs only. An RFP already in progress is locked to the rules it started with. The engineer can correct only this RFP (`/correct`), teach a rule for later RFPs (`/teach`), or do both with "Also correct this RFP now". Clash: same stage, overlapping scope and When, different Then; reading hints never clash. Each RFP pins `rules_as_of` on its first rules read. A later rule never changes it, except the RFP it was taught from, through "Also correct this RFP now" | B16, B10a, B12a, B12b, B13b, B19 |
| BQ21 | Several developments in one RFP on S06 and S08 | **Confirmed 16 December 2026:** `result` shows the development with the highest governing figure, and `result.developments[]` lists all. S08 gets `tgSheet.sheets[]`, one per development. All revisions of a development stay listed, newest first (`GET /studies`) | B13a, B15 (S06a, S08a) |
| BQ22 | Several assumptions | **Confirmed (FRD 1.1 FR-AM-01):** one clarification email per revision names every missing value and assumption. The `assumption` block adds `items[]`. There is no separate needs-input email | B14 (S06c) |
| BQ23 | Is Fix on a missing value an engineer entry or a professional figure? | **Answered (FRD 1.1 FR-AM-06/07):** no-reply choices are Keep the assumption (reason required; the fee-basis clause goes into the proposal), Fix with a professional figure and a reason (no clause), or Close as not quotable. Fix sends `basis: "engineer_entry"` or `"professional_figure"` | B13b, B14 (S06b, C03b) |
| BQ24 | `output_approval.fee_amount` is required, but S08a has no fee field | **Answered (16 December 2026):** no fee field for now. The output has no `feeAmount`, approval does not ask for a fee, and `output_approval.fee_amount` is nullable and stays empty. A `fee` placeholder in a proposal template is left blank, and the engineer writes the fee in the downloaded Word file. The platform never calculates a fee. This differs from FRD 1.1 FR-OP-10 | B15 (S08a) |
| BQ25 | Wording of the fee-basis clause | **Answered (16 December 2026):** TrafQuest supplies no wording; the engineer decides the fee outside the platform. The clause itself stays, because FRD 1.1 FR-OP-06 requires it when an assumption is kept. It uses our standard text, which the engineer can edit in the proposal | B22, B15 |
| BQ26 | TrafQuest's email and proposal templates are not in the sources | **Answered (16 December 2026):** generic professional email texts are seeded (B14, B15) until TrafQuest shares its own, which are then uploaded as a new version. No proposal template is seeded: any user adds one in Admin (`POST /templates`, a Word file with placeholders) and picks it when generating the proposal | B14, B15, B20, B22 |
| BQ27 | Closing an RFP at `uploaded` (S03) | **Confirmed (FRD 1.1 FR-WS-04):** Close as not quotable is on the development page, so `uploaded → closed` is allowed, with a reason | B06b, B21a |
| BQ28 | A closed RFP that was never approved has no snapshot | **Confirmed (FRD 1.1 FR-WS-06, and 16 December 2026):** each file is labelled frozen snapshot after approval and working copy before it; S02a follows the row's `exportLabel`. Export is unavailable while `processing` or `processing_failed` | B21b (S02a) |
| BQ29 | No session owns the container images (API, worker with LibreOffice) or the deploy pipeline | **Answered (16 December 2026):** hosting is set up later, by hand, on Google Cloud. Session B24 "Deployment" is written then (W §18.5). Until then each PR runs locally and in CI only | new B24 |
| BQ30 | Backup retention (W §18.5 gives none) | **Confirmed 16 December 2026:** 30 days of daily backups (database and uploaded files) and 7 days of point-in-time recovery. Server logs are also kept 30 days | B01 |
| BQ31 | Metrics exporter needs `opentelemetry-sdk` and an exporter | **Answered (16 December 2026):** no outside monitoring tool. Our own Admin screen shows whether the database, storage and AI are working (B20, S15a). B01 creates the instruments without an exporter, so a tool can be added later without changing the sessions | B01, B06b, B09 |
| BQ32 | The CBD sector list. FRD 1.1 (FR-JD-03) says it is the rule book Step 1 table (ITC Circular 2024-TIS-0078), read by plot-number sector. Our rule book copy names areas instead (Abu Dhabi Island, Al Reem, Al Maryah, Saadiyat, Yas), and AC-JD-03 makes Yas YS1-C3d non-CBD | **Answered (16 December 2026):** the rule book is all we have, so its areas are the CBD list: Abu Dhabi Island, Al Reem, Al Maryah, Saadiyat and Yas. The three sectors FRD 1.1 confirms (RT6, SE45_04, MZ46) are seeded too. Everything else is non-CBD (BQ16). Yas stays CBD as in the rule book, although AC-JD-03 says Yas YS1-C3d is non-CBD. A plot given only by its number, with no area name, can be read as non-CBD when it is really CBD; more sectors can be added on S12 | B04, B12a, B19 |
| BQ33 | Can an approved RFP be closed? | **Confirmed 16 December 2026:** yes, with a reason. It keeps its snapshot, approval and files, its downloads still work, its export stays a frozen snapshot, and it can still be the prior TIS of a revision | B06b, B15, B21a, B21b |
| BQ34 | No session seeded the land-use dictionary: B12b expected a seed from B04, but B04 (Done) seeds none and B19 said "Seed: none (B04)". So every wording went to the special cases or to Gemini | **Decided 18 December 2026:** B12b seeds a starter dictionary per manual from `seed/dictionary/land_use_aliases.csv`, using class codes checked against both TG workbooks. Wordings decided by a rule-book special case (retail, mall, hotel, villa, office, industry and so on) are refused by the seed, so they still go through the rule book. **Open:** TrafQuest to review the starter list, especially warehouse (Dubai 613, Abu Dhabi 713: is it outside the industry GFA bands?) and nursery (Dubai 301, Abu Dhabi 511). Until then the list ships as written and can be edited on the dictionary screen | B12b, B19 |
| BQ35 | No session wrote `rfp.rate_table_version_id` or `rfp.dictionary_as_of`, which B05, B12b, B12a and B15 read | **Decided 18 December 2026:** B12a pins both in step 1 (rule 15a), and B06b's runner calls the same pin before stages E to G when a run starts later. An RFP keeps its rate version until a `rate_publish` recalculation moves it, and its dictionary date until a dictionary or location recalculation. Stage F refuses a draft, discarded or other-manual version. Calculation and the TG sheet need only B04's seed, not G9 | B06b, B12a, B13b |

## 6. API contract index

All paths are under `/api/v1`. "Frontend" lists the frontend sessions that call the endpoint. Gaps are marked **gap** and listed at the end.

| Method | Path | Owner | Frontend |
|---|---|---|---|
| GET | `/health` | B01 | none |
| GET | `/health/ready` (database and storage reachable) | B01 | none |
| POST | `/auth/login` | B03 | F05, S01 |
| POST | `/auth/logout` | B03 | F05 |
| GET | `/auth/me` | B03 | F05 |
| GET | `/users` | B03 | S15b |
| POST | `/users` | B03 | S15b |
| PATCH | `/users/{id}` | B03 | S15b |
| DELETE | `/users/{id}` | B03 | S15b |
| GET | `/uploads/accepted-types` | B06a | S02b |
| POST | `/rfps` (multipart: files, `developmentId`; revision fields) | B06a (new), B21a (revision) | S02b |
| GET | `/rfps?status=&q=&page=&pageSize=` (`status` takes a comma-separated list) | B21a | S02a |
| GET | `/rfps/{id}` | B21a | S03, S05 |
| PATCH | `/rfps/{id}` | B21a | none for now (BQ3) |
| POST | `/rfps/{id}/close` | B21a | S03 |
| GET | `/developments?q=` | B21a | S02b |
| POST | `/developments` | B21a | S02b |
| GET | `/studies?developmentId=` | B21a | S02b, S08a |
| GET | `/rfps/{id}/documents` | B06a | S03 |
| POST | `/rfps/{id}/documents` | B06a | S03 |
| DELETE | `/rfps/{id}/documents/{documentId}` | B06a | none for now (BQ3) |
| GET | `/rfps/{id}/documents/{documentId}/file` | B06a | S03, C01 |
| GET | `/rfps/{id}/documents/{documentId}/pages/{page}` | B07 | C01 |
| POST | `/rfps/{id}/processing` | B06b | S03 |
| GET | `/rfps/{id}/processing` | B06b | S04 |
| POST | `/rfps/{id}/processing/retry` | B06b | S02a, S04 |
| GET | `/rfps/{id}/review` | B13a | S06a, S06c, S06d |
| GET | `/rfps/{id}/values/{valueId}` | B13a | C01 |
| POST | `/rfps/{id}/flags/{flagId}/keep` | B13a | S06a, S06c |
| POST | `/rfps/{id}/flags/{flagId}/reopen` | B13a | S06a |
| POST | `/rfps/{id}/values/{valueId}/choice` | B13b | S06a |
| POST | `/rfps/{id}/corrections` | B13b | C03b, S06b |
| PUT | `/rfps/{id}/grouping` | B13b | **gap** (FQ12) |
| PATCH | `/rfps/{id}/lines/{lineId}` (include or exclude) | B13b | **gap** (FQ12, W7) |
| POST | `/rfps/{id}/lines/merge` | B13b | **gap** (W7) |
| POST | `/rfps/{id}/lines/{lineId}/split` | B13b | **gap** (W7) |
| PUT | `/rfps/{id}/level` | B13b | **gap** (FQ12) |
| PUT | `/rfps/{id}/assumptions/{assumptionId}/email` | B14 | S06c |
| POST | `/rfps/{id}/assumptions/{assumptionId}/redraft` | B14 | S06c |
| POST | `/rfps/{id}/assumptions/{assumptionId}/reply` | B14 | S06c |
| POST | `/rfps/{id}/assumptions/{assumptionId}/keep` | B14 | S06c |
| POST | `/rfps/{id}/replies` (paste a client reply against missing values) | B14 | **gap** (FQ9) |
| POST | `/rfps/{id}/review/proceed` | B15 | S06d |
| GET | `/rfps/{id}/output` | B15 | S08a |
| PATCH | `/rfps/{id}/output/fields` | B15 | S08a |
| POST | `/rfps/{id}/output/approve` | B15 | S08a |
| POST | `/rfps/{id}/output/reopen` | B15 | S08a |
| POST | `/rfps/{id}/output/retry` | B15 | S08a ("Try again" after a failed generation, FQ11) |
| GET | `/rfps/{id}/output/files/{kind}` | B15 | S08a |
| GET | `/rfps/{id}/output/email` | B15 | S08b |
| POST | `/rfps/{id}/output/proposal` | B22 | S08b |
| GET | `/rfps/{id}/output/proposal` | B22 | S08b |
| POST | `/rfps/{id}/output/proposal/cancel` | B22 | S08b |
| GET | `/rfps/{id}/output/proposal/edits` | B22 | S08c |
| POST | `/rfps/{id}/output/proposal/edits` | B22 | S08c |
| POST | `/rfps/{id}/output/proposal/edits/{editId}/undo` | B22 | S08c |
| POST | `/rfps/{id}/audit-log/export` | B21b | S02a, S08a (shape change: BQ5) |
| POST | `/rfps/audit-logs/export` | B21b | S02a (shape change: BQ5) |
| GET | `/exports/{exportId}` | B21b | S02a, S08a (new: BQ5) |
| GET | `/exports/{exportId}/file` | B21b | S02a, S08a (new: BQ5) |
| GET | `/chat/threads?rfpId=` | B17a | C03a |
| GET | `/chat/threads/{threadId}/messages` | B17a | C03a |
| POST | `/chat/threads/{threadId}/messages` (plain text, and `/help`, `/source`, `/correct`, `/teach`) | B17a (answers), B17b (commands) | C03a, C03b, C03c |
| POST | `/chat/threads/{threadId}/read` | B17a | C03a |
| GET | `/rules?status=&affects=&q=&page=` | B16 | S16, S12, S13 |
| POST | `/rules` | B16 | C03c |
| PUT | `/rules/{id}` (edit, new version) | B16 | **gap**: S16 "Change in chat" uses C03c; C03c must send `ruleId` |
| GET | `/rules/types?stage=` | B16 | C03c |
| POST | `/rules/{id}/retire` | B16 | S16 |
| POST | `/rules/{id}/restore` | B16 | S16 |
| GET | `/rules/conflicts` | B16 | S16, C05 |
| POST | `/rules/conflicts/{conflictId}/decision` | B16 | S16, C05 |
| GET | `/rules/events?ruleId=&stage=&action=&q=&page=` | B16 | S17 |
| GET | `/rules/{id}/versions` | B16 | S17 |
| POST | `/rules/{id}/versions/{v}/restore` | B16 | S17 |
| GET | `/rules/{id}/versions/{v}/applications` | B16 | S17 |
| GET | `/manuals` | B18 | S10a, C03c |
| GET | `/manuals/{id}/classes?version=` | B18 | S10a |
| GET | `/manuals/{id}/classes/{code}?version=` | B18 | S10a |
| GET | `/manuals/{id}/variables` | B18 | S10a |
| GET | `/manuals/{id}/groups` | B18 | S10b |
| PUT | `/manuals/{id}/draft/classes/{code}` | B18 | S10a |
| POST | `/manuals/{id}/draft/classes` | B18 | S10b |
| DELETE | `/manuals/{id}/draft` | B18 | S10a |
| GET | `/manuals/{id}/draft/diff` | B18 | S10b |
| POST | `/manuals/{id}/draft/publish` | B18 | S10b |
| POST | `/manuals/{id}/draft/import` | B18 | S10b |
| GET | `/manuals/{id}/draft/import/{importId}` (import job status and differences) | B18 | S10b (new) |
| POST | `/manuals/{id}/draft/import/{importId}` | B18 | S10b |
| GET | `/manuals/onboarding/emirates` | B19 | S11 |
| POST | `/manuals/onboarding` | B19 | S11 |
| GET | `/manuals/onboarding/{id}` (state and check result) | B19 | S11 (new) |
| POST | `/manuals/onboarding/{id}/files` | B19 | S11 |
| POST | `/manuals/onboarding/{id}/check` | B19 | S11 |
| POST | `/manuals/onboarding/{id}/go-live` | B19 | S11 |
| GET | `/location-exceptions` | B19 | S12 |
| POST | `/location-exceptions` | B19 | S12 |
| PATCH | `/location-exceptions/{id}` | B19 | S12 |
| POST | `/location-exceptions/test` | B19 | S12 |
| GET | `/cbd-sectors` | B19 | S12 |
| PUT | `/cbd-sectors` | B19 | S12 (editor required, W13) |
| POST | `/cbd-sectors/test` | B19 | S12 (plot-number test, W13) |
| GET | `/dictionary` | B19 | S13 |
| POST | `/dictionary` | B19 | S13 |
| PATCH | `/dictionary/{id}` (edit or retire) | B19 | **gap** (FQ13) |
| GET | `/templates?kind=&status=` | B20 | S14, S08b |
| POST | `/templates` (add a template) | B20 | S14 "Add proposal template" (BQ26) |
| POST | `/templates/{id}/versions` | B20 | S14 |
| GET | `/templates/{id}/versions/{v}/file` | B20 | S14 |
| GET | `/templates/{id}/versions/{v}/placeholders` | B20 | S14 |
| PUT | `/templates/{id}/versions/{v}/placeholders/{name}` | B20 | S14 |
| GET | `/templates/fields` | B20 | S14 |
| GET | `/settings/calculation` | B20 | S15a |
| PUT | `/settings/calculation` | B20 | S15a |
| GET | `/settings/confidence-bands` | B20 | S15a, C06 |
| PUT | `/settings/confidence-bands` | B20 | S15a |
| GET | `/settings/limits` (OCR page threshold, session and sign-in limits) | B20 | **gap** (FQ13, W11) |
| PUT | `/settings/limits` | B20 | **gap** (FQ13, W11) |
| GET | `/settings/deployment` | B20 | F05, S15a |
| POST | `/settings/deployment/health-checks` | B20 | S15a |
| GET | `/admin/summary` | B20 | S09 |

Path order: `/manuals/onboarding/...` is mounted before `/manuals/{id}`, and `{id}` is typed as a UUID.

**Gaps**
- Every endpoint the frontend sessions propose maps to a backend session above.
- **Backend endpoints with no screen yet:**
  - grouping, lines (include/exclude, merge, split) and level (FQ12, W7)
  - pasting a client reply against missing values (FQ9)
  - dictionary edit and retire (FQ13)
  - limit settings (FQ13, W11)
  - rule edit through `PUT /rules/{id}`
- **Shape changes the frontend must take** (each is also written in that frontend session's API section):
  - Audit export becomes a job (BQ5: S02a, S08a).
  - `GET /rfps` filters by `status` (the eight FRD 1.1 values, comma-separated for more than one: the S02 "Processing" pill sends `processing,processing_failed`); `counts` follow `q` but not `status`; rows carry `status`, `development { id, name }`, `emirate`, `revision`, `exportLabel` (FQ8, BQ28: S02a).
  - `POST /rfps` returns 201 `{ id, reference, status }`; revision fields `revisionOf`, `priorStudyId`, file `priorTis` (S02b).
  - `GET /rfps/{id}/documents` returns the paged envelope with `format`, `readState`, `notReadReason`, `canRemove`; `POST /processing` 409 `PIPELINE_RUNNING` carries `jobId` (S03).
  - The S04 payload adds `jobId`, `documents[].id` and marks each document `accepted`, `skipped` or `corrupted`; `error` is `{ code, message }` (S04).
  - The page image call returns `{ imageUrl, boxes }` with boxes as page fractions and takes `valueId` (C01). C02 values add optional `stated.folderPath`, `sheetName`, `cellRef`, `confidence.band`, `changedBy` (C01, C02).
  - `GET /rfps/{id}/review`: flags carry `number`, `kind`, `reason`, `blocking`, `effect`, `fixField`; `result.provisional` and `result.leftOut[]` when a value is missing, and `result.totals`/`governing` are null only for a `no_default_manual` development; adds `outOfDate`, `developments[]` (FQ9, BQ21: S06a, S06c).
  - Change endpoints (corrections, choice, keep, reopen, grouping, lines, level, replies) return `{ review, nextFlagId }` plus `recalculatedFromStep` and `jobId` (200, or 202 while recalculating) (S06a, S06b, C03b).
  - Proceed returns `{ next, jobId, snapshotId }`; `GATE_FAILED` details `{ reason, blockers }` (S06d).
  - Output: `tgSheet.sheets[]`, no fee field (BQ24), PATCH returns `version` (BQ21: S08a).
  - Proposal: POST returns 202 `{ jobId, proposalId }`; task states lowercase; edits send `proposal.lockVersion` as `baseVersion` (S08b, S08c).
  - Users list is paged with `lockVersion`; create needs `passwordConfirm`; edit and delete send `baseVersion`; user shape uses `fullName` (S15b, F05).
  - Rules: restore sends `baseVersion`; Narrow sends `scope` (BQ19); the C03c teach save sends `whenParams`, `thenParams`, `chatMessageId`, and uses `PUT /rules/{id}` for an existing rule (S16, S17, C05, C03c).
  - Rates: import is a job polled with the new GET; the diff adds `blockReasons` and `affectedRfps`; the Abu Dhabi variant is `appliesToZones` (S10a, S10b).
  - Onboarding check is a job polled with `GET /manuals/onboarding/{id}` (S11). Location exceptions are areas with a zone and the CBD list holds plot-number sectors (W13, BQ32); `overlaps` is a list; the plot-number test is `POST /cbd-sectors/test` → `{ sector, isCbd, readable }` (S12). The dictionary needs `manualId`; the taught-rule filter is `affects=wording_to_class` (S13).
## 7. Standard done checklist (applies to every session)

- [ ] Branch cut from `develop` with the name in §2; PR into `develop` with the PR template filled in
- [ ] New dependencies approved before they were added; pinned in `requirements*.txt`; `pip-audit` clean
- [ ] Migration reviewed by hand, with a working downgrade (`alembic downgrade -1` tested); every new list filter has an index
- [ ] Every endpoint in the session matches §6 (or §6 and the frontend session were updated in this PR)
- [ ] `AppError` subclasses with user-facing messages; no internals in any response
- [ ] Every write records the user from the session and writes `audit_entry`
- [ ] Jobs are idempotent, retry from the failed stage, and report progress in `background_job`
- [ ] No secrets, RFP text, passwords or tokens in code, logs, fixtures or commit messages; fixtures invented
- [ ] Unit, integration and acceptance tests (AC IDs) pass; `ruff check`, `ruff format --check`, `pytest` pass; CI green
- [ ] New settings in `app/core/config.py` **and** `.env.example`
- [ ] Status in §2 set to Done; any change to the plan written back into the session file and this README
