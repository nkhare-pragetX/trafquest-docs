# B12a Rule book steps 1 and 2: manual, zone, structure, grouping

**Branch:** `feature/be-b12a-jurisdiction` · **Depends on:** B04, B11 · **Status:** see [README](README.md) §2

## Goal
Pipeline stage E, steps 1 and 2. Decide the emirate of the plot, the manual, the authority and the Abu Dhabi rate zone, with location exceptions and taught location rules applied in code. Then decide regular TIS or master plan, how many developments and sheets the RFP has, the studied phase and the options, and move the merged lines into those developments. Unclear cases are decided on the rule-book default, flagged, and asked once in the RFP chat. Nothing stops the run. An emirate with no default manual, or no emirate found, raises a blocking flag and gives no trips or level for that development until it is resolved.

## FRD IDs and workflow sections
- E5: FR-JD-01, FR-JD-02, FR-JD-03 (as replaced by W §2 decision 5), FR-JD-04, FR-JD-05 (FRD 1.1: the no default manual flag), FR-JD-06 (the run without confirmation; overrides and the Fix resolution are B13b, onboarding is B19, close is B21a).
- E6: FR-DV-01 to FR-DV-04 (FR-DV-05 change is B13b). E7: FR-MD-01 to FR-MD-05 (FR-MD-06 change is B13b). E15: FR-AC-02 (question on ambiguity), FR-AC-05 (grouping changes only through the screen action: this stage never commits one).
- W §2 decision 5, §8.1, §8.2, §10.1, §11.4. Rule Book Steps 1 and 2. W1, W2. FRD 1.1 E5 (no default manual flag), BQ16 (no emirate found).

## Depends on
| Session | What this session uses |
|---|---|
| B04 | Seeded `emirate` (`default_manual_id`, `authority_name`, `study_level_scheme_id`, `forced_rate_zone`, `is_live`), `manual` (`uses_rate_zones`), `location_exception` (Al Marjan Island and Al Hamra → Ras Al Khaimah; rate-zone rows), the CBD list, and the zone resolver `resolve_zone(manual, location) -> ZoneResult(rate_zone, decided_by, location_exception_id, sector_code, certain)`. |
| B11 | Lines with `merge_key`, `phase_label`, `is_existing`; the provisional development and options; facts with outcomes; `raise_item`. |
| B16 | `rules.active_for(stage="step_1", type="location_to_emirate", scope)` (exact rules, run in code). |
| B13b (later) | Engineer values on `rfp.emirate`, `rfp.manual`, `rfp.rate_zone` and the committed grouping (`rfp.grouping_confirmed_by`). This stage reads them and never overwrites them. |
| B17a (later) | Replaces the no-op `clarifications.ask` with a post in the RFP thread. |

## Inputs and outputs
- **In:** location facts (`place.emirate`, `place.community`, `place.plot`, `place.road`, `page_type`), structure facts (`plot_ids`, `internal_roads`, `driveways_only`, `studied_phase`, `client_chosen_option`), lines from B11.
- **Out:** `rfp` jurisdiction fields, the pinned `rfp.rate_table_version_id` and `rfp.dictionary_as_of` (rule 15a), `field_value` rows for them, `rfp_plot`, `development_signal`, final `rfp_development` and `calc_option` rows, lines moved to them, phase exclusions, flags, at most one chat question per unclear item, and the blocking `no_default_manual` flag.

## Rules
**Step 1: emirate (FR-JD-01, Rule Book Step 1)**
1. First match wins:
   1. Engineer value on this RFP (`decided_by = 'engineer_override'`).
   2. Active taught location rule (`taught_rule`, with rule ID and version).
   3. Location exception from Admin, matched on `match_value_normalized` by `community`, `area_name`, `plot_prefix` or `sector_code` (`location_exception`, with the exception version).
   4. Detection from the documents (`detection`).
