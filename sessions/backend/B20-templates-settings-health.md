# B20 Admin: templates, settings, deployment health

**Branch:** `feature/be-b20-templates-settings` · **Depends on:** B03, B06a · **Status:** see [README](README.md) §2

## Goal
Engineers manage the output templates (upload a new version, see each placeholder as mapped or unknown, map it to a data field) and the versioned settings the calculation reads (review band, Abu Dhabi apartment mix, confidence bands, limits). Admin also shows how the platform is deployed and whether the database, storage and inference are healthy, plus the counts on the Admin home page.

## FRD IDs and workflow sections
- FRD: FR-OP-06 (placeholder check side: unmapped placeholders are flagged, never guessed), FR-AD-06 and FR-AD-08 (templates kept with versions; every save recorded), FR-ST-01, FR-ST-06, FR-ST-07, NFR-09.
- AC: AC-ST-01, AC-ST-06, AC-ST-07 (settings part), AC-AD-08 (template saves), AC-OP-06 (first half: unmapped placeholder flagged).
- Workflow: W §16 (three Admin rules), W §16.5, W §16.7, W §18.5, W §3.2 (never show keys).
- Open questions: W6, W11, FQ13, BQ8.

## Depends on
| Session | What B20 uses |
|---|---|
| B02a | `output_template`, `template_version`, `setting`, `health_check_result`, `background_job`, `stored_file` |
| B03 | Signed-in session (`current_user`), `audit.record(...)` |
| B04 | Seeded settings (one current row per `setting_key`), emirates and rate-table versions for the summary |
| B06a | `Storage` (put, get, delete, stream), the streamed upload helper with its size check |
| B06b | Procrastinate periodic task for the health check; daily cleanup job (BQ8, 30 days) |
| B09 | `InferenceClient.health()`: a call that reaches the model without generating text. If B09 has no such method, B20 adds it to the interface and the fake |
| B13a | `review.mark_for_recalculation(db, rfp_ids, reason)` (`review_item` kind `recalc`) |
| B15, B14 | Seed the four TrafQuest templates (version 1, `published`): the two TG sheets and the cover email (B15), the clarification email (B14) |
| B16 | Counts for the summary only (`rule`, `rule_conflict`); B20 runs before or after B16, the counts return 0 while the tables are empty |

## Inputs and outputs
- **In:** template uploads (DOCX, XLSX, UTF-8 text), placeholder mappings, setting values with an optional reason, health-check runs.
- **Out:** new `template_version` rows with their placeholder check; new `setting` versions; `review_item` recalculation marks on open RFPs; `health_check_result` rows; the S09 summary.
- **Services other sessions call** (`app/services/settings/`, `app/services/templates/`):
  - `settings.current(db, key) -> (value, version)`: the live value and its `version_no`. Used by B03 (session and sign-in limits), B05 (review band), B07 (OCR page threshold), B10b (confidence bands), B12b (Plan B mix). Callers store the version they used (for example `calculation.review_band_setting_version`).
  - `templates.published(db, kind) -> list`: active templates of a kind with their published version.
  - `templates.version_file(db, template_id, version_no)`: the file (or subject and body) of one version, any status.
  - `templates.fields() -> list[FieldDef]`: the known placeholder fields, from one module `app/services/templates/fields.py`. B15 (TG sheet) and B22 (docxtpl) fill templates from it.

