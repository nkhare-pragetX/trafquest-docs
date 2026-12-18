# B04 Reference data and rates load, zone lookup

**Branch:** `feature/be-b04-reference-data` · **Depends on:** B02a · **Status:** see [README](README.md) §2

## Goal
Read both TG workbooks into the rate tables as published version 1 of each manual, and seed the other reference data the pipeline needs before Admin exists: emirates, manuals, parking types, study levels, settings defaults, location exceptions and the Abu Dhabi CBD list. Provide the rate lookup and the location/zone resolver that B05 and B12a call. The workbook reader written here is reused by B18 (import) and B19 (onboarding).

## FRD IDs and workflow sections
- FR-AD-01, FR-AD-02 (reader side only: classes, variables, factors, rates, In share, Out = 1 − In), FR-AD-07 (versions are immutable once published).
- FR-JD-01, FR-JD-02, FR-JD-04, FR-JD-05 (resolver side; flags, including the blocking `no_default_manual` flag of FRD 1.1 FR-JD-05, are raised by B12a). FR-JD-03/AC-JD-03 are replaced by W §2 decision 5 (CBD by area from the rule book).
- W §2, §8.1, §9 (bands), §16.1–16.2 (reader only), §16.7 (setting defaults), §18.5 step 2. README §5: W1, W2, W11, W13.

## Depends on
| Session | Uses |
|---|---|
| B02a | All Admin and Rates tables, enums `rate_zone`, `emirate_code`, `day_type`, `peak_period`, `setting_key`, `location_exception_kind`, `location_match_type`; `study_level_band` with `lower_inclusive`/`upper_exclusive` (README §4 item 5); `audit_entry` |
| B01 | Settings, logging, CI database |

`openpyxl` (approved in README §3) is added here.

## Inputs and outputs
- **Input:** the two workbooks, `Dubai_TG_Sheet.xlsx` and `AD TG Sheet.xlsx`, passed by path to the seed command. The repo keeps a copy under `seed/rate_sheets/` with the identity cells of the "Trip Generation" / "TG" sheet (analyst, client, project name, location, TIS no., date, liaison engineer) blanked by `scripts/sanitise_rate_sheet.py`, which touches no other cell (BQ10, confirmed).
- **Output:** seeded rows (below); `app/services/rates/workbook_reader.py` (pure, no DB); `app/services/rates/lookup.py`; `app/services/reference/locations.py`; `app/services/settings/read.py`.
- **CLI:** `python -m app.seed.reference --dubai <xlsx> --abu-dhabi <xlsx>`. Re-runnable: it creates what is missing and skips what exists. `--dry-run` reads and validates only.

## Rules

### R1 Workbook layout and column mapping (both workbooks)
Sheets are found by name, case-insensitive. `Weekday` and `Weekend` have header rows 1–3 and data from row 4. Columns A–D are merged cells: forward-fill them down. A row with an empty column E ends nothing; it is skipped.

| Column | Header (row) | Target | Transform |
|---|---|---|---|
| A / B | Land Use Group No. / Group Name (1) | `coefficient.group_no`, `group_name` | forward-fill |
| C / D | Land Use Category No. / Name (1) | `coefficient.category_no`, `category_name` | forward-fill; blank name stays NULL |
| E | Land Use Class No. (1) | `rate_class.class_code`, `base_class_no` (first 3 digits), `variant_suffix` (text after `-`) | number → text (`701`); `321-B2` → base 321, suffix `B2` |
| F | Class Name (1) | `coefficient.class_name` (trimmed); AD: `applies_to_zones`, `unit_bedrooms_min/max` (R3) | `Class reserved for Future Use` → `is_reserved = true`, no rates |
| G / H / I | Variable / User Input / Variable Conversion Factor (1) | `rate_variable_id` (R2), `variable_label_as_loaded`, `quantity_unit_as_loaded`, `variable_conversion_factor` and `default_conversion_factor` | numeric(12,6) |

