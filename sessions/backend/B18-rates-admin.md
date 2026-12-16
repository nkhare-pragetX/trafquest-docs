# B18 Admin: rates draft, publish, import, lock

**Branch:** `feature/be-b18-rates-admin` · **Depends on:** B04, B06b · **Status:** see [README](README.md) §2

## Goal
Let any signed-in user change rates without code: edit classes in a draft per manual, add classes, import a revised workbook into the draft, review the differences and the open RFPs they affect, and publish the next rate-table version. While any RFP is processing, every rate write is refused with `RATES_LOCKED` (FQ4), checked by the server inside the transaction.

## FRD IDs and workflow sections
- FR-AD-01, FR-AD-02, FR-AD-03, FR-AD-04, FR-AD-07, FR-AD-08, FR-AD-09.
- FRD 1.1 FR-AD-01 and A1: a rate-variant selector for the five Abu Dhabi variants; the Dubai manual has none.
- AC-AD-01, AC-AD-02, AC-AD-03, AC-AD-04, AC-AD-07, AC-AD-08, AC-AD-09, AC-AD-10 (variant-selector half; the plot-number test half is B19). NFR-09.
- W §15.5, §16 (three rules), §16.1, §16.2. README §5: FQ4, FQ13.

## Depends on
| Session | Uses |
|---|---|
| B04 | `read_workbook`, `write_rate_version`, the variable list, the zone parser, seeded versions |
| B06b | `background_job` runner for the import parse (`kind rate_import_parse`); the "processing" job kinds; takes the shared rates lock when it enqueues them (see Rules 7) |
| B06a | `Storage` and `stored_file` for the uploaded workbook; XLSX type and size checks |
| B03 | Session user, `audit.record(...)` |
| B02b | `review_item` (recalc marks), `calculation`, `land_use_line` (affected RFPs) |

## Inputs and outputs
- **Input:** class edits, new classes, an uploaded XLSX, accept/reject decisions, a publish request.
- **Output:** one draft `rate_table_version` per manual, `rate_import` and `rate_import_change` rows, a new published version, `review_item` recalc marks on affected open RFPs, audit entries.

## Rules
1. **One draft per manual** (FR-AD-03; `ix_rate_table_version_manual_id`). The first write creates it: `version_no = max(version_no) + 1`, `status draft`, `source editor` (or `workbook_import` when created by an import), `based_on_version_id` = the published version, and a copy of every `coefficient`, `coefficient_rate` and `coefficient_parking_rate` row (`INSERT … SELECT`). Every draft write sends `baseVersion` = draft `lock_version` (`null` when no draft exists yet) and increments it.
2. **Class edit** (FR-AD-01, W §16.1). Editable: name, variable, factor, factor reason, `appliesToZones` (Abu Dhabi only, values of `rate_zone`), parking rates, weekday and weekend rate and In share for am, lt, pm, phg. The class code is fixed.
   - `out_share` is always written as `1 − in_share` (AC-AD-01). The request has no Out field.
   - **Rate-variant selector** (FRD 1.1 FR-AD-01, AC-AD-10). The class tree of the Abu Dhabi manual returns `rateVariants`, the five variants in this order: `abu_dhabi_city_cbd` "Abu Dhabi CBD", `abu_dhabi_city_non_cbd` "Abu Dhabi non-CBD", `al_ain_city_cbd` "Al Ain CBD", `al_ain_city_non_cbd` "Al Ain non-CBD (also used for Ras Al Khaimah)", `others` "Al Dhafra". `?variant={code}` limits the tree to the classes whose `appliesToZones` holds that variant (a class with no zones applies to all). A manual with `uses_rate_zones = false` (Dubai) returns `rateVariants: []` and refuses `?variant=` with 422. A variant is a `rate_zone` value, not a new table.
   - Rate ≥ 0; In between 0 and 1, else 422 (DB checks agree).
   - Picking a variable sets the factor to its default. A factor that differs from the variable default needs `factorReason` (DB check `ck_coefficient_override_needs_reason`); changing the factor from its published value also needs one (W §16.1).