## Rules
**Templates**
1. Kinds are `tg_sheet`, `proposal`, `cover_email`, `clarification_email` (W §16.5, `template_kind`). There is no needs-input email (FRD 1.1 FR-AM-01, BQ22).
2. File per kind: `proposal` takes a DOCX, `tg_sheet` an XLSX, the two email kinds a UTF-8 `.txt` whose first line is `Subject: …`, then a blank line, then the body. Macro files (`.docm`, `.xlsm`) are refused. Files are opened as data only; no macro runs (W §18.2).
3. A placeholder is `{{ key }}` with a flat key (`[a-z_][a-z0-9_]*`). `{% for plot in plots %}` loops are allowed over list fields. Reading: DOCX with docxtpl `get_undeclared_template_variables()`; XLSX by scanning cell strings with openpyxl; email text with `jinja2.meta.find_undeclared_variables` on subject and body.
4. Upload makes the next `version_no`. In one transaction: store the file through `Storage`, insert the version as `published`, set the previous published version to `retired`, read the placeholders. The partial unique index `ix_template_version_output_template_id` keeps one published version per template (W §16.5, S14.1). Old versions are never deleted; approved RFPs keep the version they used (FK `ON DELETE RESTRICT`).
   **New template** (BQ26, `POST /templates`): any signed-in user adds a `proposal` template with a name and a Word file prepared outside the platform. It is created `active` with version 1 `published`, and its placeholders are read as for any upload. It can be picked on S08b at once (`GET /templates?kind=proposal`). `code` is a slug of the name, with a number suffix if taken. The other kinds keep their seeded templates and only get new versions, because generation expects one current template of each.
5. Mapping each placeholder (FR-OP-06): a key equal to a `fields()` key maps itself; otherwise the mapping of the same name in the previous version is carried over; otherwise it is `null` (unknown). `placeholder_check` is `passed` when every placeholder is mapped, else `has_unmapped`. Unknown placeholders block nothing; the engineer fills them on S08a, and generation leaves them empty (B15, B22).
6. Mapping can be changed only on the published version. It changes `template_version.placeholders` and `placeholder_check`, and applies from the next generation.
7. A new version marks affected RFPs: RFPs with status not `approved` and not `closed` whose `generated_output`, `email_draft` or `proposal` used an older version of the same template get `review.mark_for_recalculation(db, ids, 'template_change')`. Approved RFPs are not touched (FR-OP-08, W §15.5).
8. Known fields (`fields.py`), each `{ key, label, source, locked }`. `source` is `snapshot` (B15 snapshot), `engineer` (S08a fields) or `system`. `locked` fields are numbers, codes or dates; B22 hides them from Gemini behind placeholders (W §15.3).

| key | label | source | locked |
|---|---|---|---|
| `project_name`, `client_name`, `location_text` | Project name, Client name, Plot location | snapshot | no |
| `plot_numbers` | Plot numbers | snapshot | yes |
| `emirate`, `authority_name`, `study_type` | Emirate, Authority, Study type | snapshot | no |
| `study_level`, `governing_period`, `governing_trips` | Study level, Governing period, Governing trips | snapshot | yes |
| `am_trips`, `lt_trips`, `pm_trips` | AM, LT, PM total trips | snapshot | yes |
| `rate_table_version`, `revision_no` | Rates version, Revision | snapshot | yes |
| `study_date` | Date | system | yes |
| `analyst`, `liaison_engineer` | Analyst, RTA Liaison Engineer | engineer | no |
| `authority_tis_no` | RTA TIS No. | engineer | yes |
| `fee` | Study level fee | engineer; has no input for now, so it is left blank in the output (BQ24) | yes |
| `plots` (list of `plot_no`, `study_level`, `governing_trips`) | One section per plot | snapshot | yes |
| `fee_basis_clause` | Fee-basis clause | system (B22) | no |

The TG sheet table rows are written by B15 in code, not through placeholders.

**Settings** (W §16.7, FR-ST-01). Each save writes a new `setting` row per changed key with `version_no + 1`, `is_current = true`, the user and `change_note` (the reason), and sets the old row `is_current = false`. Unchanged keys get no new row.