| Period | Dubai rate / In / Out | AD rate / In / Out | Target |
|---|---|---|---|
| AM Peak Hour | K / L / M | J / K / L | `coefficient_rate` (`am`) |
| LT Peak Hour | N / O / P | M / N / O | (`lt`) |
| PM Peak Hour | Q / R / S | P / Q / R | (`pm`) |
| Peak Hour Generator | T / U / V | S / T / U | (`phg`) |
| Parking | J "Parking Rate" | V "Car - Employees/ Resident", W "Car- Visitors", X "School/ Company Bus/ Trucks" (row 2) | `coefficient_parking_rate`, one row per `manual_parking_type` |

- `day_type` comes from the sheet name. Columns A–I of `Weekday` and `Weekend` are compared row by row. Decided 18 December 2026 (G2 build): the group, category and class numbers and the conversion factor (A, C, E, I) must match, or it is an error. A different text in B, D, F, G or H is a warning and the `Weekday` text is stored. The sanitised workbooks have 11 such rows, for example AD 235-B (GFA on one sheet, GLA on the other).
- Layout is detected from the headers: one parking column at J = Dubai layout; parking block V–X = AD layout. Any other header text is an error.
- Every number is stored at 6 decimals. If rounding changes a value by more than 1e-9 it is an error (the DB design loss check found none).
- **Out share is stored as 1 − In** (FR-AD-01, W §16.1). Where the workbook Out differs from 1 − In by more than 0.000001 on a row with a rate above 0, the reader records a warning. Known rows: Dubai Weekday 141 PHG (In 0.42, Out 0.48) and AD Weekend 333 PM and PHG (In 0.57, Out 0.44). Decided (BQ11): the FRD wins over DB design OQ-02, which kept the workbook Out.
- Parking is read from `Weekday`. A different value on `Weekend` is a warning.
- `Details` sheet: header row 1, data from row 3; column E class code, G description → `coefficient.class_description`. A class with no description is a warning.
- Not loaded: `Info` (analyst hints), the "Trip Generation" / "TG" sheet (it is the output template, B15; its Table 2 rows are the B05 golden data), and the AD TIS levels and fee lines (W §9 says use the rule-book bands; fees are never computed).

### R2 Variables (fixed list, FR-AD-01)
Group column G texts by a normalised key: lower-case, collapse spaces, drop `no. of ` and ` of `, singular last word, `fuelling position` → `fuel position`. Examples: `100 Sqm of GFA` = `100 SQM of GFA`; `100 Sqm Site Area` = `100 Sqm of Site Area`; `No. of Units` = `Unit`; `No. of Berths` = `Berth`. One `rate_variable` per key: `code` from the key (`per_100_sqm_gfa`, `unit`), `label` = the most frequent workbook spelling, `quantity_unit` from H, `default_conversion_factor` from I. Two different factors under one key is an error. The workbook text is kept in `variable_label_as_loaded`. In B18 import and B19 onboarding an unknown key is an error (the list is fixed).

### R3 Zones from the class name, never the suffix (W §8.1)
Dubai rows: `applies_to_zones = NULL`. AD rows: match the normalised class name (lower-case, single spaces, `al ain` with or without `city`):

| Name contains | `applies_to_zones` |
|---|---|
| `abu dhabi` + `non cbd` | `{abu_dhabi_city_non_cbd}` |
| `abu dhabi` + `cbd` | `{abu_dhabi_city_cbd}` |
| `abu dhabi` only | `{abu_dhabi_city_cbd, abu_dhabi_city_non_cbd}` |
| `al ain` + `and others` | `{al_ain_city_cbd, al_ain_city_non_cbd, others}` |
| `al ain` + `non cbd` / `cbd` / neither | `{al_ain_city_non_cbd}` / `{al_ain_city_cbd}` / both Al Ain zones |
| `others` only | `{others}` |
| no zone words | `NULL` (one row for all zones, for example 121) |
| `cbd` or `non cbd` with no city | the one zone of that kind no sibling of the same base class covers, plus a warning (311-C → `{al_ain_city_cbd}`, DB design OQ-19) |

- Bedrooms: `≤ 4` → `unit_bedrooms_max = 4`; `> 4` or `˃ 4` → `unit_bedrooms_min = 5` (321-B1/B2, D1/D2, E1/E2).
- Coverage check: for each base class with variants, each of the five zones maps to exactly one non-reserved row per bedroom range. A gap or overlap is an error.
- Seed only (Rule Book Step 1): Dubai `superseded_by_rate_class_id` 711, 712, 713 → 701 and 311 → 301.

