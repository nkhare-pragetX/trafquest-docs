# B21b Audit log export

**Branch:** `feature/be-b21b-audit-export` · **Depends on:** B21a, B15 · **Status:** see [README](README.md) §2

## Goal
Export an RFP's audit log, every value with its full provenance chain and its history, as one XLSX file per RFP, or several RFPs as one ZIP. The export runs as a job (BQ5), uses one service for the workspace and the Output screen so both give identical files, labels each file frozen snapshot or working copy from the status, and records who made it.

## FRD IDs and workflow sections
- FR-WS-05 (AC-WS-05), FR-OP-09 (AC-OP-09), NFR-04
- E2 data note: "Each audit-log export records who exported which RFPs and the label applied"
- W §15.6, §10.5 (the provenance chain), §15.1 (snapshot)
- README §5: BQ5, FQ8

## Depends on
| Session | Uses |
|---|---|
| B21a | `exportLabel` rule shared with the list; RFP identity |
| B15 | `snapshot.latest`, `rfp_snapshot.payload` (frozen values and sources), `output_approval` |
| B13a | `values.to_c02` (working-copy values), flag status mapping |
| B03 | `audit_entry` (history), session user, `audit.record(...)` |
| B06a | `Storage`, `stored_file` |
| B06b | Job queue, `background_job` |

## Inputs and outputs
- **In:** one RFP ID, or a list of RFP IDs, and the screen it came from.
- **Out:** `export_job`, `export_job_rfp`, a stored XLSX or ZIP, status and download endpoints.
- **Service functions other sessions call:** `audit_export.build_rfp_file(rfp_id) -> (bytes, label, snapshot_id)`; `audit_export.label_for(rfp) -> 'frozen_snapshot' | 'working_copy' | None` (B21a list rows).

## Rules

**1. Label** (FR-WS-05, W §15.6). Decided by the server from the status; the user never chooses it.

| RFP | Label | Data source |
|---|---|---|
| `approved` | `frozen_snapshot` | the approved revision's `rfp_snapshot` |
| `closed` with an approved revision | `frozen_snapshot` | that revision's snapshot |
| `flags_to_review`, `generate_proposal`, `approval_required`, and `closed` with no approval | `working_copy` | current values of the current revision |
| `uploaded`, `processing`, `processing_failed` | not available | 422 |

