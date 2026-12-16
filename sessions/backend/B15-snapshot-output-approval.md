# B15 Proceed, snapshot, TG sheet, cover email, approval, reopen

**Branch:** `feature/be-b15-output-approval` · **Depends on:** B13b, B14 · **Status:** see [README](README.md) §2

## Goal
Proceed re-checks the gate on the server, freezes an immutable snapshot, and generates the TG sheet and cover email from TrafQuest's templates in a job with up to 3 tries. The Output screen gets its data, the engineer-only fields (no fee field for now, BQ24) and approval; downloads open only after approval. Reopen starts the next revision and marks the old outputs out of date, and a rate publish marks unapproved outputs out of date.

## FRD IDs and workflow sections
- FR-OP-01, FR-OP-02, FR-OP-06 (clause part), FR-OP-07, FR-OP-08, FR-OP-10 (AC-OP-01, AC-OP-02, AC-OP-06, AC-OP-07, AC-OP-08, AC-OP-10)
- FR-TG-04 (AC-TG-04), E10 data note (calculation, rates version, In/Out splits, governing period and option choice snapshotted on proceed)
- W §15.1, §15.2, §15.4, §15.5, §14.1 (no Generating status), §9 (Abu Dhabi level names)
- FRD 1.1 E10, E14 (Proceed locked until every flag is resolved; no separate governing-figure confirmation), FR-AM-06/07 (fee-basis clause only for a kept assumption), S08.7 and AC-OP-04 (no Generating screen)
- README §5: W14, BQ7; FQ8 and FQ11 are resolved by FRD 1.1 (status list; no S07 screen)

## Depends on
| Session | Uses |
|---|---|
| B13a | `review.gate`, `values.to_c02`, flag copy on a new revision |
| B13b, B06b | `pipeline.start_recalculation(rfp_id, 6, 'reopen')` for the new revision; the one-run-per-RFP lock |
| B14 | `fee_clause.required` |
| B05 | Calculation rows, exact and ROUNDUP totals, parking (printed, W14), level |
| B06a | `Storage`, `stored_file` |
| B06b | Job queue, `background_job` |
| B07 | LibreOffice in the worker image (test recalculation of the template formulas only) |
| B22 | A ready `proposal` for approval; `proposal.render_final` hook at approval |

## Inputs and outputs
- **In:** a reviewed RFP; the published templates; the S08a fields.
- **Out:** `rfp_snapshot`; `generated_output` files; `email_draft` (`kind='cover'`); `output_approval`; status changes `flags_to_review` → `generate_proposal` (Proceed) → `approved` (Approve), and back to `flags_to_review` on reopen. B22 sets `generate_proposal` → `approval_required` when the proposal is ready.
- **Service functions other sessions call:** `snapshot.latest(rfp_id, revision_no)` (B21b export, B22 proposal); `output.out_of_date(rfp_id) -> str | None` (S08 banner, B22).

## Rules

**1. Proceed** (FR-OP-01, W §15.1, AC-OP-01)
1. Check `baseVersion` and status `flags_to_review` (else 409 `WRONG_STATUS`), then `review.gate` (B13a rule 8). Proceed stays locked until **every** flag is resolved with Fix or Keep (FRD 1.1 E10, E14); the server re-checks here. There is no separate confirmation of the governing figure (FRD 1.1 E10). A failing gate returns 422 `GATE_FAILED` naming the failing item, with the first blocker's text ("The server gate did not pass: class 116 has no rate row. Add the rate in Admin, Rates, then proceed.", S06.9), writes `audit_entry` `gate_failed`, and changes nothing. FQ14: there are no sections, so the failing blocker (and its `flagId`) stands for the "failing section" of AC-OP-01.
2. On pass: freeze the snapshot (rule 2), lock the calculations (`calculation.status='locked'`, `snapshot_id`, `locked_at`, `locked_by`), set status `generate_proposal`, write `audit_entry` `gate_passed`, enqueue the generation job, return 202. The engineer lands on Output (S08); there is no Generating screen or status (FRD 1.1 S08.7, W §14.1).