| Section | Key and value shape | Check on save | Effect |
|---|---|---|---|
| Calculation | `review_band_pct` `{"pct": 10}` | 0 < pct ≤ 50, two decimals (Open: reported) | Open RFPs marked, reason `settings_change` |
| Calculation | `plan_b_ratios` (keys in B12b rule 19); S15a edits `abuDhabiMix` `{"studio1Bed": 50, "twoBed": 40, "threePlus": 10}`, the other keys are kept as they are | `abuDhabiMix`: whole numbers 0–100, total exactly 100 (Rule Book Plan B, FR-ST-01) | Open RFPs marked, reason `settings_change` |
| Confidence bands | `confidence_high_from` `{"score": 85}`, `confidence_low_below` `{"score": 60}` | Whole numbers 1–99, low < high (AC-ST-01) | None. Bands are derived at read time from the score (`field_value.band_at_scoring` is history only) |
| Limits | `ocr_page_threshold` `{"score": n}` | 0–100 | Files read from then on (W §16.7) |
| Limits | `session_idle_minutes` `{"minutes": 60}`, `session_keep_signed_in_days` `{"days": 14}`, `sign_in_rate_limit` `{"maxFailures": 5, "windowMinutes": 15}` | Whole numbers above zero (W11) | New sessions; the rate limit at once |

- B20 owns these value shapes (`app/services/settings/keys.py`); B04 seeds with them. `accepted_file_types` is read by B06a and not edited here.
- "Open RFPs" for a mark: status not `approved`, not `closed`, with at least one `calculation` row. RFPs not yet calculated read the new value when stage F runs. The marks are written in the same transaction as the save.
- `baseVersion` of a section is the sum of the current `version_no` of its keys. Versions only grow, so any save to any key changes it. The save locks the section's current rows (`SELECT … FOR UPDATE`), compares, then writes. `setting.lock_version` (README §4) is not needed by this scheme and stays 0.

**Deployment and health** (FR-ST-06, W §18.5)
1. Read-only, from config: `mode` (`cloud` or `local`, the `deployment_mode` enum), inference engine and model version (B09 config), document storage kind and location (B06a config). No key, credential, service-account name, bucket name or URL with a token is returned (W §3.2).
2. Checks, run in parallel, each with a 5 s timeout: `database` (`SELECT 1`), `storage` (put, get and delete a tiny object under `health/`), `inference` (`InferenceClient.health()`). Result `ok`, `degraded` (answered slower than 2 s), `down` (error or timeout) or `unknown` (never run).
3. `detail` is a fixed user-facing text, for example "Answered in 120 ms", "Did not answer within 5 seconds", "Could not reach the service". The exception goes to the log, never to `detail`.

## Data
- **Writes:** `template_version` (insert; status, `placeholders`, `placeholder_check` updates), `stored_file`, `setting` (insert; `is_current` flip), `health_check_result` (insert), `review_item` through B13a, `audit_entry` through B03.
- **Reads:** `output_template` (`kind`, `status`), `rfp` (`status`), `calculation` (`rfp_id`), `generated_output`, `email_draft`, `proposal` (`template_version_id`), `rate_table_version`, `emirate`, `location_exception`, `rule`, `rule_conflict`.
- **Migration:** none. Every column and index exists in B02a/B02b.
- **Indexes used:** `ix_output_template_kind_status` (`GET /templates` filters), `ix_template_version_output_template_id` (published version), `uq_template_version_output_template_id_version_no` (version lookup), `ix_setting_setting_key` (live value), `ix_health_check_result_component_created_at` (latest per component), `ix_rfp_status_updated_at` (open RFPs), `ix_calculation_rfp_id_status`, `ix_generated_output_rfp_id_revision_no_kind`, `ix_proposal_rfp_id_revision_no`.
- **Seed:** none here (B04 settings, B15 templates).

## API
All paths under `/api/v1`, signed-in session required. Writes use the shared error shape.

