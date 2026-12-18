# B19 Admin: onboarding, location exceptions, dictionary

**Branch:** `feature/be-b19-onboarding-dictionary` · **Depends on:** B16, B18 · **Status:** see [README](README.md) §2

## Goal
Let any signed-in user onboard a same-method emirate from a workbook, maintain location exceptions and the Abu Dhabi CBD sector list (with a plot-number test), and maintain the land-use dictionary per manual. Every save makes a new version row, warns on overlaps, is blocked by a clash with an active taught rule (`RULE_CONFLICT`), and marks the open RFPs it affects for recalculation.

## FRD IDs and workflow sections
- FR-AD-05, FR-AD-06, FR-AD-07, FR-AD-08; FR-JD-02, FR-JD-04, FR-JD-06 (the "change reference data" resolution); FR-EX-04 (wording mapped through the dictionary).
- FRD 1.1 FR-AD-06 and A1 (final CBD sector list edited in Admin beside the location exceptions, with a plot-number test; W13 answered); FRD 1.1 FR-JD-03 (sector = plot-number prefix); FRD 1.1 FR-JD-05 (onboarding recalculates the RFPs flagged `no_default_manual`).
- AC-AD-05, AC-AD-06, AC-AD-08, AC-AD-10 (plot-number test half; the variant-selector half is B18). NFR-09.
- W §8.1, §16 (three rules), §16.3, §16.4. README §5: W1, W2, W13 (answered), FQ13.

## Depends on
| Session | Uses |
|---|---|
| B04 | `read_workbook` (onboarding check), `write_rate_version`, `resolve_location` (test box), the sector reading of `resolve_zone` (plot-number test), the seeded exceptions and CBD list |
| B18 | Draft/publish model and the import parse job pattern (`rate_import`, `rate_import_parse`) |
| B16 | `GET /rules?affects=` for the read-only lists; conflict service `rules.conflicts_for_location(keyword_normalized, emirate_code)` and `rules.conflicts_for_wording(manual_id, wording_normalized, class_code \| None)` returning active rules `{ ruleId, ruleVersion, ruleText }` |
| B06b | Job runner; `pipeline.start_recalculation(rfp_id, from_step='step_1', reason)` for the flagged RFPs recalculated at go-live |
| B06a | `Storage`, XLSX checks |
| B03 | Session user, `audit.record(...)` |

## Inputs and outputs
- **Input:** onboarding answers and two XLSX files; exception, CBD and dictionary edits.
- **Output:** `emirate_onboarding`, a new `manual` with its published version and study-level scheme, versioned `location_exception` and `land_use_alias` rows, `review_item` recalc marks, audit entries.

## Rules

### Onboarding (FR-AD-05, W §16.3)
1. Pick an emirate with `is_live = false`. One open onboarding per emirate (`ix_emirate_onboarding_emirate_id`); starting again returns the open one.
2. `methodMatches = false` → row saved with `status change_request`, nothing else (FR-AD-05; `ck_emirate_onboarding_method_or_request`). The screen shows the change-request text.
3. `methodMatches = true` → `status draft`, `same_method_as_manual_id` (default `dubai_rta`), `authority_name` (default "{emirate name} authority").
4. Upload `kind=workbook` and `kind=levels` (XLSX, B06a limits). Each new upload replaces the previous file of that kind and resets the status to `draft`.
5. **Check** (job). Runs `read_workbook` on the workbook in import mode (fixed variable list; layout Dubai or AD, R1 of B04) and reads the levels file:
   - Levels file: first sheet, header row 1 `Level | From | To`, one row per band, `From` included, `To` excluded, `To` blank only on the last row, bands contiguous and ascending. Our format (BQ13).
   - All issues `{ sheet, row, column, severity, message }` go to `rate_import.issues` (`purpose onboarding`). Any error → `workbook_rejected`, nothing created (AC-AD-05). No error → `workbook_valid` with a summary (classes, rate cells, levels).