2. Detection evidence, strongest first: `affection_plan`, `site_plan`, plot data (plot table, plot number), `location_map` (printed names only), then the project location in `brief_text`. Facts tagged `is_address`, and any fact from a letterhead or a `letter_or_email` page, never decide the emirate (W §6.2).
3. Al Ain and Al Dhafra are regions of Abu Dhabi, not emirates (FR-JD-01). Al Marjan Island and Al Hamra are Ras Al Khaimah even when the client or an old sheet says Dubai (seeded exceptions, Rule Book Step 1).
4. Evidence that disagrees (affection plan says one emirate, site plan another): use the stronger source and flag `zone_unclear` on `rfp.emirate` with both sources. Open: reported (no `emirate_unclear` reason).
5. No emirate found at all: a blocking flag as rule 8, with title "Emirate of the plot not found" (FRD 1.1, BQ16). No trips for that development.
6. Each exception or taught rule applied raises one `location_exception` flag naming it, for example "Location exception LE-0002 v1: Al Marjan Island → Ras Al Khaimah" (FR-JD-04, AC-JD-04).

**Step 1: manual and authority (FR-JD-01, FR-JD-05)**
7. `rfp.manual_id = emirate.default_manual_id`, `authority_name = emirate.authority_name`. Dubai and Sharjah → Dubai (RTA); Abu Dhabi and Ras Al Khaimah → Abu Dhabi (ITC).
8. **No default manual flag** when the emirate has no default manual, or its manual is not live (Ajman, Umm Al Quwain, Fujairah) (FRD 1.1 FR-JD-05). A blocking `review_item` with `kind = 'missing_input'`, `reason = 'no_default_manual'`, `field_key = 'rfp.emirate'`, `resumes_at_step = 1`, `section_no = 1`, title and detail from B14 ("No default manual: {emirate}"). Rule-book steps 2 to 7 are skipped, so that development gets no trips and no level: `result.totals` and the level stay null (FRD 1.1 AC-JD-05). The run does not stop: it goes on to stage G, which builds the flags, and the RFP goes to `flags_to_review` (B06b). Three resolutions (FRD 1.1 FR-JD-06): correct the emirate with `POST /rfps/{id}/corrections` (B13b), which reruns from step 1 and closes the flag as Fixed; onboard the emirate in Admin (B19), which recalculates every RFP flagged `no_default_manual` for that emirate from step 1; or Close as not quotable (B21a).

**Step 1: rate zone (FR-JD-02, W §8.1)**
9. Dubai manual: `rate_zone = null` (no variants).
10. Ras Al Khaimah: `emirate.forced_rate_zone` (`al_ain_city_non_cbd`) and the Ras Al Khaimah levels through `emirate.study_level_scheme_id` (FR-JD-02, AC-JD-02).
11. Abu Dhabi: `resolve_zone` (B04). It applies rate-zone exceptions and the CBD list and returns one of `abu_dhabi_city_cbd` (Abu Dhabi Island, Al Reem, Al Maryah, Saadiyat, Yas), `abu_dhabi_city_non_cbd` (mainland), `al_ain_city_cbd`, `al_ain_city_non_cbd`, `others` (Al Dhafra, W2). The CBD rule follows the rule book (W §2 decision 5), so Yas is CBD.
12. Al Ain: always `al_ain_city_non_cbd` (W1, answered). B12b raises `zone_unclear` only for lines in classes 114, 115, 123, 235, 311, 312, 313, 321, 322 (W1). This stage raises nothing for Al Ain.
13. Anything in Abu Dhabi that is not on the CBD list is `abu_dhabi_city_non_cbd` (BQ16). With a readable sector there is no flag (FR-JD-03). When `resolve_zone` can read no sector and finds no listed area (`certain = false`), use the same zone and flag `zone_unclear` on `rfp.rate_zone`, so the engineer sees that the zone was not read (AC-JD-03).
14. Never choose a rate row by its suffix letter. B12b looks up the class variant by class plus zone through `coefficient.applies_to_zones` (W §8.1).
15. Write `rfp.emirate_id`, `manual_id`, `authority_name`, `rate_zone`, `sector_code`, `location_text`, `jurisdiction_decided_by`, `jurisdiction_location_exception_id` or `jurisdiction_rule_id` + version, and one `field_value` each for `rfp.emirate`, `rfp.manual`, `rfp.rate_zone` (`section_no` 1), with the deciding facts as sources. An exception-decided value has `driven_by = 'derivation'` and the exception named in `derivation_explanation`; a rule-decided value has `driven_by = 'taught_rule'` and `set_by_rule_id`.