**2. Snapshot** (W §15.1, E10 data note). `rfp_snapshot.payload` (jsonb), never updated afterwards (AC-OP-02):
- RFP identity, revision, emirate, manual, authority, rate zone and what decided them; grouping and developments.
- Per development: options and the chosen or governing one; lines with wording, class code, `coefficient` ID, quantity, unit, basis, Plan B rung, excluded lines with reason; every line value in the C02 shape with all its sources.
- Per line and period (weekday and weekend): rate, In and Out shares, exact trips; period totals exact and rounded up; parking per type (W14); governing period and trips; calculated and decided level, threshold compared, borderline data.
- Versions used: `rate_table_version_id`, rules used (rule ID and version per value), `dictionary_as_of`, settings versions, study-level scheme version.
- Review state (B22 reads these names): `flags` (every flag with `reason`, `state`, `how`, `closedBy`); `assumptions` and `missingInputs`, each item as `{ id, reason, fieldKey, valueId, status, resolution, resolutionNote, resolvedBy, resolvedAt }` with its final `review_item.status` (`confirmed_by_client`, `replaced`, `kept_with_fee_clause`, `resolved`, `open`) and `resolution` (`client_reply`, `professional_figure`, `engineer_entry`, …); `feeClauseRequired` (B14 `fee_clause.required` at proceed: true only when an assumption was kept with Keep; a professional figure gives no clause, FRD 1.1 FR-AM-06/07).
`payload_sha256` is the SHA-256 of the canonical JSON (sorted keys). `snapshot_no` is 1 per revision; a generation retry reuses the snapshot.

**3. Generation job** (FR-OP-02, AC-OP-02). Steps `tg_sheet`, then `cover_email`. Each attempt writes `generated_output` rows (`attempt_no` 1 to 3, `status='generating'`), then `ready` with the file. After the 3rd failed attempt: outputs `failed`, snapshot kept, and the RFP stays `generate_proposal`. The failure lives in the output payload (`generation.status = failed`, `error`) and Output shows it with Retry (`POST /output/retry`). There is no `generation_failed` status (FRD 1.1 C6). Nothing can be downloaded before approval in any case, so no partial file is ever served. Success: the TG sheet and cover email are `ready`; the RFP stays `generate_proposal` until B22 generates the proposal and sets `approval_required`.

**4. TG sheet** (W §15.2)
1. Template: the published `tg_sheet` template version for the RFP's manual (`tg_sheet_dubai_rta` or `tg_sheet_abu_dhabi_itc`), opened with `openpyxl`.
2. One worksheet per TG sheet decided in W §8.2 (one per `rfp_development`), copied from the template sheet and named by the development label (31 characters at most, made unique).
3. Header cells from the placeholder map (Seed data, DB design v2): Analyst, Client, Project Name, Location, TIS No., Date, Liaison Engineer, Revision ← `rfp.analyst`, `client_name`, `project_name`, `location_text`, `authority_tis_no`, `study_date` (today if empty), `liaison_engineer`, "R{revision_no}".
4. Table rows: class number and name, variable, rates and In/Out shares per period, quantity, trips per period, written as **values from the snapshot**, so the file always matches it. Template formulas in the filled range are replaced by values. Excluded lines are listed with no trips.
5. Parking columns are filled from the snapshot (W14): the rate per line in Table 1, the requirement per line and the rounded-up total in Table 2. Dubai has one column; Abu Dhabi has three (employees and residents, visitors, buses and trucks). W14 is reviewed against the 50 past TG sheets, so this stays one function that can be removed. Study level text cell gets our level label (`study_level_band.label`), which also fixes the Abu Dhabi sheet's printed level names (W §9).
6. A second sheet **"Basis and sources"**, one row per line: development, line, land use, class, quantity, unit, basis (stated, derived or assumed), file, page or `sheet!cell`, folder path, Plan B rung and assumption text (W §15.2 [Proposed]).
7. File name: `{reference}_R{n}_TG_sheet.xlsx`.