6. **Go live** (only from `workbook_valid`), one transaction:
   - `manual` (`code` = emirate code, name "{Emirate} ({authority})", `method_code` of the same-method manual, `uses_rate_zones` true only if a class name carries zone words, `status live`), its `manual_parking_type` rows from the parking headers;
   - `rate_table_version` 1, `source onboarding`, `published`, `source_file_id`, through `write_rate_version`;
   - `study_level_scheme` (`code` = emirate code) with version 1 `published` and its bands;
   - `emirate.default_manual_id`, `study_level_scheme_id`, `authority_name`, `is_live`, `went_live_at`; onboarding `live`, `resulting_manual_id`, `went_live_by`, `released_rfp_count`.
7. After commit, each RFP with `emirate_id` = this emirate and an open blocking `review_item` `missing_input` / `no_default_manual` (status `flags_to_review`) is recalculated from Step 1 by B06b, with no code change (FRD 1.1 FR-JD-05, AC-AD-05). The count is returned as `releasedRfpCount`.

### Location exceptions (FR-AD-06, FR-JD-04, W §16.4)
1. Rows are versioned: an edit closes the current row (`valid_to = now()`) and inserts the next `version_no` with the same `entry_key` and `lock_version + 1`. Turning one off is a new version with `status retired`.
2. Create: `kind emirate_override`, `match_type area_name` unless given, `match_value_normalized` as in B04 R6. Same normalised keyword already active → 422. `business_code` from sequence `location_exception_code_seq` (`LE-013` onward).
3. **Overlap warning** (W §16.4): another active entry whose keyword equals, contains or is contained (whole words) in the new one. The save goes through; the response lists the overlaps.
4. **Taught-rule conflict** (FR-AD-06, FQ13): B16 returns an active location rule for the same keyword with a different emirate → 409 `RULE_CONFLICT`, nothing saved, `details` name the rule. Also checked when an entry is turned back on.
5. **Test box**: B04 `resolve_location` on the text alone. Result `exception` (emirate override), `cbd` (any rate-zone list match, with its zone) or `none`. Taught rules are not included; the screen lists them separately.
6. **Marks** (W §16.4, S12): open RFPs (status not `approved`, `closed`) whose `rfp.location_text`, normalised, contains the old or new keyword get `review_item` `kind recalc`, `reason location_exception_change`.

### CBD list (W13 answered by FRD 1.1 A1, FQ7, W §2 decision 5)
1. The list is the `kind rate_zone` rows of the Abu Dhabi manual: the final CBD sector list (rule book Step 1 table, ITC Circular 2024-TIS-0078, FRD 1.1 FR-JD-03). A sector is a row with `match_type sector_code` and the sector as keyword. B04 seeds the W §8.1 area rows, which stay valid entries. The S12 editor is a required screen, beside the location exceptions.
2. `version` of the list = the count of all its rows, current and history. Every change inserts at least one row, so the number only goes up.
3. PUT replaces the whole list under `pg_advisory_xact_lock(CBD_LOCK_KEY)`: new keywords are inserted, changed zone or note make a new version, missing ones get a retired version. Same checks as exceptions (duplicates 422, taught-rule conflict 409), same marks.
4. `is_provisional` stays on Al Ain (W1) unless the user clears it.
5. **Plot-number test** (FRD 1.1 FR-AD-06, A1, AC-AD-10): `POST /cbd-sectors/test { plotNumber }` reads the sector as the prefix of the plot number with B04's sector reading (the same code `resolve_zone` uses), then looks for an active `sector_code` row of the list. Found with a CBD zone → `isCbd: true`; not on the list → `isCbd: false` (non-CBD). A sector that cannot be read returns `{ sector: null, isCbd: null, readable: false }`: no guess. Nothing is saved or audited.

### Dictionary (FR-AD-06, FR-EX-04, W §16.4)
1. Entries belong to one manual. The same wording may map to different classes in different manuals. One active entry per manual and normalised wording (`ix_land_use_alias_manual_id_wording_normalized`).
2. `kind wording` needs `classCode`. The code must exist in the manual's published version, not reserved, not superseded (Dubai 711–713, 311). The base code (`115`) or a variant (`115-A`) is allowed. `kind exclusion` has no class (residents-only gyms, pools, lobbies, W §8.3).
3. Edit and retire with `PATCH` (FQ13) make a new version, as for exceptions. `business_code` comes from sequence `land_use_alias_code_seq`, which starts after the highest code B12b's starter seed used. Seeded entries are ordinary entries here: listed, edited, retired and versioned the same way.
4. **Conflict**: B16 returns an active wording rule for the same manual and wording with another class (or exclusion) → 409 `RULE_CONFLICT` (AC-AD-06).
5. **Marks**: open RFPs of that manual with a `land_use_line` whose `set_by_alias_id` is a version of this entry, or whose normalised `rfp_wording` equals the wording, get `reason dictionary_change`.