`export_job_rfp.snapshot_id` is set for every frozen file (DB check `ck_export_job_rfp_frozen_has_snapshot`). A closed RFP that was never approved has no snapshot, so it is a working copy (the S02a note says "Frozen snapshot" for every closed row; the server's `exportLabel` decides) (BQ28, confirmed).

**2. One service, identical files** (FR-OP-09, AC-OP-09). Both screens call `build_rfp_file`. The file holds no export time and no exporter; those are in `export_job` and `audit_entry`. Workbook properties (`created`, `modified`) are set to the snapshot time (frozen) or the RFP's last change (working copy), and ZIP entry times to the same, so two exports of an unchanged RFP are byte-identical whichever screen started them.

**3. File format** (decision): **one XLSX per RFP**, written with `openpyxl` (already a B04/B15 dependency). Reasons: one file holds several tables (values, trips, flags, history), engineers open it in Excel, and an XLSX keeps text such as quotes intact where CSV would need one file per table. A bulk export is a ZIP of those XLSX files, one per RFP, named by reference. Sheets:

| Sheet | One row per | Columns |
|---|---|---|
| `Summary` | RFP (one row block) | Label ("Frozen snapshot" or "Working copy"), reference, RFP name, development, revision, status, emirate, manual, authority, rate zone and what decided it, rates version, study-level scheme version, dictionary as of, governing period and trips, level and level decision with reason, snapshot number and SHA-256 (frozen) |
| `Values` | value (current, and for a working copy also the superseded ones, marked) | development, line, field, label, value, unit, kind (stated, derived, conflict, none), basis, set by (document, rule, dictionary, assumption, engineer, client reply, professional figure), file, folder path, page or `sheet!cell`, section, quote, model reading, confidence score, band and four parts, cap and note, rule ID and version, dictionary entry, derived-from value IDs and formula text, conflict options with the chosen one, changed by, changed at, reason, previous value, current or superseded |
| `Trips` | calculation line and period | development, option, line, class, coefficient row, quantity, conversion factor, rate, In and Out shares, exact trips, day type; then the period totals exact and rounded up, and the governing period (W §10.5 first link) |
| `Flags` | flag, missing item and assumption | number, kind, reason and added reasons, title, detail, state, who and when, how, `section_no` (FQ14) |
| `History` | `audit_entry` of the RFP | time (UTC), user, action, entity, field, old value, new value, driven by, decision level, rule ID and version, source reference, reason |
| `Documents` | source document | file, folder path, format, kind, pages, read state, not-read reason, late or not, uploaded by and when |

This is the W §10.5 chain: trips → calculation line → land-use line → every fact and value → exact place, plus who changed what, when and why (W §15.6, NFR-04).

**4. Frozen versus working data.** A frozen file reads `Summary`, `Values`, `Trips` and `Flags` from the snapshot payload only, and `History` up to the approval time of that revision. A working copy reads the live tables and all history to now.

**5. Cell safety.** Text that starts with `=`, `+`, `-` or `@` is written as text (`data_type='s'` with quote prefix), never as a formula, so RFP text cannot run in Excel. Long text is written whole (XLSX cell limit 32,767 characters; longer text is cut with "…" and the cut is noted in the cell).

**6. Bulk.** 1 to 200 RFP IDs, no duplicates. Every RFP must be exportable; otherwise 422 lists the references that are not (AC-WS-05: rows that are uploaded, processing or failed processing cannot be selected). One `export_job` (`kind='bulk_zip'`) with one `export_job_rfp` row per RFP and its label.

**7. Who made it** (E2 data note): `export_job.created_by`, `origin` (`workspace` or `output`), and one `audit_entry` `export` per RFP with the label. Each download also writes `audit_entry` `export`.

## Data
**Reads:** `rfp`, `rfp_snapshot`, `output_approval`, `field_value`, `field_value_source`, `field_value_input`, `land_use_line`, `calculation*`, `review_item`, `audit_entry`, `source_document`, `app_user`, `rate_table_version`.
**Writes:** `export_job` (`kind`, `origin`, `background_job_id`, `stored_file_id`, `status`, `created_by`), `export_job_rfp` (`export_job_id`, `rfp_id`, `label`, `snapshot_id`), `stored_file`, `background_job`, `audit_entry`.

No new columns. Indexes used: `ix_export_job_created_by_created_at` (who exported), `ix_export_job_rfp_rfp_id` (exports of an RFP), `ix_field_value_rfp_id_field_key`, `ix_field_value_superseded_by_id` (value history chain), the `audit_entry` index on `rfp_id` (B02a), `uq_output_approval_rfp_id_revision_no`. No seed data.

## API
| Method and path | Request | Response | Codes | Frontend |
|---|---|---|---|---|
| `POST /rfps/{id}/audit-log/export` | `{ origin?: "workspace" \| "output" }` (default `workspace`) | 202 `{ exportId, jobId }` | 202, 404, 422 | S02a, S08a: shape change (BQ5); S08a sends `origin: "output"` |
| `POST /rfps/audit-logs/export` | `{ rfpIds: [uuid], origin?: "workspace" }` | 202 `{ exportId, jobId }` | 202, 404, 422 | S02a: shape change (BQ5) |
| `GET /exports/{exportId}` | | `{ id, kind, status, fileName, rfps: [{ rfpId, reference, label }], error, createdAt, createdBy }` | 200, 404 | S02a, S08a: new (BQ5) |
| `GET /exports/{exportId}/file` | | the XLSX or ZIP stream, `Content-Disposition: attachment` | 200, 404, 409 `WRONG_STATUS` | S02a, S08a: new (BQ5) |

- `status`: `queued`, `running`, `ready`, `failed` (from `job_status`: `queued` → queued, `running` and `retrying` → running, `succeeded` → ready, `failed` and `cancelled` → failed). S02a polls until `ready`.
- `fileName`: `{reference}_R{n}_audit_log_{frozen_snapshot|working_copy}.xlsx`, or `audit_logs_{yyyy-mm-dd}_{count}.zip`.
- The row toast in S02a ("… downloaded (frozen snapshot)." or "(working copy, not frozen).") reads the label from `rfps[0].label`.
- No roles: any signed-in user can read any export (W §2 decision 10). No list endpoint, so no pagination.

## Background jobs
**Audit export** (`background_job.kind='audit_export'`):
- Trigger: either `POST` above.
- Idempotency key: `audit_export:{sha256 of the user ID, the kind, and the sorted RFP IDs with their lock_version}` (the user is inside the digest so the key fits `idempotency_key`, 100 characters). After a failed run the next request adds `:{n}`. A double click while the first is running returns the same `exportId`.
- Steps (`current_step`): `collect`, `write`, `store`; `progress` `{ "done": 3, "total": 12 }` (RFPs written).
- Each RFP file is built in memory and the whole result stored once; a retry rebuilds from the start (exports are cheap and read-only). 3 attempts, waits 5 s then 30 s.
- Failure: `export_job.status='failed'`, `error` "The audit log could not be prepared. Try again." The user starts a new export.
- Labels are decided when the job starts (`export_job_rfp` written in the `POST` transaction), so a status change during the job does not change the label.

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This RFP does not exist." / "This export does not exist." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "The audit log is available after processing." / "These RFPs cannot be exported yet: {references}." / "Select between 1 and 200 RFPs." |
| `WrongStatusError` | 409 | `WRONG_STATUS` | "The export is not ready yet." / "The export failed. Start it again." |

## Security and audit
- Signed-in session. Files go through `Storage` and the server, never a public link (W §18.2). `exportId` is a UUIDv7; the export only holds RFPs the request named.
- Audited: each export (`export`, per RFP, with label and `export_job` ID), each download.
- Cell safety rule 5 stops formula injection from RFP text.
- Never logged: file contents, quotes, values. Logs carry IDs and counts only.

## Scale and performance
- One RFP: up to about 600 values, 2,000 history rows, 50 flags: file under 1 MB, built in under 5 s. Bulk of 200 RFPs: under 3 minutes, ZIP streamed to storage.
- Queries per RFP are fixed in number (values, sources, inputs, lines, calculation rows, flags, history, documents), each on the indexes above; no per-value queries.

## Observability
- Logs: `export.requested` (export_id, kind, origin, rfp_count, user_id, request_id), `export.finished` (export_id, bytes, duration_ms), `export.failed` (export_id, error_code), `export.downloaded` (export_id, user_id).
- Metrics: `audit_export_duration_ms{kind}`, `audit_export_failures_total`, `audit_export_rfps_total{label}`.

## Tests
**Unit:** label table for every status, including closed with and without approval; cell safety for `=SUM(A1)`, `+1`, `-1`, `@x`; workbook properties fixed; sheet columns present.
**Integration:** single export → 202, job → `ready`, file has the six sheets and the label; frozen export reads only the snapshot (change a live value after approval, export again, file unchanged); working copy shows a superseded value and the engineer's reason; bulk with a `processing` RFP → 422 naming it; bulk of three → ZIP with three files and three `export_job_rfp` rows; download before ready → 409; double click returns the same export.

**Acceptance:**
| AC | Test |
|---|---|
| AC-WS-05 | `test_ac_ws_05_row_and_bulk_export_labelled_processing_refused` |
| AC-OP-09 | `test_ac_op_09_output_and_workspace_exports_identical` |
| NFR-04 | `test_nfr_04_value_traces_to_page_user_or_rule_version` |

**Fixtures:** the B15 approved "Example Tower" RFP; an invented working-copy RFP with a correction, a rule-set value (invented rule) and an XLSX source; a `processing` RFP.

## Out of scope
The workspace list and labels shown on rows (B21a). Snapshot content (B15). Audit entries themselves (B03). Deleting old export files (BQ8 cleanup in B06b).

## Done
- [ ] README §7 checklist
- [ ] Byte-identical files from both screens (test)
- [ ] Formula-injection test passes
- [ ] S02a and S08a API sections updated for the job flow (BQ5) and `origin`