**Step 1: reference versions pinned (README §3 "Data": an RFP stores the exact versions it used; FR-AD-07)**

15a. `pin_reference_versions(session, rfp)` in `app/pipeline/rulebook/pin.py` runs in step 1 after the manual is known. When a run starts after step 1 (B13b recalculation from `step_2` onward, `calculation` or `flags`), the B06b runner calls it before the first of stages E, F or G (B06b rule 10a). Same pattern as B16's `rfp.rules_as_of`:
   - `rfp.rate_table_version_id` gets the manual's **published** `rate_table_version` when it is null, when it belongs to another manual (the emirate or manual changed), or when the RFP has an open `recalc` item with reason `rate_publish` (B18). Otherwise it stays as it is, so a re-run calculates with the same rates.
   - `rfp.dictionary_as_of` gets the run's start time when it is null, or when the RFP has an open `recalc` item with reason `dictionary_change` or `location_exception_change` (B19). Dictionary entries (B12b) and location exceptions (this session) are read as of it.
   - A manual with no published version is treated as having no manual. This should not happen, because B04 seeds version 1 and B18 always keeps one published. The development gets rule 8's blocking `no_default_manual` flag, with the detail "No published rates for {manual}.", and no trips or level.
   - A changed value writes one `audit_entry` with the old and new version. Approved and closed RFPs never run, so they keep their versions (FR-AD-07, AC-AD-07).
15b. **No dependency on the Admin sessions (G9).** The rates, CBD list, location exceptions and dictionary this stage and B12b, B05 read are seeded before the first RFP: B04 seeds the rates, CBD list and exceptions, and B12b seeds the dictionary. B18 and B19 only add editing and new versions. With nothing but the seed, an RFP pins rates version 1 and gets its TG sheet.
15c. **No AI in steps 1 and 2** (W §8.1). The emirate, manual, authority, Abu Dhabi zone (CBD or non-CBD) and structure are decided in code, from the facts and the database (`resolve_zone`, location exceptions, the CBD list, taught rules). The model's only part is reading the printed place names in stage C (B10a). No rate is read here: B05 reads rates only during calculation.

**Step 2: structure and grouping (W §8.2, Rule Book Step 2, FR-DV-01, FR-MD-01, FR-MD-04)**
16. Plots: one `rfp_plot` per distinct normalised plot number, with `sector_code` from `resolve_zone` and the source `field_value_id`.
17. Signals, written to `development_signal` (`signal_key`, `found_text` = short quote, `points_to`, `field_value_id`):

| `signal_key` | Found when | `points_to` |
|---|---|---|
| `single_plot` | One plot number | `regular_tis` |
| `driveways_only` | Site plan shows only driveways, parking aisles, drop-off loops | `regular_tis` |
| `internal_roads` | Internal road network between plots or buildings, public or private, even on one plot (a gated villa compound counts) | `master_plan` |
| `plot_table` | Plot schedule, land-use budget, subplot IDs | `master_plan` |
| `several_plots` | More than one plot number | `separate_plots` |
| `adjoining_plots` | Adjoining plots merged into one building or development | `regular_tis` |
| `existing_development` | Lines with `is_existing`, or a `prior_tis` document | `existing_plus_proposed` |
| `phases` | More than one `phase_label` | (phase filter) |
| `tis_plus_tmp` | A TIS and a TMP in one submission | `separate_plots` |

18. Decision, first match wins:

| Signals | `grouping_choice` | `study_type` | Developments |
|---|---|---|---|
| `internal_roads` | `master_plan` | `master_plan` | One, all plots summed; road design noted for pricing (FR-DV-02) |
| `several_plots` and `adjoining_plots` | `single_development` | `regular_tis` | One; flag `adjoining_plots` |
| `several_plots` or `tis_plus_tmp` | `separate_plots` | `regular_tis` | One per plot, each with its own sheet and level |
| One plot and `existing_development` | `existing_plus_proposed` | `regular_tis` | One; existing lines from the last approved TIS plus the new part |
| One plot | `single_development` | `regular_tis` | One |

19. Mixed or weak signals raise one `structure_unclear` flag listing the signals, and the run continues on the table's result (FR-DV-01, AC-DV-01). Mixed means: `internal_roads` with `driveways_only`; `plot_table` without road information; several plots with no sign of whether they are one master plan.
20. Order of work (W §8.2): filter the phase, add existing, then sum plots. Internal capture is never applied (FR-DV-04).
21. **Phase.** The studied phase is the one with `studied_phase` set, or the only phase. Lines of other phases get `is_excluded = true`, `exclusion_reason = 'phase_not_studied'`, and their facts `excluded`, except existing or approved phases on the same plot, which count as existing (Rule Book Step 2, Dubai additions rule). Several phases and none marked: keep all, flag `structure_unclear`. Open: reported.
22. **Options.** One `calc_option` per option label per development; the one with `client_chosen_option` gets `is_client_chosen` (unique index `ix_calc_option_rfp_development_id`).
23. **Moving lines.** In one transaction: create or reuse `rfp_development` rows (`label` "Plot {n}" or "Development 1", `plot_scope` from the choice: `single_plot`, `master_plan`, `separate_plot`, `existing_plus_proposed`, `studied_phase`), move each line by its plot to its development and matching option, renumber `line_no`, link `rfp_plot.rfp_development_id`, and delete developments and options left empty. Line IDs never change.
24. Write `rfp.study_type`, `grouping_choice`, `detected_development_count`, and a `field_value` `rfp.study_type` (`section_no` 2) with the signals as its explanation.

**Persisted grouping (FR-MD-05, AC-MD-05)**
25. An engineer-committed grouping (`rfp.grouping_confirmed_by` set, through `PUT /rfps/{id}/grouping`, B13b) is kept. This stage never commits one (FR-AC-05).
26. On every run, compare the new signal set (sorted `signal_key`, `points_to`, plot numbers) with the stored rows before replacing them. Same set: reuse the grouping, raise no new flag. Different set: recompute (or, if committed, keep it) and flag `structure_unclear` "The documents changed the plot structure."

**Clarifying question (W §11.4, FR-AC-02)**
27. For each `structure_unclear`, `adjoining_plots` or `zone_unclear` flag, call `clarifications.ask(session, rfp_id, question_key, text, flag_id)` once. `question_key` is the reason plus the subject (for example `structure_unclear:grouping`), so the same question is not asked again on this RFP (FR-AC-03). Example text: "The site plan shows two plots and no internal roads. I treated them as separate plots, each with its own sheet. Is that right? Grouping is changed on the review screen."
28. `clarifications.ask` is defined here as a protocol with a no-op default in `app/services/clarifications.py`. B17a registers the real one. Asking never stops the run and never changes data.

## Data
**Reads:** `fact`, `land_use_line`, `emirate`, `manual`, `location_exception`, CBD list (B04), `rule`/`rule_version`, `field_value` (engineer values), `rfp`.
**Writes:** `rfp` (fields above, plus `rate_table_version_id` and `dictionary_as_of` from rule 15a; `lock_version` not touched: a pipeline write is not a user write), `field_value` + `field_value_source`, `rfp_plot`, `development_signal` (replaced each run), `rfp_development`, `calc_option`, `land_use_line` (`rfp_development_id`, `calc_option_id`, `line_no`, `is_excluded`, `exclusion_reason`), `fact.outcome` (`excluded`), `review_item`.