### R4 Reader issues
Every issue is `{ sheet, row, column, severity: error|warning, message }`. Errors: missing sheet, wrong header, bad class code (`^[0-9]{3}(-[A-Z][0-9]?)?$`), duplicate code, Weekday/Weekend number or factor mismatch, negative or non-numeric rate, In outside 0–1, unknown variable (import only), zone gap or overlap. One error means nothing is written.

### R5 Lookup `rate_for(manual, class, zone, version, bedrooms=None)`
1. `class` is a base number (`115`) or a full code (`115-A`). Load the `coefficient` rows of that `rate_table_version` for the base class, skipping `is_reserved`.
2. Keep the row whose `applies_to_zones` contains `zone`, or is NULL. For Dubai `zone` is ignored.
3. If several remain, pick by `unit_bedrooms_min/max` (B12b passes the bedroom count; missing count raises `BedroomsNeeded`).
4. Return a frozen dataclass: `rate_class_id`, `class_code`, `class_name`, variable label and unit, factor, `rates[(day_type, period)] = (rate, in_share, out_share)`, `parking[parking_type_id]`, `superseded_by`. No row → `RateNotFound` (B12b turns it into `nearest_class`). Values are `Decimal`.

### R6 Location and zone resolver (used by B12a; W §8.1, FR-JD-01/02/04)
Text normalisation: lower-case, punctuation to spaces, single spaces. A keyword matches when it appears as whole words in a location text; the **longest** matching keyword wins (`bani yas` beats `yas`).
1. Active, current `emirate_override` exceptions → emirate, with the exception ID (B12a flags `location_exception`).
2. Otherwise the emirate B12a read from the documents.
3. `emirate.default_manual_id` NULL → `no_manual` (B12a raises the blocking `no_default_manual` flag and calculates no trips or level for that development, FRD 1.1 FR-JD-05; the run goes on).
4. `emirate.forced_rate_zone` set (Ras Al Khaimah) → that zone (FR-JD-02).
5. `manual.uses_rate_zones` → match active `rate_zone` rows of that manual → zone, entry ID and `is_provisional`. No match → `abu_dhabi_city_non_cbd` (BQ16: anything not on the CBD list is non-CBD), with `certain = true` when a plot sector could be read (FR-JD-03) and `certain = false` when none could (B12a flags `zone_unclear`). A match is always `certain = true`.
6. Result: `LocationResolution(emirate_code, emirate_exception_id, manual_id, zone, zone_entry_id, zone_provisional, certain, decided_by)`. Taught location rules are applied by B12a, not here.

### R7 Study levels (W §9; lower included, upper excluded, FR-LV-01)
| Scheme | Bands `[lower, upper)` |
|---|---|
| `dubai_rta` (Dubai, Sharjah) | `circulation_plan` [–, 150) · `level_1` [150, 500) · `level_2` [500, 1500) · `level_3` [1500, –) |
| `abu_dhabi_itc` | `circulation_plan` [–, 100) · `tis` [100, 2500) · `tmp` [2500, –) |
| `rak` | `acs_1` [–, 150) · `acs_2` [150, 500) · `tis_1` [500, 1500) · `tis_2` [1500, 5000) · `tmp` [5000, –) |

Labels are the W §9 names ("Circulation plan", "Level 1", "TIS", "ACS 1" …); printed wording belongs to the B15 template. W §9 and FR-LV-01 win over the DB design seed text for RAK ("≤ 150", "151–500").

## Data
**Reads and writes:** `emirate`, `manual`, `manual_parking_type`, `study_level_scheme`, `study_level_scheme_version`, `study_level_band`, `rate_variable`, `rate_class`, `rate_table_version`, `coefficient`, `coefficient_rate`, `coefficient_parking_rate`, `location_exception`, `setting`, `audit_entry`.

**Migration `b04_seed_published_by`:** not needed, no file (G2 build): B02a's `0001_schema_core` already creates the check below. For the record, `ck_rate_table_version_published_fields` is `CHECK (status NOT IN ('published','superseded') OR (published_at IS NOT NULL AND (published_by IS NOT NULL OR source = 'seed')))`, because the seed runs before the first account exists (W §18.5). Downgrade restores the original check (it fails while seed rows exist; documented in the migration).