| Method and path | Request | Response | Status |
|---|---|---|---|
| `GET /templates?kind=&status=&page=&pageSize=` | `status`: `published` (default: active template with a published version) or `retired` | `{ items: [{ id, code, kind, name, status, currentVersion: { version, placeholderCheck, unmappedCount, publishedAt, publishedBy: { id, name } } }], total, page, pageSize }` | 200 |
| `POST /templates` | multipart `name` (1 to 120 characters), `kind` (`proposal`), `file` | `{ templateId, version: 1, placeholderCheck, newPlaceholders: string[] }` | 201, 413, 415, 422 |
| `POST /templates/{id}/versions` | multipart `file`, optional `reason` | `{ templateId, version, placeholderCheck, newPlaceholders: string[], affectedRfps }` | 201, 404, 413, 415, 422 |
| `GET /templates/{id}/versions/{v}/file` | none | file stream (DOCX, XLSX, or `.txt` built from subject and body) with `Content-Disposition` | 200, 404 |
| `GET /templates/{id}/versions/{v}/placeholders` | none | `{ templateId, version, status, placeholderCheck, items: [{ name, field, fieldLabel, mapped, isNew }] }` | 200, 404 |
| `PUT /templates/{id}/versions/{v}/placeholders/{name}` | `{ field: string \| null }` | the updated item plus `placeholderCheck` | 200, 404, 422 |
| `GET /templates/fields` | none | `[{ key, label, source, locked }]` | 200 |
| `GET /settings/calculation` | none | `{ reviewBandPercent, abuDhabiMix: { studio1Bed, twoBed, threePlus }, baseVersion, updatedAt, updatedBy }` | 200 |
| `PUT /settings/calculation` | `{ reviewBandPercent, abuDhabiMix, baseVersion, reason? }` | GET shape plus `markedRfps` | 200, 409, 422 |
| `GET /settings/confidence-bands` | none | `{ highFrom, lowBelow, baseVersion }` | 200 |
| `PUT /settings/confidence-bands` | `{ highFrom, lowBelow, baseVersion, reason? }` | GET shape | 200, 409, 422 |
| `GET /settings/limits` | none | `{ ocrPageThreshold, sessionIdleMinutes, keepSignedInDays, signIn: { maxFailures, windowMinutes }, baseVersion }` | 200 |
| `PUT /settings/limits` | GET shape plus `reason?` | GET shape | 200, 409, 422 |
| `GET /settings/deployment` | none | `{ mode, inferenceEngine, modelVersion, documentStorage, healthChecks: [{ component, status, detail, latencyMs, checkedAt }], lastRunAt }` | 200 |
| `POST /settings/deployment/health-checks` | none | GET deployment shape with the new results | 200 |
| `GET /admin/summary` | none | `{ rateTableVersion, rateTableVersions: [{ manual, version }], liveEmirates: string[], activeExceptions, unmappedPlaceholders, activeRules, openConflicts }` | 200 |

- `GET /templates` follows the list convention; there are about eight templates, so one page is normal.
- Settings 409 `VERSION_CONFLICT`: `details` carries the current GET payload. Mix 422: `details` `[{ field: "abuDhabiMix", message: "Mix total 90 percent", total: 90 }]`.
- Health checks run in the request (three checks in parallel, under 6 s); they are not long work.
- Summary sources: `rateTableVersion` is the highest `version_no` among `rate_table_version` rows with status `published` (one per manual, in `rateTableVersions`); `liveEmirates` from `emirate.is_live`; `activeExceptions` counts `location_exception` with `valid_to IS NULL` and `status = 'active'`; `unmappedPlaceholders` counts `null` mappings in published versions of active templates; `activeRules` counts `rule` with `status = 'active'` and `deleted_at IS NULL` (`ix_rule_status`); `openConflicts` counts `rule_conflict` with `status = 'open'` (`ix_rule_conflict_status_created_at`).

| Frontend | Match |
|---|---|
| S14 | Matches, but has no "add template" action for `POST /templates` (gap, BQ26). Email kinds upload a `.txt` (first line `Subject: …`). `reason` is optional |
| S15a | Matches field names. Adds optional `reason`, `updatedAt`, `updatedBy`, `markedRfps`. Health `status` is lowercase `ok`, `degraded`, `down`, `unknown`; the screen shows "OK" |
| C06 | Matches (`highFrom`, `lowBelow`) |
| F05 | Matches (`mode`) |
| S09 | Matches; adds optional `rateTableVersions` |
| S08b | `GET /templates?kind=proposal&status=published` matches |
| none | `/settings/limits` is a gap (FQ13, W11) |

