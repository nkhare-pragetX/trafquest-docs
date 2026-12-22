# B06b Job queue, processing pipeline, progress

**Branch:** `feature/be-b06b-jobs-pipeline` · **Depends on:** B06a · **Status:** see [README](README.md) §2

## Goal
Run long work in a worker on a PostgreSQL queue (Procrastinate), with `background_job` as the progress record. Build the stage runner (A to G) that every later stage plugs into, with checkpoints, retry from the failed stage, one active run per RFP and late-document runs. Own the RFP status machine (the eight FRD 1.1 statuses), the rates-lock query and the S04 progress API.

## FRD IDs and workflow sections
- FR-WS-03 (processing begins; started by "Calculate trips", BQ1), FR-WS-04 (a document added after a calculation re-runs it, FRD 1.1), FR-WS-06 (the engineer chooses which RFP to open and process), FR-AD-09 (rate lock query only), NFR-01, NFR-02, NFR-06.
- FRD 1.1 FR-IN-05, AC-IN-05 (processing screen with overall progress and each document marked accepted, skipped or corrupted; the flags page opens when processing ends); FRD 1.1 AC-IN-07 (the counts add up to the number of documents).
- FRD 1.1 E2, E3 and data model: the eight statuses `uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed`.
- W §4 steps 5–6, §14.1, §16.1 (lock), §18.1. README §5: FQ4, FQ8, FQ9, BQ1, BQ2, BQ8, BQ27.

## Depends on
| Session | Uses |
|---|---|
| B02a | `background_job` (with `request_id`, `stage_checkpoint`), `rfp` (with `processing_run_no`), `source_document`, `audit_entry`, `auth_session`, `sign_in_attempt`, `health_check_result` |
| B03 | Session dependency, `audit.record(...)` |
| B06a | `run_intake` (stage A), `Storage.iter_keys` and `delete` (cleanup), `source_document.read_state` |
| Later | B07/B08 register stage B, B10a stage C, B11 stage D, B12a/B12b stage E, B05 stage F, B13a stage G; B15/B22 use the queue for outputs; B18 calls the rates-lock query |

New dependency (approval first): `procrastinate` (psycopg 3 connector).

## Inputs and outputs
- **In:** `POST /processing`, `POST /processing/retry`, `schedule_intake(rfp_id)` and the late-document `start_processing(..., late=True)` from B06a, `pipeline.start_recalculation(rfp_id, from_step, reason)` from B13b, B18 and B19.
- **Out:** `background_job` rows; Procrastinate jobs; RFP status changes with audit rows; the S04 payload.
- **Service functions:** `schedule_intake`, `start_processing(session, rfp, *, user_id, late=False)`, `retry_processing`, `cancel_run`, `pipeline.start_recalculation(rfp_id, from_step, reason)`, `set_status(session, rfp, to, *, user_id, reason)`, `rates_locked(session)` and `RATES_LOCK_KEY`, `register_stage(stage)`, `enqueue(kind, rfp_id, key, payload)` (for B15, B18, B21b, B22).

## Rules

**Queue and worker (W §3.3, README §3)**
1. Procrastinate on the same PostgreSQL database. Queues: `pipeline` (intake, extraction, recalculation), `output` (generation, proposal), `default` (imports, exports, health checks, cleanup).
2. Every job except cleanup has a `background_job` row. The Procrastinate task gets only `background_job_id`. Procrastinate's `lock = "rfp:{rfp_id}"` makes jobs of one RFP run one after another.
3. The worker logs the `request_id` stored on the job row, so a run can be traced to the click that started it.

**Stage runner (W §1.2, §18.1)**
4. Stages, in order, with their `current_step` key and weight in `percent`:

| Stage | `current_step` | Scope | Weight | Owner |
|---|---|---|---|---|
| A unpack and type check | `intake` | run documents | 5 | B06a |
| B read | `read` | per document | 35 | B07, B08 |
| C extract | `extract` | per document | 40 | B10a, B10b |
| D merge | `merge` | whole RFP | 5 | B11 |
| E rule book | `rule_book` | whole RFP | 5 | B12a, B12b |
| F calculate | `calculate` | whole RFP | 5 | B05 |
| G flags | `flags` | whole RFP | 5 | B13a |