**Seed (one transaction per step; natural key in brackets decides "exists"):**
| Step | Rows |
|---|---|
| manual [`code`] | `dubai_rta` "Dubai (RTA)", RTA, `uses_rate_zones` false; `abu_dhabi_itc` "Abu Dhabi (ITC)", ITC, true. Both `status = live`, `method_code = tg_workbook_v1` |
| manual_parking_type [`manual_id, code`] | Dubai `car` "Parking Rate"; AD `car_employee_resident`, `car_visitor`, `bus_truck` with the row-2 labels |
| study levels [`code`, version 1, `level_code`] | R7, version 1 `published`, change note "Initial seed from W §9" |
| emirate [`code`] | dubai → dubai_rta, RTA, scheme dubai_rta; sharjah → dubai_rta, "Sharjah authority", dubai_rta; abu_dhabi → abu_dhabi_itc, ITC; ras_al_khaimah → abu_dhabi_itc, "RAK authority", scheme rak, `forced_rate_zone = al_ain_city_non_cbd`; these four `is_live`. ajman, umm_al_quwain, fujairah: no manual, not live |
| rates [a `rate_table_version` exists for the manual → skip] | R1–R3; `version_no 1`, `source seed`, `status published`, `published_at now()`, change note "Initial seed from <file name> sha256 <hash>". Dubai 73 classes, 584 rates, 73 parking rows. AD 162 classes (21 reserved, no rate rows), 1,128 rates, 423 parking rows |
| location_exception [`kind, match_value_normalized`, any version] | `emirate_override`, all manuals: LE-001 "Al Marjan Island", LE-002 "Al Hamra" → ras_al_khaimah (Rule Book Step 1). `rate_zone`, manual abu_dhabi_itc, `area_name` (W §8.1): LE-003 "Abu Dhabi Island", LE-004 "Al Reem", LE-005 "Al Maryah", LE-006 "Saadiyat", LE-007 "Yas" → `abu_dhabi_city_cbd`; LE-008 "Bani Yas", LE-009 "Khalifa City", LE-010 "Ramhan" → `abu_dhabi_city_non_cbd`; LE-011 "Al Ain" → `al_ain_city_non_cbd`, `is_provisional` true (W1); LE-012 "Al Dhafra" → `others` (W2). `rate_zone`, `sector_code` (the sectors FRD 1.1 AC-JD-03 confirms, BQ32): LE-013 "RT6", LE-014 "SE45_04", LE-015 "MZ46" → `abu_dhabi_city_cbd` |
| setting [`setting_key`, any version] | version 1, `is_current`: `review_band_pct` `{"pct": 10}` (E11, W §9); `plan_b_ratios` Rule Book Step 5: apartment mix 50/40/10 at 83/122/167 sqm GFA, average 107; sqm per unit: private school student 10, nursery child 6, hotel 3-star room 60, 4-star room 90, hotel apartment key 110, restaurant seat 3, hospital bed 150, private clinic doctor 60; villa 5 BR, townhouse 3 BR; podium retail 5% of GFA (keys as in B12b rule 19 and README §3); `confidence_high_from` `{"score": 85}`, `confidence_low_below` `{"score": 60}` (W §6.5); `ocr_page_threshold` `{"score": 60}` (no source; README BQ12); `session_idle_minutes` `{"minutes": 60}`, `session_keep_signed_in_days` `{"days": 14}`, `sign_in_rate_limit` `{"maxFailures": 5, "windowMinutes": 15}` (W11). JSON shapes are the ones in README §3 "Settings shapes" (owned by B20); `accepted_file_types` pdf, docx, xlsx, zip, 104,857,600 bytes (FQ10) |

A seed row is never updated or resurrected: once Admin has changed or retired it, the seed leaves it alone.

## API
None. Service functions other sessions call:
- `read_workbook(source) -> WorkbookParse` (B18, B19)
- `write_rate_version(session, manual, parse, version)` (B18 accept, B19 go-live)
- `rate_for(...)`, `published_version(session, manual_id)` (B05, B12b, B13a)
- `resolve_location(session, location_texts, emirate_code)` (B12a, B19 test box)
- `current_scheme_version(session, emirate_id)`, `settings.current(session, key) -> (value, version_no)` (B05, B07, B12b)