## Data
**Reads:** `emirate`, `manual`, `rfp`, `land_use_line`, `rate_class`, `coefficient`, `review_item`.
**Writes:** `emirate_onboarding`, `rate_import`, `manual`, `manual_parking_type`, `rate_table_version` and children, `study_level_scheme`, `_version`, `study_level_band`, `emirate`, `location_exception`, `land_use_alias`, `review_item`, `stored_file`, `audit_entry`.

**Already in the schema (B02a, Done; do not create again).** These exist from B02a's `0001_schema_core`:
- the enum `alias_kind` (`wording`, `exclusion`) and `land_use_alias.kind` (`NOT NULL DEFAULT 'wording'`);
- nullable `land_use_alias.rate_class_id`, with check `ck_land_use_alias_class_for_wording` (`kind <> 'wording' OR rate_class_id IS NOT NULL`);
- index `ix_land_use_alias_manual_id_kind` on `(manual_id, kind)`;
- `emirate_onboarding.workbook_file_id`, `levels_file_id` and `rate_import_id`, with their FKs.

Check the live schema before writing the migration. Anything above that is somehow missing is added with `IF NOT EXISTS`, never created twice. B02a's check lets an `exclusion` entry carry a class; rule 2 (no class on an exclusion) is enforced in the service and tested, with no second check.

**Migration `b19_admin_reference`:**
| Change | Detail |
|---|---|
| sequences | `location_exception_code_seq`, `land_use_alias_code_seq`, started after the highest seeded code (B04 exceptions, B12b dictionary) |

Downgrade drops the two sequences.

Other filter indexes: `ix_location_exception_manual_id_status` (`manualId`, `status`), `ix_location_exception_match_value_normalized_p` (trigram `q`), `ix_land_use_alias_wording_normalized` (trigram `q`), `ix_land_use_line_rate_class_id` and the `set_by_alias_id` join for dictionary marks (open RFPs are few). **Seed:** none here. B04 seeds the location exceptions and CBD list; B12b seeds the starter dictionary (`seed/dictionary/land_use_aliases.csv`, `DI-001` onward), so `land_use_alias_code_seq` starts after the highest seeded code.

## API
All under `/api/v1`, signed-in session required. Lists use `page`, `pageSize` and return `{ items, total, page, pageSize }`.