3. **Add class** (FR-AD-02, W §16.1). Group and category are picked or added (number and name). The code must match `^[0-9]{3}(-[A-Z][0-9]?)?$` and be unused in the draft, else 422 "Class code {code} already exists in this manual.". A code whose base number does not start with the category's first two digits is added with the warning `CODE_OUT_OF_RANGE` ("Code {code} is outside category {category} (codes usually start with {prefix}). Check before adding."). The `rate_class` row is reused if a discarded draft left one for that code. The new coefficient has 8 empty rate rows and empty parking rows.
4. **Diff** (FR-AD-03, FQ13). Compare draft rows with `based_on_version_id`, value by value. Field labels follow S10b ("Name", "Variable", "Conversion factor", "Weekday AM peak hour rate", "Weekend PM peak hour In", parking labels, "New class").
   - `incomplete`: non-reserved classes with any null rate or In (W §16.1 step 5).
   - `affectedRfps`: open RFPs (status not `approved` or `closed`) with `rate_table_version_id` = the published version and a `working` calculation line or a `land_use_line` on a changed class. Count and list (FQ13).
5. **Publish** (FR-AD-03, AC-AD-03, W §15.5). In one transaction:
   1. Rates lock (Rule 7), then `baseVersion` check.
   2. Blocked with 422 while `incomplete` is not empty or any In is outside 0–1 (FQ13). The message names the class codes.
   3. A draft with no changed value is refused (422 "The draft has no changes.").
   4. Published → `superseded`; draft → `published`, `published_at`, `published_by`, `change_note`.
   5. For each affected open RFP: a `review_item` with `kind recalc`, `reason rate_publish`, `status open`, naming the new version. Nothing is recalculated here; B13b offers and runs it, and B15 treats an open recalc mark as "outputs out of date".
   6. Approved (`approved`) and closed RFPs are not touched and keep their `rate_table_version_id` (FR-AD-07, AC-AD-07).
6. **Discard** (S10a). Deletes the draft's child rows and sets `status discarded`, `discarded_at`. The version number is not reused, so published numbers can skip one.
7. **Lock** (FQ4, FR-AD-09, W §16.1). "Processing" = a `background_job` of kind `extraction`, `generation` or the recalculation kind B06b defines, with status `queued`, `running` or `retrying`. This is a queued or running job, not an RFP status; an RFP at `processing` always has such a job, and one at `processing_failed` has none, so it does not lock.
   - Every rate write (class edit, add, discard, import accept, publish) first takes `pg_advisory_xact_lock(RATES_LOCK_KEY)` and then checks that query. A hit raises 423 `RATES_LOCKED`.
   - B06b takes `pg_advisory_xact_lock_shared(RATES_LOCK_KEY)` in the transaction that enqueues a processing job, so a job cannot start between the check and the commit. `app/services/rates/lock.py` exports the key and `assert_unlocked(session)`.
   - Upload and parse of an import are allowed while locked (read-only on rates); accepting is not.
8. **Import** (FR-AD-04, W §16.2). Upload → `stored_file` + `rate_import` (`purpose revision_import`, `status parsing`) → parse job:
   - `read_workbook` (B04). Any error → `status rejected`, `issues` saved, no differences.
   - The workbook layout must match the manual (one parking column for Dubai, three for Abu Dhabi), else an error on row 2.
   - Compare with the **published** version → one `rate_import_change` per value: `added` (class not published), `changed`, `removed` (published class missing from the workbook). `field_path` uses `day_type.period.field`, `name`, `factor`, `variable`, `zones`, `parking.<code>`.
   - Accept: listed IDs `accepted`, all other pending ones `rejected` (`decided_by`, `decided_at`). Accepted values are written into the draft (created if needed), Out as 1 − In; the import becomes `applied`. Rejected values change nothing (AC-AD-04).
   - `removed` differences cannot be accepted (422); the FRD has no class retirement.
   - A factor accepted from a workbook that differs from the variable default takes the reason "Imported from {file name}".