5. `register_stage(Stage)` in `app/pipeline/registry.py`. A stage has `key`, `per_document`, and `run(ctx, document_id | None)`. A stage not yet registered is skipped with a log line, so the pipeline works before later sessions land.
6. Per-document stages run in a thread pool of `PIPELINE_DOC_CONCURRENCY` (4) documents (NFR-01, NFR-02). A document that raises after its own retries gets `status = failed`, `read_state = not_read`, `not_read_reason = corrupt`. It is shown as `corrupted` (there is no separate failed mark on the processing screen) and raises a blocking `corrupted_document` flag in stage G (B13a, FRD 1.1). The others go on (W §18.1 "one bad file does not stop the others").
7. A stage writes its rows in one transaction, or replaces its earlier rows for the same run, before the checkpoint is saved (README §3).
8. Checkpoint, in `background_job.stage_checkpoint`: `{ runNo, startStage, documentIds, stages: { intake: { state, at }, read: { state, docs: { <id>: done | failed } }, … } }`. `state` is `pending`, `running`, `done` or `failed`.
9. Retry starts at the first stage that is not `done`, and inside a per-document stage only at documents not `done` (W §18.1).
10. The runner checks `cancel_requested_at` between documents and between stages.

10a. **Reference versions before E, F and G.** When a run reaches its first of stages E, F or G, the runner first calls `pin_reference_versions(session, rfp)` (B12a rule 15a). This covers a recalculation that starts at `step_2` or later, `calculation` or `flags`, where B12a's step 1 does not run. Stage F then checks, in its own transaction, that `rfp.rate_table_version_id` is set, belongs to `rfp.manual_id`, and has status `published` or `superseded` (a pinned older version stays valid until a `rate_publish` recalculation moves it). Otherwise the development calculates nothing and gets B12a's blocking `no_default_manual` flag, and the run goes on to stage G. A draft or discarded version is never used. Until B12a is registered (rule 5) the call is skipped.
   - Rates come from B04's seed (version 1) or a later B18 publish. **No stage needs the Admin sessions (B18, B19, G9)** to calculate or to produce the TG sheet (README §3).