## Background jobs
- **Periodic health check** (`background_job.kind = 'health_check'`): a Procrastinate periodic task every `HEALTH_CHECK_INTERVAL_MINUTES` (15). Idempotency key `health_check:<start of the 15-minute slot>`. No retry: the next slot is the retry. `current_step` is the component being checked; `progress` `{ "done": n, "total": 3 }`. A failing check is stored as `down`; the job itself ends `succeeded`. A job that crashes ends `failed` with its error code and the next slot runs normally.
- Cleanup of `health_check_result` older than 30 days runs in the B06b daily job (BQ8).

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| shared validation error | 422 | `VALIDATION_ERROR` | "Save blocked: the mix must total 100 percent." |
| shared validation error | 422 | `VALIDATION_ERROR` | "Low must be below High, and both between 1 and 99." |
| shared validation error | 422 | `VALIDATION_ERROR` | "Review band must be more than 0 and at most 50 percent." |
| shared validation error | 422 | `VALIDATION_ERROR` | "OCR page threshold must be between 0 and 100." |
| shared validation error | 422 | `VALIDATION_ERROR` | "Session and sign-in limits must be above zero." |
| shared validation error | 422 | `VALIDATION_ERROR` | "Pick a data field from the list." |
| shared validation error | 422 | `VALIDATION_ERROR` | "Only the current version can be mapped." |
| shared validation error | 422 | `VALIDATION_ERROR` | "The template could not be read. Check its placeholders." |
| shared validation error | 422 | `VALIDATION_ERROR` | "The first line must start with \"Subject:\"." |
| shared version conflict | 409 | `VERSION_CONFLICT` | "Someone else saved these settings. The newer values are shown." |
| shared file type error | 415 | `FILE_TYPE_REJECTED` | "This template needs a DOCX file." / "… an XLSX file." / "… a text file (.txt)." |
| shared file size error | 413 | `FILE_TOO_LARGE` | "Template files can be up to 10 MB." |
| shared not found | 404 | `NOT_FOUND` | "Template not found." / "Template version not found." |

## Security and audit
- Every route needs a signed-in session; Admin is open to every user (W §16).
- `audit_entry` for: new template (name, file hash), template version upload (template, version, file hash, `newPlaceholders`, `affectedRfps`), mapping change (before and after), every settings save (key, old and new value, versions, reason, `markedRfps`), a manual health-check run (user only).
- Template files go through `Storage` and are downloaded only through the server after the session check (W §18.2). Uploaded Office files are parsed as XML; no macro runs; ZIP-bomb limits from B06a apply.
- Deployment responses never contain keys, credentials, bucket names or connection strings. Health `detail` is a fixed text.
- Never logged: template contents, keys, connection strings.

## Scale and performance
- Tens of `setting` rows, about 8 templates with about 5 versions each, about 300 `health_check_result` rows a day (9,000 kept).
- `settings.current` is one indexed read on `ix_setting_setting_key`; no cache, so a save applies on the next read without a deployment (NFR-09).
- Marking scans open RFPs through `ix_rfp_status_updated_at` (tens to a few hundred rows) in the save transaction.
- Targets: settings and mapping saves under 300 ms; template upload under 3 s for a 10 MB file; health checks under 6 s; summary under 200 ms (six indexed counts).

## Observability
- Log events (no file contents, no values from RFPs): `template.version_uploaded` (template_id, kind, version, placeholder_count, unmapped_count, affected_rfps), `template.mapping_changed` (template_id, version, name), `settings.saved` (keys, versions, marked_rfps), `health.checked` (component, status, latency_ms, trigger `manual` or `periodic`).
- Metrics: `settings_saves_total{section}`, `template_versions_total{kind}`, `rfps_marked_for_recalc_total{reason}`, `health_check_status{component}` (gauge: 1 ok, 0.5 degraded, 0 down), `health_check_latency_ms{component}`.
- Request ID: API logs carry `request_id`; the periodic job logs its `background_job` ID with no request ID.