## Data
**Reads:** `manual`, `manual_parking_type`, `rate_variable`, `rate_class`, `rfp`, `calculation`, `calculation_line`, `land_use_line`, `background_job`.
**Writes:** `rate_table_version`, `rate_class`, `coefficient`, `coefficient_rate`, `coefficient_parking_rate`, `rate_import`, `rate_import_change`, `stored_file` (through B06a), `review_item`, `audit_entry`.

Indexes used: `ix_rate_table_version_manual_id` (one draft), `ix_rate_table_version_manual_id_published`, `ix_coefficient_rate_table_version_id_group_no_category_no` (tree), `ix_coefficient_class_name` (trigram search `q`), `uq_rate_class_manual_id_class_code`, `ix_rfp_rate_table_version_id` (affected RFPs, partial on open statuses), `ix_land_use_line_rate_class_id`, `ix_calculation_rate_table_version_id`, `ix_rate_import_manual_id_created_at`, `ix_rate_import_change_rate_import_id_decision`, `ix_background_job_kind` (lock check, partial on active statuses).

**Migration:** none. **Seed:** none.

## API
All under `/api/v1`, signed-in session required. `{code}` is the class code text (`115-A`).

| Method and path | Request | Response | Status |
|---|---|---|---|
| GET `/manuals` | none | `{ items: [{ id, code, name, authorityCode, status, usesRateZones, publishedVersion: { id, versionNo, publishedAt }, draft: { id, versionNo, lockVersion, changeCount } \| null, parkingTypes: [{ id, code, label }], ratesLocked }], total, page: 1, pageSize }` (all manuals, no paging needed) | 200 |
| GET `/manuals/{id}/classes?version=published\|draft\|{n}&q=&variant=` | none | `{ version: { id, versionNo, status }, rateVariants: [{ code, label }], variant, groups: [{ groupNo, groupName, categories: [{ categoryNo, categoryName, classes: [{ code, name, edited, isNew, reserved, supersededBy, complete }] }] }] }` | 200, 404, 422 (`variant` on a manual without variants, or unknown) |
| GET `/manuals/{id}/classes/{code}?version=` | none | `{ code, name, description, groupNo, groupName, categoryNo, categoryName, variable: { id, code, label, quantityUnit, defaultFactor }, factor, factorReason, appliesToZones, bedroomsMin, bedroomsMax, reserved, supersededBy, parking: [{ parkingTypeId, code, label, rate }], rates: { weekday: { am: { rate, in, out }, lt, pm, phg }, weekend: {…} }, edited, isNew, draftLockVersion }` | 200, 404 |
| GET `/manuals/{id}/variables` | none | `{ items: [{ id, code, label, quantityUnit, defaultFactor }] }` | 200 |
| GET `/manuals/{id}/groups` | none | `{ groups: [{ groupNo, groupName, categories: [{ categoryNo, categoryName, codePrefix }] }] }` (draft if present, else published) | 200 |
| PUT `/manuals/{id}/draft/classes/{code}` | `{ name?, variableId?, factor?, factorReason?, appliesToZones?, parking?: [{ parkingTypeId, rate }], rates?: { weekday?: { am?: { rate?, in? }, … }, weekend?: … }, baseVersion }` | `{ class: <detail>, draft: { id, versionNo, lockVersion, changeCount } }` | 200, 404, 409 `VERSION_CONFLICT`, 422, 423 |
| POST `/manuals/{id}/draft/classes` | `{ group: { no, name? }, category: { no, name? }, code, name, variableId, baseVersion }` (name only for a new group or category) | `{ class, draft, warnings: [{ code: 'CODE_OUT_OF_RANGE', message }] }` | 201, 409, 422, 423 |
| DELETE `/manuals/{id}/draft?baseVersion=` | none | none | 204, 404, 409, 423 |
| GET `/manuals/{id}/draft/diff` | none | `{ draft: { id, versionNo, lockVersion }, publishedVersionNo, changes: [{ classCode, field, fieldLabel, published, draft }], incomplete: [{ classCode, missing: ['weekday.am.rate', …] }], invalidShares: [{ classCode, field, value }], canPublish, blockReasons: [string], affectedRfps: { count, items: [{ id, reference, developmentName, status }] } }` | 200, 404 (no draft) |
| POST `/manuals/{id}/draft/publish` | `{ baseVersion, changeNote? }` | `{ version: { id, versionNo, publishedAt }, markedRfpCount }` | 200, 409, 422, 423 |
| POST `/manuals/{id}/draft/import` | multipart `file` (XLSX) | `{ importId, jobId, fileName, status: 'parsing' }` + `Location: /api/v1/manuals/{id}/draft/import/{importId}` | 202, 413, 415 |
| GET `/manuals/{id}/draft/import/{importId}` (**new**) | none | `{ importId, fileName, status, issues: [{ sheet, row, column, severity, message }], differences: [{ id, classCode, changeType, field, fieldLabel, published, inWorkbook, decision }] }` | 200, 404 |
| POST `/manuals/{id}/draft/import/{importId}` | `{ accepted: [differenceId], baseVersion }` | `{ acceptedCount, draft: { id, versionNo, lockVersion, changeCount } }` | 200, 409, 422 (not parsed, or a `removed` row), 423 |