| Method and path | Request | Response | Status |
|---|---|---|---|
| GET `/manuals/onboarding/emirates` | none | `{ items: [{ id, code, name, onboarding: { id, status } \| null }] }` | 200 |
| POST `/manuals/onboarding` | `{ emirateId, methodMatches, sameMethodAsManualId?, authorityName? }` | `{ id, status }` | 201 (200 when an open one exists), 422 (emirate live) |
| GET `/manuals/onboarding/{id}` (**new**) | none | `{ id, emirate: { id, code, name }, status, files: { workbook: { name } \| null, levels: … }, check: { status: 'idle'\|'running'\|'valid'\|'rejected', errors: [{ sheet, row, column, message }], warnings, summary: { classes, rateCells, levels } }, manualId, releasedRfpCount }` | 200, 404 |
| POST `/manuals/onboarding/{id}/files` | multipart `kind=workbook\|levels`, `file` | `{ kind, fileName }` | 201, 409 `WRONG_STATUS`, 413, 415 |
| POST `/manuals/onboarding/{id}/check` | none | `{ jobId }` + `Location` of the GET | 202, 422 (a file missing: "Upload both files first.") |
| POST `/manuals/onboarding/{id}/go-live` | none | `{ manual: { id, code, name }, versionNo: 1, releasedRfpCount }` | 200, 409 `WRONG_STATUS` |
| GET `/location-exceptions?status=active\|all&manualId=&q=` | none | items `{ id, entryKey, businessCode, keyword, matchType, emirate: { code, name }, active, note, versionNo, lockVersion, updatedAt, updatedBy }` (kind `emirate_override` only) | 200 |
| POST `/location-exceptions` | `{ keyword, emirate, matchType?, note? }` (`emirate` = `emirate_code`) | `{ item, overlaps: [{ id, keyword, emirate }] }` | 201, 409 `RULE_CONFLICT`, 422 |
| PATCH `/location-exceptions/{id}` | `{ active?, keyword?, emirate?, note?, baseVersion }` | `{ item, overlaps }` | 200, 404, 409 `VERSION_CONFLICT` / `RULE_CONFLICT`, 422 |
| POST `/location-exceptions/test` | `{ location }` | `{ kind: 'exception'\|'cbd'\|'none', keyword?, emirate?, zone?, provisional? }` | 200 |
| GET `/cbd-sectors` | none | `{ manualId, version, items: [{ id, keyword, matchType, zone, provisional, note }] }` | 200 |
| PUT `/cbd-sectors` | `{ items: [{ id?, keyword, zone, matchType?, provisional?, note? }], baseVersion }` | same as GET | 200, 409, 422 |
| POST `/cbd-sectors/test` | `{ plotNumber }` (1 to 100 characters) | `{ sector, isCbd, readable }` | 200, 422 |
| GET `/dictionary?manualId=&kind=&status=&q=` | none | items `{ id, entryKey, businessCode, manualId, wording, kind, classCode, className, note, active, versionNo, lockVersion, updatedAt }` | 200 |
| POST `/dictionary` | `{ manualId, wording, kind, classCode?, note? }` | item | 201, 409 `RULE_CONFLICT`, 422 |
| PATCH `/dictionary/{id}` | `{ wording?, kind?, classCode?, note?, active?, baseVersion }` | item | 200, 404, 409, 422 |

`RULE_CONFLICT` `details`: `[{ ruleId, ruleVersion, ruleText }]`. Read-only taught rules: S12 and S13 call B16 `GET /rules?affects=location|wording_to_class&status=active`.

**Frontend:**
- S11: shapes differ. POST `/manuals/onboarding` needs `methodMatches` (also for "No", which saves a change request); check returns 202 and the screen polls the new GET; files and go-live match.
- S12: list, PATCH, test and create match, with additions (`overlaps` is a list; test adds `zone`, drops `sector`; PATCH sends `baseVersion`). CBD: the editor is required (W13 answered). Items are sectors (`matchType sector_code`) or areas, each with a zone, and there is no `examples` block; PUT sends `{ items, baseVersion }`, not `{ sectors }`. The plot-number test sends `{ plotNumber }` and shows `sector` and `isCbd`, or "sector not readable" when `readable` is false.
- S13: add a manual select and send `manualId` (DB: wording maps per manual, W §16.4); `kind` values `wording` / `exclusion` match; 409 `details` carry `ruleId`, `ruleVersion` and `ruleText`. Edit and retire (`PATCH`) have no screen (§6 gap).

## Background jobs
**Onboarding check.** Trigger: POST check. Kind `rate_import_parse`, idempotency key `onboarding_check:{onboardingId}:{workbookFileId}:{levelsFileId}`. Retries 3 with growing waits. Steps: `read_workbook`, `read_levels`, `check`. Schema errors are a successful job with status `workbook_rejected`. A crash after 3 attempts fails the job and keeps the status `draft`; the user presses Check again.

**Go-live recalculations** are B06b pipeline jobs, one per RFP flagged `no_default_manual` for the emirate, with B06b's idempotency key.

## Errors
| Class | HTTP | Code | Message |
|---|---|---|---|
| `RuleConflict` | 409 | `RULE_CONFLICT` | Save blocked: this conflicts with active rule {ruleId} ({ruleText}). Resolve it in Rules. |
| `VersionConflict` | 409 | `VERSION_CONFLICT` | Someone else changed this entry. The latest version is shown. |
| `WrongStatus` | 409 | `WRONG_STATUS` | This onboarding is not ready for that step. |
| `EmirateAlreadyLive` | 422 | `VALIDATION_ERROR` | This emirate is already live. |
| `FilesMissing` | 422 | `VALIDATION_ERROR` | Upload both files first. |
| `DuplicateKeyword` | 422 | `VALIDATION_ERROR` | "{keyword}" is already in the list. |
| `UnknownClass` | 422 | `VALIDATION_ERROR` | Class {code} is not in the {manual} rates. |
| `ClassRequired` | 422 | `VALIDATION_ERROR` | Enter the wording and class. |
| `PlotNumberRequired` | 422 | `VALIDATION_ERROR` | Enter a plot number to test. |
| `NotFound` | 404 | `NOT_FOUND` | Not found. |

