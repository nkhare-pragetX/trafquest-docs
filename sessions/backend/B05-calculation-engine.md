# B05 Calculation engine and study level

**Branch:** `feature/be-b05-calculation-engine` · **Depends on:** B04, B02b · **Status:** see [README](README.md) §2

## Goal
Turn resolved land-use lines and published rates into exact trips per line, ROUNDUP period totals, the governing figure, the study level and the borderline result, with pure `Decimal` maths that matches the TG workbooks. Store each calculation with the rate-table and study-level versions it used. No AI is involved.

## FRD IDs and workflow sections
- FR-TG-01, FR-TG-02, FR-TG-03 (FR-TG-04, the engineer's review, is served by B13a/B15 from the rows written here).
- FR-LV-01, FR-LV-02, FR-LV-03 (level stays as calculated; changes are B13b `PUT /rfps/{id}/level`, FR-LV-04).
- AC-TG-01..03, AC-LV-01..03. NFR-01, NFR-04.
- FRD 1.1 FR-QR-03, AC-QR-03 (a use with missing information is left out of the totals, which are marked provisional; the check of the flag itself is B13a/B14).
- W §2 decision 3, §9, §17; Rule Book Step 6 and Step 7. README §5: W14.

## Depends on
| Session | Uses |
|---|---|
| B04 | `rate_for`, `published_version`, `current_scheme_version`, `settings.current('review_band_pct')`, seeded bands |
| B02b | `calc_option`, `land_use_line`, `calculation` and its five child tables with their checks |
| B02a | `rfp` (`rate_table_version_id`, `rate_zone`, `manual_id`, `emirate_id`, revision), `study_level_band`, `audit_entry` |

## Inputs and outputs
- **Input:** one `rfp_development`, its `calc_option` rows and their non-excluded `land_use_line` rows, and the open `missing_input` review items on those lines. Every line without such an item has its class and `no_of_units` set (B12b guarantees this). A development flagged `no_default_manual` or with no emirate found never reaches B05: it gets no trips and no level (FRD 1.1 FR-JD-05, BQ16).
- **Output:** for each option, one `calculation` (`status working`) with `calculation_line`, `calculation_line_period` (weekday and weekend × am, lt, pm, phg), `calculation_line_parking`, `calculation_period_total`, `calculation_parking_total`. The highest option is marked `is_governing_option`. `calculation.is_provisional` is true when a line was left out (rule 10).
- **Pure core:** `app/services/calculation/engine.py` `compute(lines, coefficients, bands, band_pct) -> Result` has no DB access. B13a calls it for "what if" trips (W1 both Al Ain rates, W3 podium retail both ways, flag effect in trips) without writing rows.

## Rules
1. **Line maths** (FR-TG-01, W §9, Rule Book Step 6). For each line, day type and period:
   - `units_x_factor = no_of_units × variable_conversion_factor`
   - `total_trips = units_x_factor × rate`
   - `in_trips = total_trips × in_share`, `out_trips = total_trips × out_share`
   - Exact `Decimal` products, no rounding on a line. Rates, shares and factor come from the coefficient row of `rfp.rate_table_version_id` and `rfp.rate_zone` (`rate_for`, bedrooms from the line for 321 variants).
2. **Period totals** (FR-TG-01, W §9). `total_raw`, `in_raw`, `out_raw` are exact sums over the lines. Each is rounded separately: `ROUNDUP(round(x, 6))`, so a 1e-12 tail never adds a trip. In and Out are rounded separately, as the workbook does (DB design OQ-27), so In + Out can exceed the total by 1.
3. **Governing** (FR-TG-02, W §2 decision 3). `governing_trips` = highest of the weekday AM, LT and PM rounded totals. PHG is calculated, shown and never governs. Weekend never governs. A tie takes the earlier period in the order AM, LT, PM (B05 choice; no source names a tie). Internal capture is never applied.
4. **Options** (FR-TG-03, Rule Book Step 6). Each `calc_option` is calculated. The governing option is the one with `is_client_chosen`; otherwise the highest `governing_trips`; a tie takes the lowest `sort_order`. Every option is kept.
5. **Parking** (W §9, W14). `requirement = units_x_factor × parking_rate` per `manual_parking_type`; totals ROUNDUP as in rule 2. Stored, and printed on the TG sheet (B15).
6. **Study level** (FR-LV-01, W §9, README §4 item 5). Bands of the published `study_level_scheme_version` of the RFP's emirate scheme. The level is the band with `lower ≤ governing < upper`, so a figure on a limit takes the upper band (Dubai 500 → Level 2; Abu Dhabi 2,500 → TMP). No band matches → `calculated_level_band_id` NULL; B13a raises it (E11 failure case). `study_level_label` copies the band label.
7. **Borderline** (FR-LV-02, W §9, Rule Book Step 7). Thresholds are the band lower bounds above 0. With `pct` from setting `review_band_pct` (default 10), the figure is borderline when `|governing − t| ≤ t × pct / 100` for the nearest threshold `t` (500 gives 450 to 550, ends included). Store `in_review_band`, `review_band_pct_used`, `review_band_setting_version`, `review_band_threshold`.
8. **Swing input** (FR-LV-02, W §17). Only when borderline. For each line with a governing-period rate above 0:
   - moving up (governing < t): `delta = (t − total_raw) / (factor × rate)` (W §17: 270 sqm retail or 716 sqm offices reach 500);
   - moving down (governing ≥ t): `delta = −(total_raw − (t − 1)) / (factor × rate)`, the change that makes the rounded total fall below `t`.
   - Firmness: `soft` when `quantity_basis` is not `stated`, or `plan_b_ladder = gfa` with `ladder_rung ≥ 4` (maximum GFA, FAR, BUA), or `plan_b_ladder = units` with `ladder_rung ≥ 4` (assumed mix); else `firm` (Rule Book Step 7).
   - The primary swing line is the first soft line, else the line with the smallest `|delta| / no_of_units`. It fills `swing_field_value_id` (`quantity_field_value_id`), `swing_delta`, `swing_firmness`.
   - `swing_input_text` lists up to two lines, invented example: "About 270 sqm more retail (116), or 716 sqm more offices (222), reaches 500."
   - The level does not change (FR-LV-03). The `borderline` flag itself is raised by B13a from these columns.
9. **Write** (W §9, README §3 Jobs). In one transaction per development: set the previous `working` calculations of these options to `superseded`, then insert the new rows. `calculation.rate_table_version_id`, `study_level_scheme_version_id`, `revision_no` and `engine_version` (constant `ENGINE_VERSION`, starting `1.0.0`) are always set. `level_decision = calculated`. A level the engineer set on the superseded row is carried over only by B13b. `is_provisional` is set as in rule 10.
10. **Left-out lines** (FRD 1.1 FR-QR-03, AC-QR-03, FQ9). A line with an open `missing_input` item (reasons `no_gfa_or_units`, `bua_without_parking`, `marina_without_berths`, `dubai_hotel_rooms_only`, `missing_value`) is left out of the calculation: it gets no `calculation_line` row, and the totals, governing figure, level and borderline are calculated from the remaining lines. The calculation is then `is_provisional = true`, and `CalculationSummary.left_out` lists `[{ line_id, label, reason }]` (label is the line's use wording). With no open `missing_input` item, `is_provisional = false` and `left_out = []`. When no line remains, the totals are 0 and still provisional. The run never stops for a missing value; once the engineer gives it with Fix, B13b recalculates and the line comes back in.

## Data
**Reads:** `rfp`, `rfp_development`, `calc_option`, `land_use_line`, `review_item` (open `missing_input` items of the development's lines), `coefficient`, `coefficient_rate`, `coefficient_parking_rate`, `study_level_scheme_version`, `study_level_band`, `setting`.
**Writes:** `calculation`, `calculation_line`, `calculation_line_period`, `calculation_line_parking`, `calculation_period_total`, `calculation_parking_total`, `audit_entry`.

Important columns: `calculation.governing_period`, `governing_trips`, `is_governing_option`, `is_provisional` (added by B02b), `calculated_level_band_id`, `in_review_band`, `review_band_threshold`, `swing_*`; `calculation_line.no_of_units`, `variable_conversion_factor`, `units_x_factor` (generated); `calculation_period_total.total_raw/rounded`, `in_*`, `out_*`, `is_governing`.

**Migration `b05_roundup_six_decimals`:** not needed, no file (G2 build): `0002_schema_pipeline` creates the four checks with `ceiling(round(x, 6))` from the start. For the record, the B02b checks `ck_calculation_period_total_total_roundup`, `_in_roundup`, `_out_roundup` and `ck_calculation_parking_total_roundup` compare with `ceiling(x)`. W §9 rounds to 6 decimals first, so they become `rounded = ceiling(round(x, 6))`. Downgrade restores `ceiling(x)`. No new table or index; queries use `ix_calculation_rfp_id_status`, `ix_calculation_calc_option_id` (unique working row per option), `ix_calculation_period_total_calculation_id` (one governing row).

**Seed:** none.

## API
None. Service functions:
- `calculate_development(session, rfp_development_id, *, run) -> list[CalculationSummary]` (B06b stage F runner, B13b recalculation).
- `compute(...)` pure (B13a what-if trips, B23 harness).
- `summary_for_rfp(session, rfp_id)` → governing option, totals per period and day type, level, borderline fields, `provisional` and `left_out` (B13a review payload `result`, including `result.provisional` and `result.leftOut`; B15 snapshot).

## Background jobs
None of its own. It runs as stage F inside the B06b pipeline job and the B13b recalculation job. Idempotent: a re-run supersedes the earlier working rows of the same options and writes the same numbers. Progress: the runner sets `current_step = 'calculate'`.

## Errors
No HTTP errors.
| Exception | Raised when | Runner result |
|---|---|---|
| `CalculationInputMissing` | A non-excluded line has no class or no quantity and no open `missing_input` item, or the RFP has no rate version | Stage fails, `background_job.error_code = CALC_INPUT_MISSING`; B12b should have raised a `missing_input` item first |
| `RateNotFound` (B04) | Class has no row for the zone | Stage fails, `error_code = RATE_NOT_FOUND` |

## Security and audit
- No routes; callers have already checked the session and the RFP.
- All reads and writes are scoped by `rfp_id`; no query crosses RFPs.
- `audit_entry` per calculation: `action create`, `entity_table calculation`, `rfp_id`, `driven_by` system, `new_value` = governing period and trips, level code, rate version number, and whether it is provisional. Line numbers are in the rows, not the log.
- Logs carry IDs and numbers only, never RFP wording.

## Scale and performance
Up to about 50 lines × 3 options × 8 periods per development: well under 100 ms. One bulk insert per child table. Fits easily in NFR-01 (50 pages in 10 minutes).

## Observability
- Log `calculation.done` {rfp_id, development_id, option_count, governing_period, governing_trips, level_code, in_review_band, provisional, left_out_count, duration_ms}.
- Metrics: `calculation_duration_ms`, `calculation_borderline_total`, `calculation_failed_total{code}`.
- The runner's `request_id` and `background_job` ID are on every log line.

## Tests
- **Unit:** rounding (`485.14 → 486`, `499.0000000000004 → 499`, In and Out rounded separately); PHG higher than AM never governs; weekend higher than weekday never governs; tie order; client-chosen option beats a higher one; band edges 149/150, 499/500, 1499/1500 (Dubai), 99/100, 2499/2500 (Abu Dhabi), 4999/5000 (RAK); band pct 0 disables borderline; swing up and down; firmness for each basis and rung.
- **Golden (calculation against the workbooks, W §18.4 "exact match"):** read with `openpyxl data_only=True`, find "Table 2" and its "Total" row by label, not by fixed cell:
  - Dubai "Trip Generation" Table 2: six lines (701, 222, 121, 122, 115, 531) with their units; every line Total/In/Out and every period equals the cell to 9 decimals; totals 760/469/291, 817/405/413, 864/367/497, 958/598/360; parking 628. Governing PM 864 → Level 2.
  - AD "TG" Table 2: 513-A, 1,640 students, zone `abu_dhabi_city_cbd`: 558/346/212, 246/35/212, 0/0/0, 558/346/212; parking 168/94/37. Level is TIS (W §9), not the sheet's printed "Level 2".
- **Worked example W §17** (invented RFP, Dubai rates): 701 × 14,864, 222 × 18,200, 116 × 600 → AM 486, LT 455, PM 452; governing AM; Level 1; borderline against 500; swing text names retail ≈ 270 sqm and offices ≈ 716 sqm. Retail 650 → AM 488, same level. Two retail lines (600 and 650) → AM 521, Level 2.
- **Integration:** write, then re-run → old rows `superseded`, one `working` per option; all DB checks pass (formula and ROUNDUP checks); versions stored. Left-out line: the W §17 example with an open `missing_input` item (`no_gfa_or_units`) on the 116 line → that line has no `calculation_line`, totals come from 701 and 222 only, `is_provisional = true`, `left_out` names the line and reason; after the item closes and the run repeats, `is_provisional = false` and `left_out = []`. A line with no quantity and no open item still fails with `CALC_INPUT_MISSING`.
- **Acceptance:**
| AC | Test |
|---|---|
| AC-TG-01 | `test_ac_tg_01_line_maths_and_roundup_match_workbook` |
| AC-TG-02 | `test_ac_tg_02_governing_highest_weekday_am_lt_pm_not_phg` |
| AC-TG-03 | `test_ac_tg_03_highest_option_unless_client_chose` |
| AC-LV-01 | `test_ac_lv_01_dubai_500_level_2_abu_dhabi_2500_tmp` |
| AC-LV-02 | `test_ac_lv_02_borderline_swing_input_and_firmness` |
| AC-LV-03 | `test_ac_lv_03_level_kept_as_calculated` |
- **Fixtures:** invented lines and options built in `tests/fixtures/calculation.py`; rates from the B04 seed of the sanitised workbooks.

## Out of scope
Class and quantity (B12b); raising `missing_input` items (B12b, B14); the `borderline`, `zone_unclear` and cannot-assign flags (B13a); level change and recalculation trigger (B13b); printing (B15).

## Done
- [ ] README §7 checklist
- [ ] Golden tests pass against both workbooks and the W §17 example
- [ ] Migration changes the four ROUNDUP checks, downgrade tested
- [ ] No float anywhere in `app/services/calculation/` (ruff rule or test)