- `affectedRfps.items` is capped at 200 rows; `count` is exact.
- **Frontend:**
  - S10a: GET `/manuals`, `/classes`, `/classes/{code}`, `/variables`, PUT draft class, DELETE draft. Matches, with three differences: the Abu Dhabi "Rate variant" selector reads `rateVariants` from the class tree and sends `?variant=` (not shown when `rateVariants` is empty, as for Dubai), while a class's own variants stay `appliesToZones` (a list of zones) in the editor; DELETE sends `baseVersion` as a query parameter; the first edit sends `baseVersion: null`.
  - S10b: GET `/groups`, POST draft class, diff, publish, import. Differences: import returns 202 and the screen polls the new GET for `differences`; accept sends `baseVersion`; the publish toast must say "marked for recalculation", not "recalculated".
  - C03c: GET `/manuals` for the scope list (uses `id`, `code`, `name`). Matches.

## Background jobs
**Import parse.**
- Trigger: POST import.
- Kind: `rate_import_parse`. Idempotency key: `rate_import_parse:{importId}`.
- Retries: 3, with growing waits. Steps in `current_step` and `progress`: `read_workbook`, `check`, `compare`.
- A workbook with errors is a successful job with import status `rejected`. A crash after 3 attempts sets the job to `failed` and the import to `rejected` with the issue "The workbook could not be read. Upload it again." The user uploads again.

## Errors
| Class | HTTP | Code | Message |
|---|---|---|---|
| `RatesLocked` | 423 | `RATES_LOCKED` | Rate change is blocked till the current process is completed |
| `VersionConflict` | 409 | `VERSION_CONFLICT` | Someone else changed this draft. The latest version is shown. |
| `ClassCodeTaken` | 422 | `VALIDATION_ERROR` | Class code {code} already exists in this manual. |
| `FactorReasonRequired` | 422 | `VALIDATION_ERROR` | Enter a reason for a non-standard factor. |
| `InShareOutOfRange` | 422 | `VALIDATION_ERROR` | In must be between 0 and 1. |
| `UnknownVariant` | 422 | `VALIDATION_ERROR` | This manual has no rate variant {code}. |
| `DraftIncomplete` | 422 | `VALIDATION_ERROR` | New class {codes} still has empty rates. Fill every period on Weekday and Weekend, then publish. (or "In share outside 0 to 1 in class {codes}.") |
| `DraftEmpty` | 422 | `VALIDATION_ERROR` | The draft has no changes. |
| `ImportNotReady` | 422 | `VALIDATION_ERROR` | The workbook is still being read, or it was rejected. |
| `RemovedNotAccepted` | 422 | `VALIDATION_ERROR` | A class missing from the workbook cannot be removed here. |
| B06a `FileTypeRejected` / `FileTooLarge` | 415 / 413 | `FILE_TYPE_REJECTED` / `FILE_TOO_LARGE` | B06a texts |
| `NotFound` | 404 | `NOT_FOUND` | Manual, class or import not found. |