## Tests
- **Unit:**
  - Validators: mix 100 passes, 99 and 101 fail with the total; bands 60/85 pass, 85/85 and 0/85 fail; review band 0 and 50.01 fail; limits 0 fail.
  - Section `baseVersion` sum changes after a save to any key.
  - Placeholder reading for DOCX (a placeholder split across runs), XLSX (a `{{ analyst }}` cell) and `.txt` (subject and body); a broken `{{` gives the 422.
  - Mapping: self-map by key, carry-over from the previous version, unknown stays `null`; `placeholder_check` value.
  - `fields()` keys are unique and valid placeholder names.
  - Health `detail` never contains the exception text.
- **Integration (PostgreSQL):**
  - PUT calculation writes one new row per changed key, flips `is_current`, writes `audit_entry`, and marks only open calculated RFPs (`uploaded`, `approved`, `closed` untouched).
  - Two saves with the same `baseVersion`: one 200, one 409 with the current values.
  - Upload a DOCX: version 2 `published`, version 1 `retired`, version 1 file still downloads; `newPlaceholders` correct; an open RFP with output from version 1 gets a `template_change` mark, an approved one does not.
  - Add a proposal template: 201 with version 1 `published`, listed for S08b; two templates with the same name get different codes; `kind` `tg_sheet` gives 422.
  - Mapping PUT on a retired version gives 422.
  - Deployment with fake storage down: `storage` `down`, others `ok`; no secret in the response.
  - Summary counts from invented rows.
- **Acceptance:**

| AC ID | Test |
|---|---|
| AC-ST-01 | `test_ac_st_01_settings_checks_and_version`: mix 90 and Low ≥ High refused; a valid save stores version and user |
| AC-ST-06 | `test_ac_st_06_deployment_read_only_health`: no write route for deployment; each component reported; `mode` drives the badge |
| AC-ST-07 | `test_ac_st_07_settings_change_audited`: each settings save has an `audit_entry` with user and time |
| AC-AD-08 | `test_ac_ad_08_template_save_audited`: template upload and mapping recorded with user and time |
| AC-OP-06 | `test_ac_op_06_unmapped_placeholder_flagged`: unknown placeholder listed `mapped: false`, check `has_unmapped` (filling side in B22) |

- **Fixtures (built by code, invented):** a DOCX with `{{ project_name }}`, `{{ client_contact_name }}` and a `plots` loop; an XLSX with `{{ analyst }}` in one cell; an email `.txt`; a `.docm`; settings seeded with the B04 shapes; invented RFPs ("Example Harbour", plot "0000000") in several statuses.

## Out of scope
- Seeding templates (B15) and settings defaults (B04).
- Filling templates and the fee-basis clause (B15 TG sheet and emails, B22 proposal).
- Users (B03). Retiring a whole template (no screen; no endpoint in §6). Template assets block (frontend Q5).
- Recalculation itself (B13b); showing outputs out of date (B15).
- Accepted file types (B06a). Study-level bands (B04).

## Done
- [ ] README §7 checklist
- [ ] `docxtpl` approved and pinned (it moves from B22 to B20, which reads DOCX placeholders first)
- [ ] `HEALTH_CHECK_INTERVAL_MINUTES`, `HEALTH_CHECK_TIMEOUT_SECONDS`, `TEMPLATE_MAX_UPLOAD_MB` (and `DEPLOYMENT_MODE` if B01 did not add it) in `config.py` and `.env.example`
- [ ] Value shapes in `keys.py` agreed with B04's seed
- [ ] `fields.py` agreed with B15 and B22; the seeded TG sheet uses `{{ key }}` cells
- [ ] A settings save and a template upload each take effect without a deployment (NFR-09)