**Runs**
11. **Intake run:** after upload, B06a calls `schedule_intake`. It runs stage A only (job kind `intake`, key `intake:{rfp_id}:{n}` where n is the id of the newest document not yet checked (a count could repeat the key of a finished intake job, so a later upload would not be checked)), so S03 lists ZIP contents and notes before "Calculate trips". The RFP status stays `uploaded`. Stage A runs again at the start of every processing run for any document still `not_checked`.
12. **Processing run** (`POST /processing`, BQ1): allowed when the status is `uploaded`. A late-document run (rule 13) uses the same steps from `flags_to_review`. In one transaction: lock the RFP row, take the shared rates advisory lock (rule 22), increment `rfp.processing_run_no`, insert `background_job` (kind `extraction`, key `extraction:{rfp_id}:{runNo}`, `max_attempts` 3, `request_id`), set status `processing`. Enqueue after commit.
13. **Late-document run** (FR-WS-04, FRD 1.1, BQ2, W §7.7): a document added after a calculation re-runs it automatically. B06a's add request calls `start_processing(session, rfp, user_id=…, late=True)` in its own transaction, while the status is `flags_to_review` and at least one document is in `status = uploaded`; the status goes to `processing` and the job is enqueued after commit. `documentIds` = documents in `status = uploaded`. Stages A–C run for those only; D–G run for the whole RFP, and only the affected fields are re-flagged. B11 keeps corrections (W §7.7). A document added while the RFP is still `uploaded` waits for Calculate trips (rule 12).
14. **Recalculation run:** `pipeline.start_recalculation(rfp_id, from_step, reason)`, called by B13b, B18 and B19. Kind `recalculation` (created by B02a), key `recalc:{rfp_id}:{lock_version}` (B13b). `from_step` is `merge` (stage D, after merge, split or exclude, W §10.3), `step_1` to `step_5` (stage E, which starts at that rule-book step), `calculation` (F) or `flags` (G). No AI is called again (W §10.3): stages D and E reuse the answers stored in `ai_answer` (B11 rule 8, B12b rule 5e), and a question with no stored answer takes its no-AI default there. The same key returns the running job; a different active run gives `PipelineRunning`. `current_step` reports the step (`step_4`, `calculation`, …) so B13b can show it. The status does not change while it runs (W §14.1 has no recalculating status); a filled gap closes its flag and the RFP stays `flags_to_review`. Retry waits follow B13b (1 s, 4 s, 16 s).
15. **One active run per RFP:** partial unique index `uq_background_job_rfp_id_active_run` on `rfp_id` where kind is `extraction` or `recalculation` and status is `queued`, `running` or `retrying`. A second start gets 409 `PIPELINE_RUNNING` with `details: [{ jobId }]`. The idempotency key stops a double click from making two rows (README §3).
16. **Failure:** a stage error is retried by Procrastinate up to `max_attempts` (waits 30 s, then 120 s), resuming from the checkpoint. After the last attempt: job `failed` with `error_code` and the user-facing `error_message`, document statuses kept, RFP `processing_failed` (W §18.1).
17. **Manual retry** (`POST /processing/retry`): only from `processing_failed`. The same job row goes back to `queued` with `attempt = 1`, keeping its checkpoint and idempotency key; status `processing`; audited.
18. **Cancellation:** `cancel_run(rfp_id, user)` sets `cancel_requested_at`. The runner stops at the next check: job `cancelled`, RFP `processing_failed` with error "Processing was cancelled."; retry resumes. No endpoint: S04 has no cancel (S04 out of scope). Used by tests and later sessions.
19. **End of run:** after stage G the status always goes to `flags_to_review`, even with no open flag (Proceed is then unlocked). The run never stops early for missing information: a gap is a blocking flag (FRD 1.1 FR-QR-03, FQ9). The frontend opens the flags page when it sees `flags_to_review` (FR-IN-05).
   - **Recalc marks the run applied are closed.** When any run reaches stage G (processing, late-document or recalculation), the open `recalc` items whose change this run applied are closed: `rate_publish` when rule 10a moved the RFP to that version, and `dictionary_change` or `location_exception_change` when rule 10a moved `dictionary_as_of` past the change. This is done in stage G's transaction, so outputs are no longer shown out of date (B15) for a change already calculated. A mark the run did not apply stays open.

**Status machine (FRD 1.1 statuses, FQ8)**
20. Only `set_status` changes `rfp.status`. It refuses a move not in this table, sets `status_changed_at`, increments `lock_version`, and writes `audit_entry` (`action = status_change`, `old_value`, `new_value`, `reason`, `user_id`, `request_id`) in the same transaction.

| From | To | Called by |
|---|---|---|
| `uploaded` | `processing` | B06b processing run (Calculate trips) |
| `processing` | `flags_to_review`, `processing_failed` | B06b |
| `processing_failed` | `processing` | B06b retry |
| `flags_to_review` | `processing` | B06b late-document run (document added after a calculation) |
| `flags_to_review` | `generate_proposal` | B15 Proceed to output (snapshot, TG sheet, cover email) |
| `generate_proposal` | `approval_required` | B15 (proposal generated) |
| `approval_required` | `approved` | B15 approve (required fields complete) |
| `approval_required` | `generate_proposal` | B22 Change template: a new generation replaces the ready proposal (B22 rule 3) |
| `generate_proposal`, `approval_required`, `approved` | `flags_to_review` | B15 reopen (next revision) |
| any status except `closed` | `closed` | B21a Close as not quotable, reason required (allowed from `uploaded`, BQ27, and from `approved`, BQ33) |

There is no separate `stage` field and no mapping function (FQ8, FRD 1.1): every API returns `rfp.status` with the values above. A failed generation is not a status: the RFP stays `generate_proposal` (FQ11, B15).