**5. Cover email.** From the published `cover_email` template version: subject "Proposal: Traffic Impact Study, {project}"; body "Dear {client contact name or [Client contact name]}, please find attached our proposal for the {level} Traffic Impact Study for {project}, with the trip generation sheet. We remain available for any clarification." (S08b). Stored as `email_draft` `kind='cover'` and as a plain-text file `{reference}_R{n}_cover_email.txt`. Never sent.

**6. Fields and approval** (W §15.4, FR-OP-07, FR-OP-10)
- Fields on S08a map to `rfp` columns: `analyst` → `analyst` (120), `rtaTisNo` → `authority_tis_no` (50), `liaisonEngineer` → `liaison_engineer` (120), `placeholders.clientContactName` → `client_contact_name` (200). There is no fee field for now (BQ24): `rfp.fee_amount` and `output_approval.fee_amount` stay empty, and the engineer writes the fee in the downloaded proposal. The platform never calculates a fee (AC-OP-10).
- Fields can change while the status is `generate_proposal` or `approval_required`.
- Approve is locked until the proposal is generated (status `approval_required`, else 409 `WRONG_STATUS`) and refused while a required field is missing (FRD 1.1 AC-OP-07). Approval checks, all reported together as 422 `APPROVAL_REFUSED`: Analyst and Client contact name filled (no fee, BQ24); a `ready` proposal for this revision (B22); outputs `ready` and not out of date (no open `recalc` item); generation succeeded. A stale `baseVersion` gets 409 `VERSION_CONFLICT` with the current version (AC-OP-08).
- On approval, in this order: render the final TG sheet and cover email with the entered fields (rules 4 and 5, under 2 s, new `generated_output` rows), call `proposal.render_final` (B22), then in one transaction write `output_approval` (`snapshot_id`, `proposal_id`, `fee_basis_clause_inserted` = the snapshot's `feeClauseRequired`, which B22 also used for the proposal), set status `approved`, write `audit_entry` `approve`.
- Downloads serve the latest `ready` output of each kind for the approved revision, while the status is `approved`, or `closed` after an approval (BQ33).

**7. Reopen** (FR-OP-08, W §15.5, AC-OP-08). Allowed from `generate_proposal`, `approval_required` and `approved`, but refused with 409 `JOB_RUNNING` "Generation is running. Cancel it or wait for it to finish, then reopen." while a TG sheet, cover email or proposal job is queued or running: `revision_no` + 1; old `generated_output` and `proposal` → `out_of_date` with "Reopened as revision R{n}."; the snapshot, approval and files stay; flags are copied to the new revision (B13a rule 5); `pipeline.start_recalculation(rfp_id, 6, 'reopen')` builds the new working calculation and clears open `recalc` items; status `flags_to_review`; `audit_entry` `reopen`. The review then shows `reopenedFrom`.

**8. Changes after output** (W §15.5, FR-OP-08). B18 (rate publish), B19 (go-live, location exceptions, dictionary) and B20 (templates, settings) do not recalculate. They mark each open, non-approved RFP with an open `review_item` of `kind='recalc'` (`rate_publish`, `template_change`, `settings_change`, `dictionary_change`, `location_exception_change`, `document_added`). Approved (`approved`) RFPs are never marked and keep their versions.

| State of the RFP | What B15 does with an open `recalc` item |
|---|---|
| Outputs exist (`generate_proposal` after Proceed, `approval_required`) | `GET /output` returns `outOfDate: { reason }` with the item's text, for example "Out of date: the Dubai rate table changed after this snapshot. Reopen review to recalculate before approving." (S08.4). Approval is refused. Reopen (rule 7) recalculates and the item becomes `cleared`. |
| Still in review (`flags_to_review`) | The review payload shows it and the gate blocks (B13a `out_of_date`). |

`generated_output.status` is set to `out_of_date` (with `out_of_date_reason`) when the RFP is reopened, so the old files stay listed as out of date.

## Data
**Reads:** `rfp`, `calculation*`, `land_use_line`, `field_value*`, `review_item`, `output_template`, `template_version`, `proposal`, `stored_file`, `rate_table_version`, `study_level_band`.
**Writes:** `rfp_snapshot` (`rfp_id`, `revision_no`, `snapshot_no`, `rate_table_version_id`, `payload`, `payload_sha256`, `created_by`), `calculation` (lock fields), `generated_output` (`snapshot_id`, `kind`, `template_version_id`, `stored_file_id`, `background_job_id`, `attempt_no`, `status`, `out_of_date_reason`), `email_draft` (`cover`), `output_approval`, `rfp` (fields, `status`, `revision_no`, `lock_version`), `review_item` (`recalc`), `background_job`, `audit_entry`.

Snapshot payload top-level keys (contract with B21b and B22): `rfp`, `jurisdiction`, `grouping`, `developments` (options, lines, values, trips, totals, parking, governing, level), `versions`, `flags`, `assumptions`, `missingInputs`, `feeClauseRequired`. The approval's clause flag is `output_approval.fee_basis_clause_inserted` (FR-OP-07, FR-OP-10).

No new columns. Indexes used: `uq_rfp_snapshot_rfp_id_revision_no_snapshot_no`, `ix_generated_output_rfp_id_revision_no_kind`, `uq_output_approval_rfp_id_revision_no`, `ix_review_item_rfp_id` (open recalc items), `ix_background_job_rfp_id_kind_created_at`.

**Seed (data migration plus a one-off seed command):**
- `output_template` `tg_sheet_dubai_rta` and `tg_sheet_abu_dhabi_itc` (`kind='tg_sheet'`), `cover_email` (`kind='cover_email'`), each with `template_version` v1 `published`, `placeholder_check='passed'`.
- The two XLSX template files are built by the seed command from the TG tab of each workbook (`Rate_sheet/Dubai_TG_Sheet.xlsx`, `Rate_sheet/AD TG Sheet.xlsx`), read from a path given at install time, never committed to the backend repo. The command **clears every example value** (header values and table rows hold a real past study) and keeps labels, formats and formulas. A test asserts the header value cells and the table range are empty. `placeholders` jsonb holds the cell map.
- B14 seeds the two email templates. Proposal templates: none in the sources (B22, B20).

## API
| Method and path | Request | Response | Codes | Frontend |
|---|---|---|---|---|
| `POST /rfps/{id}/review/proceed` | `{ baseVersion }` | 202 `{ next: "/rfps/{id}/output", jobId, snapshotId }` | 202, 404, 409 `VERSION_CONFLICT` / `PIPELINE_RUNNING` / `WRONG_STATUS` (not `flags_to_review`), 422 `GATE_FAILED` (`details: [{ reason, blockers }]`, the failing item first) | S06d: match (adds `jobId`, `snapshotId`) |
| `GET /rfps/{id}/output` | | output object below | 200, 404, 409 `WRONG_STATUS` before proceed | S08a, S08b |
| `PATCH /rfps/{id}/output/fields` | `{ analyst?, rtaTisNo?, liaisonEngineer?, placeholders?: { clientContactName? }, baseVersion }` | `{ version, fields, placeholders }` | 200, 409, 422 `VALIDATION_ERROR` | S08a: take `version` |
| `POST /rfps/{id}/output/approve` | `{ baseVersion }` | `{ status: "approved", approval, downloads }` | 200, 409 (`VERSION_CONFLICT`, or `WRONG_STATUS` unless `approval_required`), 422 `APPROVAL_REFUSED` (`details: [{ item, message }]`) | S08a: match |
| `POST /rfps/{id}/output/reopen` | `{ baseVersion }` | `{ next: "/rfps/{id}/review", revision }` | 200, 409 | S08a: match |
| `GET /rfps/{id}/output/files/{kind}` | `kind`: `tg-sheet`, `proposal`, `cover-email` | file stream with `Content-Disposition` | 200, 404, 409 `WRONG_STATUS` | S08a: match |
| `GET /rfps/{id}/output/email` | | `{ subject, body, templateVersion }` | 200, 404 | S08b: match |
| `POST /rfps/{id}/output/retry` | `{ baseVersion }` | 202 `{ jobId }` | 202, 409 `WRONG_STATUS` unless the last generation `failed` | S08a "Try again" |

**`GET /output` object:**
```json
{
  "rfpId": "uuid", "version": 15, "revision": 0, "status": "approval_required",
  "header": { "name": "Example Tower", "reference": "RFP-0000-151", "client": "Example Client", "project": "Example Tower",
              "plot": "0000000", "emirate": "Dubai", "authority": "RTA", "location": "Plot 0000000, Example Marina, Dubai", "date": "2026-12-16" },
  "snapshot": { "id": "uuid", "number": 1, "createdAt": "..." },
  "fields": { "analyst": null, "rtaTisNo": null, "liaisonEngineer": null, "revision": "R0" },
  "placeholders": [
    { "key": "clientContactName", "label": "Client contact name", "required": true, "value": null } ],
  "tgSheet": { "sheets": [{ "developmentId": "uuid", "label": "Example Tower", "level": "Level 2",
      "rows": [{ "lineId": "uuid", "classCode": "701", "landUse": "Residential apartments", "quantityValueId": "uuid",
                 "am": 120.5, "lt": 160.2, "pm": 210.9, "phg": 215.0, "excluded": false }],
      "totals": { "am": 312, "lt": 401, "pm": 527, "phg": 540 }, "governing": { "period": "pm", "trips": 527 } }] },
  "values": [ "C02 values of every quantity (B13a shape)" ],
  "templates": { "tgSheet": { "id": "uuid", "versionNo": 1 }, "coverEmail": { "id": "uuid", "versionNo": 1 }, "proposal": null },
  "generation": { "status": "succeeded", "attempt": 1, "maxAttempts": 3, "error": null,
                  "steps": [{ "key": "tg_sheet", "label": "TG sheet", "state": "done" }, { "key": "cover_email", "label": "Cover email", "state": "done" }] },
  "outOfDate": null,
  "approval": null,
  "downloads": { "tgSheet": false, "proposal": false, "coverEmail": false },
  "studies": [{ "rfpId": "uuid", "reference": "RFP-0000-151", "revision": 0, "date": "2026-12-16", "level": "Level 2", "status": "approval_required", "isThis": true }]
}
```
`outOfDate`: `{ reason }` (S08.4 text). `approval`: `{ by, at, feeClauseInserted }`. Line trips are exact (6 decimals); totals are rounded up. `generation.status` is the `background_job.status`; `error` is a user-facing message, shown with Retry when `status` is `failed` (the RFP stays `generate_proposal`). There is no `stage` field: `status` is one of the eight FRD 1.1 values. `studies` lists the RFPs of the same development (B21a `/studies` query). `templates.proposal` and the proposal state are added by B22.

**Shape against S08a:** S08a draws one table; with several developments the server sends one `sheets` entry each, so the screen needs one table per sheet. `rtaTisNo` keeps its S08a name for both manuals; the label comes from `header.authority` ("RTA TIS No." or "ITC TIS No."). "Approve" needs only Analyst and Client contact, as the S08a texts say (BQ24).

## Background jobs
**Generation** (`kind='generation'`):
- Trigger: proceed; `POST /output/retry`.
- Idempotency key: `generation:{snapshot_id}:{retry_no}`. A second proceed with the same snapshot returns the running job.
- `current_step`: `tg_sheet`, `cover_email`; `progress` `{ "steps": [...], "attempt": 1 }`, read by `GET /output`.
- Up to 3 attempts (`max_attempts=3`), waits 10 s then 60 s; each attempt restarts at the failed step. Failure codes: `TEMPLATE_UNREADABLE`, `STORAGE_ERROR`, `RENDER_ERROR`; messages "The TG sheet could not be generated. Try again." / "The cover email could not be generated. Try again."
- After 3 failures: job `failed`; the RFP stays `generate_proposal` and `GET /output` shows the error with Retry; retry starts a new job on the same snapshot.

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `GateFailedError` | 422 | `GATE_FAILED` | "The server gate did not pass: {blocker text}" |
| `ApprovalRefusedError` | 422 | `APPROVAL_REFUSED` | "Approval refused: {missing items, comma separated}." Items: "fill Analyst", "fill Client contact name", "generate the proposal first", "the outputs are out of date; reopen review" |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Refused: someone else changed this RFP. The output screen has been reloaded." (S08.5) |
| `WrongStatusError` | 409 | `WRONG_STATUS` | "Downloads open after approval." / "This RFP has no output yet. Proceed from the review first." / "Generation can be retried only after it failed." / "Approve opens once the proposal is generated." |
| `PipelineRunningError` | 409 | `PIPELINE_RUNNING` | "The RFP is recalculating. Try again in a moment." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Analyst can be at most 120 characters." |

## Security and audit
- Signed-in session; every path is scoped to the RFP. Files go through `Storage` and the server after the session check, never public (W §18.2).
- Audited: `gate_passed`, `gate_failed`, each field change (old and new value), `approve`, `reopen`, out-of-date marks (`status_change`), every status change, downloads (`export` with the kind).
- Never logged: field values, fee, file contents.

## Scale and performance
- Snapshot payload typically 200 KB to 2 MB. Proceed under 1 s (excluding the job); TG sheet render under 3 s for 10 sheets and 100 lines; `GET /output` p95 under 400 ms.

## Observability
- Logs: `proceed.gate` (rfp_id, passed, blocker_code), `snapshot.frozen` (rfp_id, snapshot_id, sha256, bytes), `generation.attempt` (job_id, attempt, step, outcome, error_code), `output.approved`, `output.reopened` (rfp_id, revision_no), `output.out_of_date_shown` (rfp_id, reason code).
- Metrics: `generation_duration_ms{step}`, `generation_failures_total{error_code}`, `gate_failures_total{code}`, `approvals_total`, `reopens_total`.

## Tests
**Unit:** snapshot canonical JSON and hash stable; sheet naming; header cell map; parking columns filled, one for Dubai and three for Abu Dhabi (W14); Abu Dhabi level label; approval checks combined; status transitions (`flags_to_review` → `generate_proposal` → `approval_required` → `approved`, reopen to `flags_to_review`).
**Integration:** gate failure changes nothing; Proceed with one open flag (any kind) is refused and the refusal names it; proceed freezes and locks; snapshot never updated (attempt raises); generation with a failing fake storage → 3 attempts → `generation.status` `failed` with the error, status still `generate_proposal`, no download; retry succeeds on the same snapshot; fields PATCH then approve renders the final files with the fields; downloads refused before approval; reopen → R1, old outputs out of date, snapshot kept; an open `recalc` item (as B18 writes it) gives `outOfDate` and refuses approval, and an approved RFP is never affected; the generated TG sheet, recalculated by LibreOffice with the template formulas in a test copy, equals the snapshot exactly for invented Dubai and Abu Dhabi cases from workbook rates.

**Acceptance:**
| AC | Test |
|---|---|
| AC-OP-01 | `test_ac_op_01_gate_failure_returns_blocker_nothing_generated` |
| AC-OP-02 | `test_ac_op_02_snapshot_immutable_three_failures_no_download` |
| AC-OP-06 | `test_ac_op_06_kept_assumption_sets_clause_professional_figure_does_not` |
| AC-OP-07 | `test_ac_op_07_approve_refused_until_fields_and_proposal` |
| AC-OP-08 | `test_ac_op_08_stale_approve_refused_reopen_creates_r1` |
| AC-OP-10 | `test_ac_op_10_actions_recorded_fee_never_computed` |
| AC-TG-04 | `test_ac_tg_04_output_only_after_review_gate` |

**Fixtures:** the B13a "Example Tower" RFP after review; an invented Abu Dhabi two-plot RFP; a template built by the seed command from a small invented workbook with the same layout; a fake proposal row (until B22).

## Out of scope
Proposal generation and AI editing (B22). Template editing and placeholder checks (B20). Audit export (B21b). Rate publish and the recalc marks (B18, B19, B20). A Generating screen (FRD 1.1 has none).

## Done
- [ ] README §7 checklist
- [ ] TG sheet values equal the workbook formulas for the test cases (exact)
- [ ] No example client data left in the seeded templates (test)
- [ ] README §2 note updated: B15 seeds the TG sheet and cover email templates, B14 the email templates