## Security and audit
- Signed-in session on every route; no roles.
- `audit.record` for every create, version, retire, CBD save (one entry per changed row), onboarding step, upload, check result and go-live, with user and time (AC-AD-08). Each RFP recalculated at go-live gets an audit entry `status_change` with reason "Emirate {code} went live".
- Uploaded workbooks only through `Storage`; opened read-only without macros.
- Logs carry IDs and counts, never location text or RFP wording.

## Scale and performance
Tens of exceptions, a few hundred dictionary entries per manual, one onboarding at a time. Marks scan open RFPs only (tens). Check job < 10 s.

## Observability
- Logs: `onboarding.step` {onboarding_id, emirate_code, status}, `onboarding.live` {emirate_code, manual_id, released_rfps}, `reference.saved` {table, entry_key, version_no, overlaps, marked_rfps}, `reference.rule_conflict` {table, rule_id}.
- Metrics: `onboarding_check_total{result}`, `reference_rule_conflict_total{table}`, `reference_marked_rfps_total{reason}`.
- Jobs log the `background_job` ID and the request ID that started them.

## Tests
- **Seeded dictionary:** entries written by B12b's seed are listed, edited (new version), retired and marked like any other; the first entry added here gets the code after the highest seeded one.
- **Unit:** overlap detection (equal, contains, contained, whole words only); levels-file checks (gap, overlap, open band not last); class code validation for dictionary (reserved, superseded refused); CBD list diff (insert, version, retire); sector read from a plot number (readable and unreadable).
- **Integration:**
  - Onboarding "No" → `change_request`; rejected workbook → nothing created; valid → go-live creates manual, version 1, scheme and bands, and recalculates an invented RFP flagged `no_default_manual` once (the flag closes when Step 1 now finds the manual).
  - Exception edit → new version row, old row closed; turn off → retired version; stale `baseVersion` → 409.
  - A B16 fake returning a rule → 409, nothing saved.
  - CBD PUT twice with the same `baseVersion` → second 409.
  - Plot-number test with an unreadable plot number → `readable: false`, no sector guessed.
  - Dictionary PATCH retire frees the wording for a new entry.
- **Acceptance:**
| AC | Test |
|---|---|
| AC-AD-05 | `test_ac_ad_05_valid_workbook_goes_live_and_recalculates_flagged_rfps_errors_name_columns` |
| AC-AD-06 | `test_ac_ad_06_conflicting_save_blocked_and_names_rule` |
| AC-AD-08 | `test_ac_ad_08_reference_saves_audited_with_user` |
| AC-AD-10 | `test_ac_ad_10_plot_number_test_reads_sector_and_cbd`: with RT6 on the list (`sector_code`, CBD), testing RT6-C32 gives `{ sector: 'RT6', isCbd: true, readable: true }`; testing E34_02 gives `{ sector: 'E34', isCbd: false, readable: true }` (plot-number test half; B18 tests the variant selector) |
| AC-JD-04 | `test_ac_jd_04_test_box_al_marjan_resolves_to_rak` (Admin part) |
- **Fixtures:** invented onboarding workbook and levels file built by code (one valid, one with a missing Out column and a repeated class code); invented emirate "ajman" RFP flagged `no_default_manual`; B16 conflict fake.

## Out of scope
Taught-rule editing and conflict decisions (B16); applying exceptions and dictionary entries during a run (B12a, B12b); rate edits on a live manual (B18); raising a change request outside the platform.

## Done
- [ ] README §7 checklist
- [ ] §6 updated for `GET /manuals/onboarding/{id}`; S11, S12, S13 API sections updated
- [ ] Migration with downgrade tested
- [ ] Every save versions the row, audits it and marks affected open RFPs