## Background jobs
None. The seed is a CLI command, run at install (W §18.5) and in CI before integration tests.

## Errors
No HTTP errors. Internal exceptions:
| Exception | Raised when |
|---|---|
| `WorkbookInvalid(issues)` | The reader found at least one error; the CLI prints each issue and exits 1 |
| `RateNotFound` | No coefficient row for class and zone |
| `BedroomsNeeded` | A bedroom-split class was asked for without a bedroom count |

## Security and audit
- No routes. The CLI connects with the app's `DATABASE_URL`.
- `audit_entry` per seeded version and per seed step (`action create`, `user_id` NULL, `reason "seed"`), not per row.
- The resolver logs no location text, only outcome codes. The repo copy of the workbooks has the real client and project names removed.

## Scale and performance
Two workbooks, under 2,500 rate rows: the seed finishes in seconds. `rate_for` is called per line (tens per RFP): one query on `pk_coefficient` / `ix_coefficient_rate_class_id`, plus `ix_coefficient_applies_to_zones` (GIN). The resolver reads under 50 exception rows through `ix_location_exception_match_value_normalized`; cache per request.

## Observability
- Logs: `seed.reference.step` {step, created, skipped}; `rates.reader.issue` {sheet, row, column, severity}; `rates.lookup.miss` {manual_code, class_code, zone}; `location.resolve` {decided_by, zone, provisional}.
- Metrics: `rates_seed_rows_total`, `rates_lookup_miss_total`, `location_resolve_total{outcome}`.
- The CLI sets a generated `request_id` so seed audit rows and logs share it.

## Tests
- **Unit:** variable normalisation (every G spelling in both workbooks maps to one key); zone parser against the 98 variant rows of the DB design table (section 4), including 311-C and the bedroom splits; coverage check fails on an invented gap; Out = 1 − In with the warning on Dubai 141 PHG; resolver cases on invented text: "Plot 0000000, Al Marjan Island" → Ras Al Khaimah, al_ain_city_non_cbd; "Bani Yas" → non-CBD; "Yas Island" → CBD; "Al Ain" → provisional; "Al Dhafra" → others; a readable sector not on the list (E34_02) → non-CBD, `certain` true; no readable sector and no listed area → non-CBD, `certain` false; Ajman → `no_manual`; Dubai → zone None.
- **Integration:** seed twice on PostgreSQL 18 → same counts, no new rows, no audit rows the second time; counts in the seed table; `rate_for('115', abu_dhabi_city_non_cbd)` returns 115-B; `rate_for('701')` returns the Dubai row with factor 0.010000; a retired seeded exception stays retired after a re-run.
- **Acceptance:**
| AC | Test |
|---|---|
| AC-JD-01 | `test_ac_jd_01_al_ain_routes_to_abu_dhabi_manual` (resolver part) |
| AC-JD-02 | `test_ac_jd_02_five_variants_and_rak_forced_zone` |
| AC-JD-04 | `test_ac_jd_04_al_marjan_resolves_to_rak` (resolver part; flag in B12a) |
| AC-JD-05 | `test_ac_jd_05_ajman_has_no_manual` (resolver part; blocking flag in B12a) |
| AC-AD-01 | `test_ac_ad_01_out_is_one_minus_in_on_load` (reader part; editor in B18) |
- **Fixtures:** invented workbooks built with `openpyxl` in `tests/fixtures/workbooks.py` (two groups, a zone-variant class, a bedroom split, one reserved row, one bad header); the sanitised real workbooks for the load counts.

## Out of scope
- Rate editing, import and publish (B18); onboarding, exception, CBD and dictionary editing (B19); settings screens (B20).
- Applying flags, including the blocking `no_default_manual` flag (B12a), taught location rules (B16, B12a).
- Storing the workbooks through `Storage` and a `rate_import` row of purpose `seed` (DB design seed step 6): B06a comes later, so `source_file_id` stays NULL and the file hash goes in the change note.

## Done
- [ ] README §7 checklist
- [ ] `openpyxl` approved and pinned
- [ ] Seed re-run is a no-op (integration test)
- [ ] Reader issues name sheet, row and column
- [ ] Sanitised workbooks committed; no real client, project or person name in the repo