**Rates lock (FR-AD-09, FQ4, W §16.1)**
21. B06b creates `app/services/rates/lock.py` with `RATES_LOCK_KEY` and `rates_locked(session)`; B18 adds `assert_unlocked` there. `rates_locked` is true while a `background_job` has `status IN ('queued','running','retrying')` and `kind IN ('extraction','generation','recalculation')` (uses `ix_background_job_kind`). This is the B18 definition; `proposal_generation` does not count, because a proposal reads no rate.
22. Race-free (FQ4): whenever B06b enqueues or starts a job of those kinds (`start_processing`, `retry_processing`, `start_recalculation`, and `enqueue` for B15's `generation`), it takes `pg_advisory_xact_lock_shared(RATES_LOCK_KEY)` in the same transaction that creates or re-queues the `background_job` row. B18 takes the exclusive `pg_advisory_xact_lock(RATES_LOCK_KEY)`, then checks `rates_locked`. So a publish and a job start cannot pass each other.

**Cleanup (BQ8)**
23. Procrastinate periodic task, daily at `CLEANUP_CRON` (`0 2 * * *` UTC). In this order: `sign_in_attempt` rows older than 90 days first; then `auth_session` rows past `absolute_expires_at` that no remaining `sign_in_attempt` references (`sign_in_attempt.auth_session_id` is `RESTRICT`, so a session still referenced by a kept attempt waits until that attempt expires); `health_check_result` rows older than 30 days (DB design v2 periods); finished Procrastinate jobs older than 30 days, and storage objects under `files/` with no `stored_file` row older than 24 hours (B06a rule 10). RFP data, including job rows and page images, is never purged (BQ8). Batches of 1,000, so a long cleanup does not hold locks.

## Data
**Reads and writes:** `background_job` (all columns), `rfp.status`, `status_changed_at`, `lock_version`, `processing_run_no`, `source_document.status`, `read_state`, `page_count`, `kind`, `format`, `not_read_reason`; `review_item` count (read, for `flagsRaised`).

**Migration `b06b_jobs`**
| Change | Detail |
|---|---|
| Procrastinate schema | The SQL from `procrastinate.schema.SchemaManager.get_schema()` of the pinned version, run with `op.execute`. A Procrastinate upgrade adds its migration SQL as a new revision |
| `job_kind` | `ALTER TYPE job_kind ADD VALUE IF NOT EXISTS 'intake'` (B02a already creates `recalculation`) |
| `uq_background_job_rfp_id_active_run` | `UNIQUE (rfp_id) WHERE kind IN ('extraction','recalculation') AND status IN ('queued','running','retrying')` |
| Downgrade | Drop the index; delete `intake` rows, recreate `job_kind` without `intake` only, keeping `recalculation` (rename, create, `ALTER COLUMN … USING kind::text::job_kind`, drop old); drop every Procrastinate object (tables, functions, triggers, types named `procrastinate_*`) |

Indexes used: `ix_background_job_rfp_id_kind_created_at` (latest run for S04), `ix_background_job_kind` (rates lock), `uq_background_job_idempotency_key`, the new partial unique index.

No seed data.

## API
**`POST /rfps/{id}/processing`** (no body) → **202** `{ jobId, statusUrl: "/api/v1/rfps/{id}/processing" }`. Codes 202, 401, 404, 409 (`PIPELINE_RUNNING`, `WRONG_STATUS`). S03: matches. On 409 `PIPELINE_RUNNING` the frontend should go to S04 as well.

**`GET /rfps/{id}/processing`** → 200:
```
{ status, percent, current: { n, of } | null, flagsRaised: int | null,
  documents: [{ id, name, result, reason, detail }], error: { code, message } | null, jobId | null }
```
- `status` is `rfp.status` (FQ8: no `stage` field). `percent` sums the weights of done stages, plus the done share of the running per-document stage; 100 when the run ended. `current.n` is the number of run documents done in stages B and C plus one, `of` their count. `flagsRaised` is the open `review_item` count after stage G, else null.
- `documents`: run documents, ZIP rows hidden, named by `folder_path` + name (FR-IN-05). Once a document is checked, `result` is `accepted` (`read_state = read`), `corrupted` (`not_read` with reason `corrupt`, which includes a document that still could not be read after its retries, rule 6) or `skipped` (`not_read` with any other reason). `reason` is the `not_read_reason`, null when accepted. Every document ends with one of these three marks, so the counts add up to the number of documents (AC-IN-07). Each skipped or corrupted document, except a duplicate, raises a blocking flag in stage G (`skipped_document` or `corrupted_document`, B13a). `result` and `detail`:

| Document state | `result` | `detail` (S04 texts; ours where marked) |
|---|---|---|
| `status = uploaded`, not reached | `waiting` | "" |
| In stage B or C | `reading` | "OCR on scanned pages" when B07 is running OCR on it, else "Reading" (ours) |
| Read, PDF or DOCX, native | `accepted` | "Read: {n} pages, native text" |
| Read, some pages OCR | `accepted` | "Read: {n} scanned pages with OCR" |
| Read, kind `client_correspondence` | `accepted` | "Read as client correspondence: {n} pages" |
| Read, XLSX | `accepted` | "Read: {n} sheets" |
| Read with pages below the OCR threshold | `accepted` | the above plus ", {k} pages too unclear to use" (ours) |
| `password_protected`, `protected_workbook` | `skipped` | "Password protected, so it cannot be read. Attach an unlocked copy." |
| `unsupported_type`, `no_table`, `hidden_sheet` | `skipped` | "Not an accepted file type." / "No sheet with a table could be read." (ours) |
| `duplicate` | `skipped` | "Same file as {name}: read once." (ours) |
| `corrupt` (also after failed retries, rule 6) | `corrupted` | "The file cannot be opened." |

- Before any run: `percent` 0, documents `waiting`, `current` null. When the run ends, `status` is `flags_to_review` and the frontend opens the flags page (FR-IN-05). Codes 200, 401, 404. S04: matches, with `jobId`, `documents[].id` and `documents[].reason` added.

**`POST /rfps/{id}/processing/retry`** (no body) → **202** `{ jobId, statusUrl }`. Codes 202, 401, 404, 409 (`WRONG_STATUS` unless `processing_failed`; `PIPELINE_RUNNING`). S02a, S04: match.

## Background jobs
| Job | Trigger | Idempotency key | Retries | Progress | Failure |
|---|---|---|---|---|---|
| `intake` | B06a after upload | `intake:{rfp_id}:{newest unchecked document id}` | 3, 30 s then 120 s | `current_step = intake` | Documents stay `not_checked`; stage A reruns in the next processing run |
| `extraction` | `POST /processing`, or a document added after a calculation (B06a) | `extraction:{rfp_id}:{runNo}` | 3, from the checkpoint | `current_step`, `progress = { pct, steps: [{ key, state }], docs: { done, of } }` | `failed`, RFP `processing_failed`; `POST /retry` |
| `recalculation` | `start_recalculation` (B13b, B18, B19) | `recalc:{rfp_id}:{lock_version}` | 3, 1 s, 4 s, 16 s (B13b) | `current_step` = rule-book step | `failed`; the RFP keeps its last good calculation; B13b shows it |
| cleanup | daily cron | Procrastinate periodic lock | next day | log line only | next day |

AI and OCR calls retry inside B09 and B07 (README §3); the job retry is for crashes and other errors.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `PipelineRunning` | 409 | `PIPELINE_RUNNING` | "This RFP is already being processed." |
| `NothingToProcess` | 409 | `WRONG_STATUS` | "There are no new documents to read." |
| `ProcessingNotAllowed` | 409 | `WRONG_STATUS` | "Trips cannot be calculated in this status." |
| `RetryNotAllowed` | 409 | `WRONG_STATUS` | "Only failed processing can be retried." |
| `InvalidStatusChange` | 500 (internal bug, logged) | `INTERNAL_ERROR` | "Something went wrong. Try again later." |
| `NotFound` | 404 | `NOT_FOUND` | "This RFP does not exist." |

Job error messages stored in `background_job.error_message`: "Processing failed. Retry it, or contact support with reference {jobId}." (generic), "Processing was cancelled." (`CANCELLED`).

## Security and audit
- Session required. Every query filters by `rfp_id` from the path; a job only touches its own RFP.
- Audited: run start (`create` on `background_job` with the user), every status change (rule 20), manual retry, cancellation.
- Never logged: document names, page text, model input or output. `error_message` holds only fixed texts; exception details go to the log without RFP text.

## Scale and performance
- NFR-01: up to 50 pages from "Calculate trips" to flags in 10 minutes. Budget: A under 30 s, B 3 min (OCR in parallel), C 5 min (4 documents at once), D–G 1 min.
- About 20 job rows per RFP, 500 RFPs a year. S04 polls every 3 seconds: one query on `ix_background_job_rfp_id_kind_created_at` plus one on `ix_source_document_rfp_id_kind`.
- Scale by adding worker replicas: Procrastinate fetches with `FOR UPDATE SKIP LOCKED`. Worker command `procrastinate --app=app.jobs.app worker --queues=pipeline,output,default --concurrency=2`. The worker image holds LibreOffice and bubblewrap (B07). On shutdown the worker finishes the current stage; a job left by a killed worker is re-queued by Procrastinate's stalled-job check, then resumes from its checkpoint.

## Observability
- Logs: `job.started`, `job.stage_done` (`background_job_id`, `rfp_id`, `stage`, `seconds`, `docs`), `job.failed` (`error_code`, `attempt`), `job.cancelled`, `rfp.status_changed` (`from`, `to`), `cleanup.done` (counts per table). All carry `request_id` and `background_job_id`.
- Metrics: `job_duration_seconds{kind}`, `stage_duration_seconds{stage}`, `job_failures_total{kind,code}`, `queue_depth{queue}`, `run_documents_total{result}`.

## Tests
- **Unit:** `set_status` table (every allowed and refused move over the eight statuses); percent maths; document result, reason and detail mapping (every `read_state` and reason gives `accepted`, `skipped` or `corrupted`); checkpoint resume picks the right stage and documents.
- **Integration** (PostgreSQL, Procrastinate in-memory connector for unit, real for integration): two concurrent `POST /processing` give one job and one 409; retry resumes at the failed stage with fake stages that fail once; one failing document does not stop the others; a document added to a `flags_to_review` RFP starts a run (status `processing`) that passes only new documents to A–C and all to D–G, and ends at `flags_to_review`; a run with no flag raised still ends at `flags_to_review`; cancellation; rates lock true while a run is queued and false after; advisory lock blocks a start during a publish; cleanup deletes only rows past their period, deletes attempts before sessions and keeps a session a kept attempt references, and never touches RFP rows; `start_recalculation` returns the running job for the same key; a recalculation from `calculation` calls `pin_reference_versions` before stage F (fake B12a stage records the call); stage F refuses a draft or another manual's version and raises the blocking flag instead, and the run still ends at `flags_to_review`; a late-document run on an RFP with an open `rate_publish` mark moves it to the new version and closes the mark at stage G, while a mark it did not apply stays open; migration upgrade and downgrade.
- **Acceptance:** FRD ACs for these behaviours sit in other modules; this session adds:

| AC / NFR | Test |
|---|---|
| AC-WS-03 | `test_ac_ws_03_processing_begins`: "Calculate trips" moves `uploaded` to `processing` with an audited status change |
| AC-IN-05 | `test_ac_in_05_processing_screen_marks`: an RFP with readable, password-protected, unsupported, duplicate and corrupt documents; `GET /processing` lists every document with `accepted`, `skipped` or `corrupted`; the counts add up to the number of documents; the final status is `flags_to_review` |
| NFR-06 | `test_nfr_06_layer_error_retried_then_surfaced`: a stage fails three times; job `failed`, RFP `processing_failed`, S04 `error` set |
| NFR-01 | `test_nfr_01_timing_budget` (marked `slow`): 50 invented pages with fake AI and OCR finish under 10 minutes |

- **Fixtures:** fake stages that sleep, fail once or fail always; invented RFPs with three to eight documents in each read state.

## Out of scope
The stage logic itself (B06a A, B07/B08 B, B10a/B10b C, B11 D, B12a/B12b E, B05 F, B13a G). Recalculation triggers (B13b). Output jobs (B15, B22). The rates editing endpoints (B18). Closing (B21a).

## Done
- [ ] README §7 checklist
- [ ] `PIPELINE_DOC_CONCURRENCY`, `CLEANUP_CRON`, `PROCRASTINATE_*` settings in `config.py` and `.env.example`
- [ ] Worker command and image contents written in the deployment notes
- [ ] The stage contract is in the docstring of `app/pipeline/registry.py`, so B07 to B13a can plug in