**Migration `b12a_reasons`:**
- `review_reason` enum: add `location_exception` (W §10.1; not in README §4 item 7).
- `line_exclusion_reason` enum: add `phase_not_studied`.
- Downgrade: refuse if any row uses either value; otherwise recreate both types without them (rename, create, cast, drop).
- No new index: reads use `ix_rfp_development_rfp_id`, `ix_development_signal_rfp_id`, `uq_rfp_plot_rfp_id_plot_number`, `ix_land_use_line_rfp_development_id`.

**Seed:** none (B04 seeds emirates, manuals, exceptions and the CBD list).

## API
None. Service functions:
- `app/pipeline/rulebook/step1.py::run_step_1(ctx)` and `step2.py::run_step_2(ctx)`: stage `E`, steps `step_1` and `step_2` in the B06b runner.
- `app/services/clarifications.py::ask(...)`: used by B12b too.
- `app/pipeline/rulebook/pin.py::pin_reference_versions(session, rfp)`: rule 15a. Called by step 1 and by the B06b runner.
- `run_from_step(rfp_id, step)` is B13b's; it calls these two functions.

## Background jobs
- Inside the pipeline job, after stage D. Each step writes in one transaction; a retry restarts at the failed step.
- Progress: `current_step = 'rule_book_step_1'` / `'rule_book_step_2'`, `progress = { developments, plots }`.
- No AI calls in this session.

## Errors
None of its own. The no default manual flag is a `missing_input` item, not an error. A database error fails the stage with B06b's generic code.

| Class | HTTP | Code | Message |
|---|---|---|---|
| none | | | |

## Security and audit
- Worker only; queries filter by `rfp_id`; exceptions and rules are global reference data read as of `rfp.dictionary_as_of`.
- `audit_entry` per decision: emirate, manual, zone (`driven_by` and what decided it, AC-JD-01, AC-JD-02), grouping choice and signal count (AC-MD-02), phase exclusions, the no default manual flag.
- Never logged: location text, plot numbers, quotes.

## Scale and performance
- 1 to 20 plots, 3 to 30 lines. Both steps under 2 seconds. Reference rows are read once per run.

## Observability
- Logs: `rulebook.step1.done` (`rfp_id`, `job_id`, `request_id`, emirate code, manual code, zone, `decided_by`), `rulebook.step1.no_manual` (reason: `no_default_manual` or no emirate found), `rulebook.step2.done` (choice, developments, signals, flags).
- Metrics: `jurisdiction_decided_total{decided_by}`, `missing_input_raised_total{reason}`, `grouping_choice_total{choice}`, `structure_unclear_total`.

## Tests
- **Unit:** evidence order (affection plan beats brief; a Dubai letterhead does not move an Abu Dhabi plot); signal decision table, every row; mixed signals; phase filter with an existing phase on the same plot; signal-set comparison.
- **Reference versions** (rule 15a): the first run pins the manual's published rates and `dictionary_as_of`; a re-run with no recalc mark keeps both; an open `rate_publish` mark moves the RFP to the new published version, with one audit entry; a corrected emirate with another manual re-pins to that manual's version; `dictionary_change` and `location_exception_change` marks move `dictionary_as_of`; a manual with no published version raises the blocking `no_default_manual` flag; a recalculation from `calculation` still pins before stage F (with B06b).
- **Seed only, no Admin** (`test_pipeline_runs_on_seed_without_admin`, rule 15b): with only B04's seed and B12b's dictionary seed loaded, and no B18 or B19 route or service imported, a Dubai and an Abu Dhabi RFP run from stage D to G and calculate with version 1.
- **No AI** (rule 15c): steps 1 and 2 make zero `InferenceClient` calls (fake client asserts it).
- **Integration:** Ajman writes one blocking `missing_input` item, nothing from steps 2 to 7, and the run completes to `flags_to_review`; onboarding the emirate recalculates the flagged RFP from step 1; RAK gets `al_ain_city_non_cbd` and the RAK scheme; separate plots give two developments with lines moved and IDs unchanged; a committed grouping survives a re-run; a changed plot structure re-flags; `clarifications.ask` called once per question key.