## Security and audit
- Signed-in session on every route; no roles (W §2 decision 10).
- Every draft write: `audit.record` per changed value (`entity_table` coefficient / coefficient_rate / coefficient_parking_rate, `field_key`, old and new value, `reason` = factor reason), user and time (AC-AD-08). Add class, discard, import upload, each accept/reject batch and publish (`action publish`, version numbers, `markedRfpCount`) are audited.
- Uploaded workbooks go only through `Storage`; Office files are opened by `openpyxl` read-only, without macros (W §18.2).
- Logs never contain the workbook contents or RFP references.

## Scale and performance
- Two to a few manuals; about 160 classes and 1,300 rate rows each. Draft creation copies them in three `INSERT … SELECT` statements (< 200 ms).
- Diff: one join of draft and base rows per table. Affected RFPs: tens.
- Import parse < 5 s.

## Observability
- Logs: `rates.draft.saved` {manual_code, class_code, fields}, `rates.published` {manual_code, version_no, changed_values, marked_rfps}, `rates.locked` {manual_code, action, active_jobs}, `rates.import.parsed` {import_id, status, differences, errors}.
- Metrics: `rates_publish_total`, `rates_locked_total{action}`, `rates_import_duration_ms`.
- The import job logs its `background_job` ID and the request ID of the upload.

## Tests
- **Unit:** Out = 1 − In on save; factor reason rules; out-of-range warning (117 under 110 is in range; 921 under 910 warns); diff field labels; incomplete and invalid-share detection; import compare (added, changed, removed) on invented workbooks.
- **Integration:**
  - First edit creates a draft copy; two editors → second gets 409.
  - Publish supersedes, increments, marks only open RFPs on changed classes; an `approved` RFP keeps its version.
  - `?variant=al_ain_city_non_cbd` returns only classes for that zone and classes with no zones.
  - **Lock race:** a processing job inserted in a parallel transaction (holding the shared lock) makes publish wait, then return 423.
  - An import with errors is rejected and writes nothing to the draft.
- **Acceptance:**
| AC | Test |
|---|---|
| AC-AD-01 | `test_ac_ad_01_search_out_equals_one_minus_in_factor_reason` |
| AC-AD-02 | `test_ac_ad_02_duplicate_refused_out_of_range_warns_empty_rates` |
| AC-AD-03 | `test_ac_ad_03_publish_blocked_then_increments_and_marks` |
| AC-AD-04 | `test_ac_ad_04_only_accepted_differences_enter_draft` |
| AC-AD-07 | `test_ac_ad_07_approved_rfp_keeps_version_open_rfps_marked` |
| AC-AD-08 | `test_ac_ad_08_save_and_publish_audited_with_user` |
| AC-AD-09 | `test_ac_ad_09_rates_locked_while_processing` |
| AC-AD-10 | `test_ac_ad_10_variant_selector_five_abu_dhabi_none_for_dubai`: the Abu Dhabi class tree gives the five variants in order; the Dubai tree gives `rateVariants: []` (variant-selector half; B19 tests the plot-number half) |
- **Fixtures:** invented workbooks (`tests/fixtures/workbooks.py`, from B04) with one changed rate, one new class and one bad header; invented RFPs with calculations on given classes; a fake running `background_job`.

## Out of scope
Onboarding a new manual (B19); recalculating marked RFPs (B13b); output out-of-date display (B15); class retirement (not in the FRD).

## Done
- [ ] README §7 checklist
- [ ] §6 and S10b API updated for the new GET import endpoint and the 202 import
- [ ] Lock is taken inside the transaction; race test passes; B06b takes the shared lock
- [ ] Publish never touches approved or closed RFPs