| AC ID | Test |
|---|---|
| AC-JD-01 | `test_ac_jd_01_plot_not_address`: an Al Ain plot is Abu Dhabi with zone `al_ain_city_non_cbd`; a Dubai client address changes nothing; source recorded |
| AC-JD-02 | `test_ac_jd_02_five_variants`: each zone resolves; RAK uses Al Ain non-CBD and RAK levels; `decided_by` recorded |
| AC-JD-03 | `test_ac_jd_03_cbd_rule_book`: replaced by W §2 decision 5; Yas and Saadiyat are CBD, Khalifa City non-CBD, a readable sector not on the list is non-CBD with no flag; no readable sector and no listed area is non-CBD, flagged `zone_unclear` |
| AC-JD-04 | `test_ac_jd_04_al_marjan`: Al Marjan Island resolves to RAK with a `location_exception` flag naming the exception |
| AC-JD-05 | `test_ac_jd_05_ajman_no_manual_flag`: one blocking flag with the reason shown; no trips, no level; the run completes |
| AC-JD-06 | `test_ac_jd_06_no_confirmation`: the run completes with no confirmation item; each of the three resolutions of a `no_default_manual` flag is available (correct with Fix, onboard, close) |
| AC-DV-01 | `test_ac_dv_01_tis_or_master_plan`: single plot regular TIS; internal roads master plan; mixed signals one flag listing them |
| AC-DV-02 | `test_ac_dv_02_master_plan_summed`: one development with all subplots |
| AC-DV-03 | `test_ac_dv_03_existing_and_phase`: existing plus proposed in one development; other phase excluded |
| AC-DV-04 | `test_ac_dv_04_no_internal_capture`: no capture field exists; totals are gross (with B05) |
| AC-MD-01 | `test_ac_md_01_detect_several`: plot schedule and TIS plus TMP detected |
| AC-MD-02, AC-MD-03 | `test_ac_md_02_03_records`: one development record per detected development, each with its own lines and options |
| AC-MD-04 | `test_ac_md_04_treatments`: two plots two developments; adjoining plots one, flagged |
| AC-MD-05 | `test_ac_md_05_grouping_persisted`: unchanged structure no flag; changed structure flagged |
| AC-AC-02 | `test_ac_ac_02_question_posted`: an ambiguity posts one question and the run completes on the default |

- **Fixtures:** facts built by code for invented plots ("0000000", "Example Harbour"), a two-plot site, a gated villa compound, a phased master plan.

## Out of scope
Loading exceptions, the CBD list and the resolver (B04, B19). Overrides, grouping changes and the Fix of a `no_default_manual` flag (B13b). Onboarding an emirate and recalculating its flagged RFPs (B19). Close as not quotable (B21a). Posting the chat question (B17a). Classes, quantities and the Al Ain `zone_unclear` per class (B12b). Study levels (B05).

## Done
- [ ] README §7 checklist
- [ ] Letterhead and address facts proven never to decide the emirate
- [ ] Line IDs unchanged after any grouping move (test)
- [ ] Every run leaves `rfp.rate_table_version_id` and `rfp.dictionary_as_of` set before stage F, and a seed-only installation calculates (tests)
- [ ] Enum additions reviewed with the B02b owner

## As built (G6, 21 December 2026)
- Step 1 locks the RFP row, pins `dictionary_as_of`, decides emirate, manual and zone, then pins the rate version (rule 15a). The `manual_id` audit compares with the value from before the pin.
- Plots are ordered by plot number with digits read as numbers (0000002 before 0000010), not by fact order, so a late document never reorders developments.
- `line_exclusion_reason` gains `phase_not_studied` (migration 0011).
- `rules.active_for` returns no rules until B16; tests patch it.
- Stage F (`app/pipeline/calculate.py`) registers itself; the B06b runner calls the reference pin before stages E to G.
- `test_pipeline_runs_on_seed_without_admin` runs a Dubai and an Abu Dhabi RFP from stage D to F on B04's seed and the dictionary seed, with no AI call and no Admin module loaded. Stage G is not built yet (B13a).
