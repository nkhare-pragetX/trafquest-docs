# B12b Rule book steps 3 to 5: class, quantity, Plan B, missing information

**Branch:** `feature/be-b12b-class-quantity` · **Depends on:** B12a · **Status:** see [README](README.md) §2

## Goal
Pipeline stage E, steps 3 to 5. Give every land-use line a class from the manual chosen in step 1, with the rule book's special cases in code and Gemini only choosing from a shortlist. Then find the quantity in the class's unit of expression, walk the Plan B ladders when it is missing, record the rung and inputs, and raise a blocking missing information flag, without stopping the run, when a figure cannot be found or derived. The affected line is left out of the totals and the result is marked provisional. Compare the client's own TG table with our lines.

## FRD IDs and workflow sections
- E8: FR-CM-01 to FR-CM-05 (FR-CM-06 change is B13b). E13: FR-CL-10 and AC-CL-10 (applies the precedence to classes and records the deciding level). E9: FR-QR-01 to FR-QR-03 (FRD 1.1 FR-QR-03, AC-QR-03: missing information is a flag, the run completes) (FR-QR-04 review is B13a/B13b/B14). E12: FR-AM-01 (the flag half; the email is B14). FR-EX-04 (class mapping with the dictionary).
- W §8.3, §8.4, §8.5, §10.1, §12.2. Rule Book Steps 3, 4, 5 and 7. W1, W3, W4. FRD 1.1 NFR "missing information is raised as a flag".

## Depends on
| Session | What this session uses |
|---|---|
| B12a | `rfp.manual_id`, `rate_zone`, `rate_table_version_id`, `jurisdiction_decided_by`; final developments and options; `clarifications.ask`. |
| B11 | Lines and their current `field_value` rows (`line.wording`, measures, attributes), development values (`development.permissible_gfa`, `.plot_area`, `.far`, `.total_gfa`), `check_possible_duplicates`, `agrees`. |
| B10b | `score_value` (assumed and derived caps). |
| B04 | Published `coefficient` rows (`class_name`, `class_description` from the Details tab, `rate_variable_id`, `applies_to_zones`, `unit_bedrooms_min/max`, `is_reserved`, `superseded_by_rate_class_id`), `rate_variable`, the `plan_b_ratios` setting, and `variant_for(version, manual, base_class_no, zone, bedrooms) -> coefficient`. B04 seeds no dictionary; this session seeds it (Dictionary seed, below). |
| B11 | The `ai_answer` table (migration `b11_ai_answer`) for class answers kept across jobs. |
| B17a (later, optional) | `search_chunk` rows with `source_kind = 'class_description'` and their `embedding`, for the vector half of the shortlist (rule 5b). Until B17a is Done, or while a version has no class pieces, the shortlist is trigram only. |
| B05 | `line_trips(...)` to compare 111 with 112 for a large mall. |
| B09 | `InferenceClient` for the shortlist pick (`llm_purpose = 'terminology_mapping'`). |
| B16 | `rules.active_for(stage="step_3", type="wording_to_class", scope)` and `stage="step_5"` source or ratio rules (exact, in code). |

## Inputs and outputs
- **In:** lines of every development and option, their values and facts.
- **Out:** on each line `rate_class_id`, `class_field_value_id`, `matched_by`, `is_judgement_call`, `alt_rate_class_id`, `special_case_key`, `is_excluded`, `exclusion_reason`, `no_of_units`, `quantity_unit`, `quantity_field_value_id`, `quantity_basis`, `plan_b_ladder`, `ladder_rung`; `client_tg_line` rows; flags; blocking `missing_input` flags.

## Rules
**Step 3: exclusions first (FR-CM-03, Rule Book Step 3)**
1. Residents-only gym, pool, health club, lobby or community room (`residents_only`, not `open_to_public`): `is_excluded = true`, `exclusion_reason = 'residents_only_amenity'`. Residents-only gardens and landscaping: `residents_only_landscape`. A mosque or prayer hall inside another use's plot: `mosque_inside_other_use` (counted in that use's GFA). The line stays visible; its facts get outcome `excluded`.
2. The same amenity open to the public gets its own class (below).

**Step 3: class, first match wins (W §8.3, FR-CM-01, FR-CL-10)**

Levels 1 to 4 and the exact-name check (5a) are database lookups and code, and cost no tokens. Gemini is the last resort, and only chooses from a shortlist that code builds. The order of levels 1 to 3 is fixed by FR-CL-10 (RFP correction, taught rule, dictionary, baseline): a taught rule is the engineer's own decision, so it beats the generic dictionary.

1. Engineer's class on this RFP (`matched_by = 'rfp_correction'`).
2. Active taught rule (`taught_rule`, `set_by_rule_id` and version).
3. Dictionary: `land_use_alias` for the RFP's manual, exact `wording_normalized`, valid at `rfp.dictionary_as_of` (`dictionary`, `set_by_alias_id`). Seeded by this session (Dictionary seed, below) and edited in B19. Entries are per manual, so the same wording can map to a different class in Dubai and in Abu Dhabi (B19 rule 1), and the lookup always filters by `rfp.manual_id`. An entry names a base class; its zone variant is picked afterwards (rule 8).
4. Fixed special cases in code (`workbook_baseline`, `special_case_key` set, the case named in the class value's `derivation_explanation`, AC-CM-01):

| `special_case_key` | Condition | Dubai (RTA) | Abu Dhabi (ITC) |
|---|---|---|---|
| `retail_street_access` | Shops with their own street access | 116 | 115 |
| `retail_mall_entrance` | Retail reached through a shared mall entrance | 112 | 112 |
| `retail_podium` | Podium retail, access not clear (W3) | 112, judgement, alt 116 | 112, judgement, alt 115 |
| `supermarket_named` | Supermarket named, standalone or in a podium | 115 | 114 |
| `superstore_size` | Hypermarket or superstore, 10,000 sqm GFA or more | 114 | 113 |
| `mall_default` | Mall or shopping centre | 112 | 112 |
| `mall_regional` | Mall GFA 100,000 sqm or more | 111 and 112 calculated (B05), the higher used, judgement | same (111 by GLA) |
| `mall_no_supermarket` | RFP says no supermarket or superstore | 113 | 112, flagged (no separate class) |
| `hotel_stars` | Star rating stated | 1–2: 411 · 3–4: 412 · 5: 413 · resort only when called a resort: 414 | 3 and below: 411 · 4 and above: 412 |
| `hotel_no_stars` | Hotel with no star rating | Class with the most trips, judgement | same |
| `hotel_services` | Any unit with hotel services (serviced or branded residences, even if sold; keys) | 421; judgement 421 vs 701 when services are unclear | 421 |
| `villa_plot_size` | Villa plot 800 sqm or more / under 800 or clustered in one plot | 721 / 722; plot size missing: 722, judgement | 321 (variant by bedrooms) |
| `townhouse` | Townhouse, row, twin or semi-detached | 722 | 322 |
| `office_tenancy` | One named tenant or HQ / anything else | 221 / 222 | 221 / 222 |
| `industry_gfa` | GFA up to 7,500 / 7,500 to 20,000 / over 20,000 sqm | 611 goods or 612 services / 621 / 631 | 711 or 712 / 721 / 731 |
| `bank_hq` | Bank headquarters | 235 customer areas + 221 offices; split unclear: all 221, judgement | 238 |
| `restaurant_ad` | Standalone restaurant, by the AD TG sheet descriptions (W4) | (not a special case) | Fine dining 121 · family or casual sit-down 122 · clear fast food or quick service 123, no flag for these three. Café or juice bar: 122, judgement, alt 123. Drive-through: 123, judgement, alt 122. Type not clear: 122, judgement, alt 123. F&B inside a podium or mall stays in that retail or mall class (Rule Book Step 3) |
| `public_amenity` | Gym or club open to the public | 531 members' club, 532 single-sport centre | 632 sports club, 634 special sport centre, 631 social club |

   Codes and thresholds are from Rule Book Step 3, FRD E8 and, for `restaurant_ad`, the AD TG sheet Details tab. 122 is by seats and 123 by GFA, so the alternative class takes its quantity from its own ladder (Step 5). Industry with goods or services unknown goes to step 5 with only that band's two classes.
5. **Baseline lookup, then Gemini on a shortlist** (`workbook_baseline`):
   - **a. Exact class name (no call).** If the normalised wording equals the name of exactly one non-reserved, non-superseded base class in the RFP's rate-table version, that class is used, with `special_case_key = 'exact_class_name'`. The wording is normalised as B19 does it. The class names are normalised too, with their zone words removed ("Abu Dhabi City", "Al Ain City", "CBD", "Non CBD", "Others"). For example "Pharmacy" gives Dubai 831 and Abu Dhabi 831; "Marina" gives Dubai 523 and Abu Dhabi 624. Two or more matches skip to 5b.
   - **b. Shortlist (code).** Up to `CLASS_SHORTLIST_SIZE` (8, range 5–10) base classes from the RFP's rate-table version, without reserved or superseded classes. Code merges two ranked lists by reciprocal rank fusion (k = `CLASS_SHORTLIST_RRF_K`, 60, as B17a does):
     - trigram similarity of the wording to `class_name` and `class_description` (`ix_coefficient_class_name`);
     - vector similarity to the `class_description` pieces B17a already stores in `search_chunk` (`source_kind = 'class_description'`, `rate_table_version_id` = the RFP's version, one piece per class, rates never included). The line text embedded is its wording plus its first quote, in one `embed` call per batch (`purpose = 'embedding'`, B09). **The classes are never embedded again here.** This catches synonyms trigrams miss ("F&B outlet" and "restaurant").
     - If that version has no class pieces with an embedding (B17a not yet deployed, or its index not built), the shortlist is trigram only and nothing else changes. `rulebook.shortlist.vector_unavailable` is logged once per run, and no `embed` call is made.
   - **c. One batched call** (`terminology_mapping`, no tools, JSON only, temperature 0). Lines still without a class go together, up to `CLASS_BATCH_SIZE` (10) lines per call, all of one RFP and one manual. Each line goes as `{ "lineRef", "wording", "quotes", "candidates": [{ "code", "name", "description" }] }`, where `lineRef` is a short label made by code (`L1`, `L2` …). Only each candidate's code, name and Details description are sent: **never a rate, In share, factor, parking rate, variable value or the rate sheet** (README §3, rule never to bend). The answer is `{ "answers": [{ "lineRef", "classCode", "fits", "reason" }] }`. Each answer is checked against that line's own shortlist. A code outside it, an unknown `lineRef` or a missing line is rejected (metric `class_outside_shortlist_total`). Only the rejected lines are retried once, in a smaller call, and then treated as no fit (rule 6).
   - **d. One question, asked once.** Lines with the same wording, quotes and shortlist (for example the same use in two options) share one entry in the call and take the same answer.
   - **e. Answers kept across jobs.** Each line's answer is stored in `ai_answer` (B11), with `purpose = 'terminology_mapping'` and `cache_key` = SHA-256 of `{NAME}@{VERSION}` plus the canonical JSON of the line's wording, quotes and shortlist (codes, names, descriptions). Every line is looked up before any call; a hit is used, and that line is not sent. The key holds the shortlist content, not the version ID. So a rate publish that changes only rates still hits, while a changed class name or description, a changed wording or a prompt version bump misses and asks again. The class value stores the answering `llm_call_id` (from `ai_answer.llm_call_id` on a hit).
   - **f. A recalculation makes no call** (B13b, W §10.3). A line with a stored answer uses it. A line with none takes the top shortlist candidate as in rule 6, with the `nearest_class` flag and the detail "Class chosen without the AI during recalculation. Check it, or set it with Fix." This happens when its wording or shortlist changed after the last processing run.
6. **No class fits** (`fits = false`, or rejected twice): the nearest class (Gemini's pick, else the top shortlist candidate), `matched_by = 'workbook_baseline_nearest'`, flag `nearest_class` naming the class used (FR-CM-05).
7. Wording that cannot be read at all: no class is invented; `rate_class_id = null`, flag `missing_value` "Class not found for this use. Set it with Fix." The line is left out of the totals until mapped and the result is provisional (FRD E8 failure case, rule below).

**After the class**
8. Zone variant: `variant_for(version, manual, base_class_no, rfp.rate_zone, bedrooms_per_unit)`; Dubai and one-row classes need no zone. Never by suffix letter (W §8.1).
9. Superseded classes are never matched. A correction, rule, dictionary entry or client line that names one (Dubai 711, 712, 713 → 701; 311 → 301, from `superseded_by_rate_class_id`) gets the replacement and a `superseded_class` flag naming both.
10. Judgement calls (FR-CM-04, Rule Book Step 7: 721 vs 722, 421 vs 701, 112 vs 116 or 115, 111 vs 112, bank HQ split, plus W4 and hotels with no stars): `is_judgement_call = true`, `alt_rate_class_id` = the other class, exactly one `judgement_class` flag titled "{class} or {alt}" (AC-CM-04). B05/B13a show the trips both ways. A clear match raises nothing.
11. Al Ain (W1): when `rfp.rate_zone = 'al_ain_city_non_cbd'`, the emirate is Abu Dhabi (not RAK) and the zone came from detection, a line in base class 114, 115, 123, 235, 311, 312, 313, 321 or 322 gets `zone_unclear` with `alt_rate_class_id` = its Al Ain CBD variant.
12. For each judgement flag, `clarifications.ask` once (`question_key` `judgement_class:{line_id}`), FR-AC-02.
13. Then call `check_possible_duplicates(rfp_id)` (B11).

**Step 4: unit and quantity (W §8.4, FR-QR-01, Rule Book Step 4)**
14. The unit comes from the class variant's `rate_variable` (the TG sheets), never from code. The same use can need GFA in Dubai and units in Abu Dhabi.
15. Variable → line field: GFA → `line.gfa`; GLA → `line.gla`; site area → `line.site_area`; total area → `line.total_area`; fuel positions → `line.fuel_positions`; bays, taxi bays, parking spaces, berths, seats, beds, doctors, students, invitees, residents, bedrooms → the field of the same name. "Unit": Abu Dhabi apartments → `line.units.<type>`; hotels → `line.rooms`; hotel apartments → `line.keys`; villas (Dubai) → `line.units`.
16. Abu Dhabi apartments become one line per type (311 studio/1BR, 312 2BR, 313 3BR+); Abu Dhabi villas one line per bedroom variant where the zone splits at 4 bedrooms. New lines share `wording_field_value_id`; on a re-run they are found again by wording and class, not created twice.

**Step 5: Plan B ladders (FR-QR-02, Rule Book Step 5).** Stop at the first rung that fills. Rung 1 is stated. Assumed values: `basis = 'assumed'`, `driven_by = 'plan_b'`, score 30, band `low` (B10b), flag `plan_b_assumption` with the rung and inputs.

| Ladder (`plan_b_ladder`) | Rungs |
|---|---|
| `gfa` | 1 GFA per use stated in a text document · 2 remainder of a stated total (B11 derived) · 3 area calculation sheet in the drawings, per use or A + B + C + D · 4 only a maximum or permissible GFA: use the maximum (assumed) · 5 plot area × FAR (assumed; 3,169 × 3.65 = 11,568 sqm) · 6 BUA − parking area (assumed); planning GFA (A + D) only: use it, flagged as understating trips · 7 nothing: **missing information flag** `no_gfa_or_units` |
| `units` | 1 unit count by type in a text document · 2 unit schedule on the area calculation sheet · 3 floor-plan count, per floor × floors (B11), assumed · 4 unit mix or sizes in the brief, assumed · 5 Abu Dhabi apartments with only GFA: units = GFA ÷ 107, split 50/40/10, assumed · 6 villas or townhouses with only a plot schedule: one unit per villa plot · 7 nothing: **missing information flag** `no_gfa_or_units` |
| `bedrooms` | 1 from the typology (maid, guest, driver rooms excluded) · 2 only unit counts: villa 5, townhouse 3, assumed |
| `students` | 1 design capacity (approved TIS, licence, client figure; never enrolment) · 2 Abu Dhabi only: GFA ÷ 10 (school), ÷ 6 (nursery, kindergarten), assumed. Never from classrooms. Dubai schools are by GFA |
| `doctors` | 1 stated · 2 consulting rooms on the layout, assumed · 3 GFA ÷ 60, assumed |
| `fuel_positions` | 1 stated · 2 dispensers × 2 sides (derived) |
| `ratio` | Rooms (GFA ÷ 60 for 3-star and below, ÷ 90 for 4-star and above), keys (÷ 110), seats (÷ 3, or chairs counted on the layout), beds (÷ 150): rung 1 stated, 2 counted on drawings, 3 ratio; rungs 2–3 assumed |

17. Splitting a total with no use mix: ground-floor retail in a residential tower gets 5% of the total GFA, or the RFP's cap ("not to exceed 5%") as the worst case, assumed and flagged; a mall takes the whole GFA unless the RFP shows a split (Rule Book Step 5).
18. Plot-level figures (rungs 4 and 5) go to the one line still without GFA after the stated lines are taken off. More than one line still without a figure: each of them gets a `no_gfa_or_units` flag. Open: reported.
19. Ratios and defaults come from the setting `plan_b_ratios`, never code (W §8.4). Keys read: `abuDhabiMix { studio1Bed, twoBed, threePlus }` (edited on S15a), `apartmentGfaPerUnit { studio1Bed, twoBed, threePlus, average }`, `podiumRetailPct`, `sqmPerStudent { school, nursery }`, `sqmPerRoom { hotel3StarAndBelow, hotel4StarAndAbove, hotelApartmentKey }`, `sqmPerSeat`, `sqmPerBed`, `sqmPerDoctor`, `bedroomsWhenOnlyUnits { villa, townhouse }`. B04 seeds them with the Rule Book values.
20. Every derived or assumed quantity is a `field_value` with `field_value_input` rows for its inputs and a `derivation_explanation` ("GFA 21,400 sqm ÷ 107 = 200 units; 50% studio/1BR = 100"). Multiplications and divisions use `Decimal`; unit counts are not rounded (the workbook keeps decimals on lines).
21. Flag `plan_b_assumption` when the GFA rung is 4 or lower, the units rung 3 or lower, or any assumed bedroom, student, doctor or ratio value (W §10.1, Rule Book Step 7).

**Missing information (FRD 1.1 FR-QR-03, AC-QR-03).** The run never stops. Each gap is one blocking `review_item` with `kind = 'missing_input'`, its specific `reason`, `field_key` = the missing line field, `resumes_at_step = 4`, the line and development set. The line keeps `no_of_units = null` (or `rate_class_id = null`), so B05 gets only the other lines (B05 takes lines with class and quantity set). The totals and the level are calculated from the remaining lines and marked provisional: B05 stores `calculation.is_provisional = true`, and B13a returns `result.provisional` and `result.leftOut` (B13a rule 5). Other developments calculate as usual. The engineer gives the value with Fix (B13b); the RFP recalculates from step 4 and the flag closes as Fixed. No other missing quantity raises this flag (AC-QR-03).

| Reason | When |
|---|---|
| `no_gfa_or_units` | The GFA or units ladder reaches its last rung |
| `bua_without_parking` | Only BUA, with no parking area shown and no planning GFA |
| `marina_without_berths` | A marina line with no berth count |
| `dubai_hotel_rooms_only` | Dubai manual, hotel class (411–414, 421) with only rooms or keys |
| `missing_value` | A class that cannot be found (rule 7), or another value the line needs that no rung gives |

`no_default_manual` (B12a, step 1) is the one exception: that development gets no trips and no level until the flag is resolved.

**Client TG table (W §8.5).** For each fact group from a `client_tg_table` page, one `client_tg_line` (`line_no`, `client_line_text`, `client_class_code`, `client_quantity`, `field_value_id`). Match it to our line by plot, use family and wording similarity:
- `same`: our class and quantity agree (B11 tolerance);
- `changed`: class or quantity differ (a superseded client class such as 711 is `changed`, with the `superseded_class` flag);
- `added`: a client line we have no line for, flagged `other` "The client's table has a use the documents did not give". Open: reported (the enum's meaning of `added` is not written down);
- `not_in_client_table`: our line with no client line ("added by us", W §8.5), `client_line_text` empty.
Our class and number are always our own; the client table never sets them.

**Dictionary seed (FR-EX-04; README §5 BQ34).** Common wordings, synonyms and alternative names are mapped to classes before the first RFP, so level 3 answers them with no tokens. B04 (Done) seeded no dictionary, and B19 adds only editing, so this session owns the seed.
- Command: `python -m app.seed.dictionary --file seed/dictionary/land_use_aliases.csv [--dry-run]`. Run it after `app.seed.reference` (B04) at installation and in the CI database setup. It can be run again: it creates what is missing and skips what exists.
- File: `seed/dictionary/land_use_aliases.csv`, with columns `manual_code`, `wording`, `class_code`, `note`. A wording that applies to both manuals has one row per manual, each with that manual's own class.
- Validation, all or nothing (any error means nothing is written; issues listed as `{ row, column, message }`):
  - the manual exists;
  - `class_code` is a base class number of a non-reserved, non-superseded class in the manual's published version;
  - the wording is normalised as in B19, with no duplicate (manual, normalised wording) in the file;
  - **a wording whose use family (B11 `use_family`) is decided by a special case in rule 4 is refused.** These families are retail, shop, mall, supermarket, hypermarket, hotel, serviced or branded residence, villa, townhouse, office, industry, bank, gym, pool, club, Abu Dhabi restaurant and café, and Abu Dhabi apartments (split by type, rule 16). A seeded entry must never cut a rule-book case short. An engineer can still add such an entry later in B19, knowingly, because FR-CL-10 puts the dictionary above the baseline.
- Rows written: `land_use_alias` with a new `entry_key`, `version_no = 1`, `kind = 'wording'`, `business_code` `DI-001` onward in file order, `status = 'active'`, `valid_from` = seed time and `note` from the file. For an Abu Dhabi class with zone variants, `rate_class_id` is its first variant row (`-A`). Step 3 always takes `base_class_no` from it and picks the zone variant with rule 8. The natural key is (manual, `wording_normalized`, any version): an existing row, even a retired one, is skipped and never brought back (as in B04). B19's `land_use_alias_code_seq` starts after the highest seeded code.
- One `audit_entry` per seed run (`action = 'dictionary_seeded'`, rows per manual, rows skipped).
- **Starter content.** This is reference vocabulary, not RFP data. Codes are taken from the two TG workbooks (Weekday sheets); TrafQuest reviews the list (BQ34). "—" means no entry for that manual. Exact class names (for example "Pharmacy", "Library") need no row, because rule 5a finds them.

| Wordings (one row each) | Dubai (RTA) | Abu Dhabi (ITC) |
|---|---|---|
| petrol station, fuel station, filling station, service station, gas station | 131 | 131 |
| car wash | 325 | — |
| furniture store, furniture showroom | 141 | 141 |
| electronics store, electronics showroom | 142 | 142 |
| car showroom, vehicle showroom, car dealership | 147 | 144 |
| government office, government building, administrative building | 211 | 211 |
| post office, courier office | 231 | 231 |
| embassy, consulate | 234 | 234 |
| nursery, child care, childcare centre, day care | 301 | 511 |
| private school | 315 | 515 |
| university, college, higher education institute | 321 | 521 |
| driving school, driving institute | 323 | 523 |
| museum | 332 | 533 |
| art gallery, exhibition gallery | 332 | 532 |
| jumma mosque, friday mosque | 333 | 534 |
| local mosque | — | 535 |
| cinema, theatre | 511 | — |
| public park, park | 521 | 621 |
| beach | 521 | — |
| marina | 523 | 624 |
| zoo | 524 | — |
| golf course | 534 | — |
| warehouse, storage warehouse | 613 | 713 |
| residential apartments, residential building, apartment building | 701 | — |
| labour camp, labour accommodation, workers accommodation | 731 | 332 |
| staff accommodation, company accommodation | 732 | 331 |
| hostel | — | 333 |
| farm house | — | 324 |
| wedding hall | — | 615 |
| police station | — | 236 |
| fire station | — | 237 |
| souk | — | 117 |
| fish market, vegetable market | — | 116 |
| government hospital | 811 | 811 |
| private hospital | 812 | 812 |
| government clinic | 821 | 821 |
| private clinic, polyclinic | 822 | 822 |
| pharmacy | 831 | 831 |
| bus station, bus terminal | 911 | 911 |
| multi-storey car park, parking building | 921 | — |
| taxi stand | — | 921 |

   Class 921 is "Multi-storey Car Parking" in Dubai but "Taxi Stand" in Abu Dhabi, so the same wording must never be copied across manuals by code. The seed test checks each row's class name.

## Data
**Reads:** `land_use_line`, `field_value`, `fact`, `coefficient` (class name, description, variable and zones only: rates are read by B05, never here), `rate_class`, `rate_variable`, `land_use_alias`, `search_chunk` (`class_description` pieces, rule 5b), `ai_answer` (rule 5e), `setting`, `rule`/`rule_version`, `rfp`.
**Writes:** `land_use_line` (columns above), `field_value` (`line.class`, quantities) + sources + inputs, `client_tg_line`, `fact.outcome` (`excluded`), `review_item`, `ai_answer` (rule 5e), `land_use_alias` (seed command only).

**Migration `b12b_line_class_extras`:**

| Table.column | Type | Null | Notes |
|---|---|---|---|
| `land_use_line.alt_rate_class_id` | uuid | YES | FK `rate_class.id` ON DELETE RESTRICT; the other class of a judgement call or the other zone variant |
| `land_use_line.special_case_key` | varchar(40) | YES | The rule-book case that decided the class |

- Index `ix_land_use_line_alt_rate_class_id` on `(alt_rate_class_id)` (FK).
- Downgrade drops the index and both columns.
- `matched_by` keeps the DB enum: special cases, the exact class name and the shortlist are `workbook_baseline`, told apart by `special_case_key` (a rule-4 key or `exact_class_name`) and `llm_call_id`.
- No migration for `ai_answer` (B11 creates it) or `search_chunk` (B02b creates it, B17a fills it).

**Seed:** `seed/dictionary/land_use_aliases.csv` through `python -m app.seed.dictionary` (Dictionary seed above).

**Config:** `CLASS_SHORTLIST_SIZE=8`, `CLASS_SHORTLIST_RRF_K=60`, `CLASS_BATCH_SIZE=10`.

## API
None. Service functions:
- `app/pipeline/rulebook/step3.py::run_step_3(ctx)`, `step45.py::run_steps_4_5(ctx)`, `client_table.py::compare(ctx)`: stage `E` steps `step_3`, `step_4_5`, `client_table`.
- `app/services/classes/special_cases.py::match(line, manual) -> SpecialCase | None` (pure, table above). B17b's teach preview may call it.
- B13b reruns from step 3 or 4 through these functions.

## Background jobs
- Inside the pipeline job, after B12a. Each step writes in one transaction. Shortlist answers are kept in `ai_answer` (rule 5e), written in their own short transaction right after each call, so a retry, a late-document run and a recalculation never pay twice for the same question.
- Progress: `current_step = 'rule_book_step_3'` / `'rule_book_step_4_5'`, `progress = { linesDone, linesTotal }`.
- Shortlist calls retry through B09; if they still fail, the line gets the nearest class and the `nearest_class` flag, so the run continues.

## Errors
None of its own. Missing information is a `missing_input` flag, not an error.

## Security and audit
- Worker only; scoped by `rfp_id`. The shortlist prompt holds wording and quotes of one RFP and reference descriptions. It never holds a rate, share, factor or parking value, or the rate sheet (rule 5c). `ai_answer` rows are read only for their own RFP.
- `audit_entry` per line: class and what set it (alias, rule version, special case, model, nearest), quantity with basis, ladder and rung (FRD E8 and E9 data); each missing information flag with its reason and the line left out.
- Never logged: wordings, quotes, quantities.

## Scale and performance
- 3 to 30 lines. Most are decided by levels 1 to 4 or the exact name with no call. The rest take **0 to 3 batched calls** (10 lines each) and at most 3 `embed` calls, instead of one call per line. A late-document run or recalculation asks only about lines not yet answered (rule 5e). Under 60 seconds at 50 pages.
- Each line sends at most 8 candidates (code, name, description), a few hundred tokens, never the 73 Dubai or 162 Abu Dhabi classes and never any rate.
- Queries: trigram on `ix_coefficient_class_name`; aliases on `ix_land_use_alias_manual_id_wording_normalized`; class pieces by `ix_search_chunk_reference` filtered by version (about 70 to 160 rows, exact cosine); answers by `uq_ai_answer_rfp_id_purpose_cache_key`.

## Observability
- Logs: `rulebook.step3.done` (`rfp_id`, `job_id`, `request_id`, lines by `matched_by`, judgement calls, nearest), `rulebook.step45.done` (rungs used, missing information by reason, lines left out).
- Logs also: `rulebook.shortlist.vector_unavailable` (once per run), `rulebook.shortlist.calls` (lines asked, lines reused from `ai_answer`, calls, lines per call). `seed.dictionary.done` (rows per manual, skipped, issues).
- Metrics: `class_matched_total{matched_by}` (with `special_case_key = exact_class_name` counted apart), `class_shortlist_calls_total`, `class_shortlist_lines_per_call`, `ai_answer_reuse_total{purpose,result}`, `class_outside_shortlist_total`, `plan_b_rung_total{ladder,rung}`, `missing_input_raised_total{reason}`, `client_tg_result_total{result}`.

## Tests
- **Unit:** every row of the special-case table, both manuals; industry bands at 7,500 and 20,000; villa at 800 sqm; each ladder rung including 512,362 − 2,185 and 3,169 × 3.65; GFA ÷ 107 with the 50/40/10 split; settings change the ratios; superseded 711 → 701.
- **Integration:** a shortlist answer outside the list is rejected and the line flagged `nearest_class` (fake `InferenceClient`); a residents-only gym is excluded but listed; each gap writes one blocking `missing_input`, leaves that line out of the totals, marks the result provisional, and the run completes with the other lines and developments calculated; Al Ain line in class 115 gets `zone_unclear` with the CBD variant as alt; a re-run keeps an engineer class.
- **Class order and tokens** (fake `InferenceClient` that counts calls and records parts):
  - Order: a wording with a correction, a taught rule, a dictionary entry and a special case each stops at its own level, with zero calls; "Pharmacy" is decided by the exact class name with zero calls; "podium retail" in the dictionary seed file is refused.
  - Same wording, two manuals: "university" gives Dubai 321 and Abu Dhabi 521; the zone variant comes from rule 8, never from the alias.
  - Shortlist: with class pieces embedded for the version, a Dubai synonym that trigrams rank below 8 ("F&B outlet") reaches the shortlist; with no pieces (B17a absent), the shortlist is trigram only, no `embed` call is made, and one `vector_unavailable` log is written.
  - Batching: 23 unresolved lines make 3 calls (10, 10, 3); two lines with the same wording, quotes and shortlist are sent once and take the same class; one bad `lineRef` causes a retry of that line only.
  - No rates sent: across every recorded call, no `coefficient_rate`, In share, factor or parking value of the rate-table version appears in any part (`test_no_rate_sent_to_model`).
  - Reuse: a late-document run asks only for the new line; a rate publish that changes only rates still hits; a changed class description misses and asks; a recalculation from step 3 makes zero calls, uses stored answers, and gives a line with no stored answer the top candidate and a `nearest_class` flag.
- **Dictionary seed:** loads on the sanitised B04 seed and writes the starter rows; a second run writes nothing; an unknown, reserved or superseded class code, a duplicate wording or a special-case family fails the whole file with nothing written; each row's class name is checked against the expected name (Dubai 921 "Multi-storey Car Parking", Abu Dhabi 921 "Taxi Stand"); a retired entry is not brought back.

| AC ID | Test |
|---|---|
| AC-CL-10 | `test_ac_cl_10_audit_names_deciding_level`: a class set by a correction, a taught rule, the dictionary and the baseline in turn; each `audit_entry` names that level and, for a rule, its `rule_version_id` |
| AC-CM-01 | `test_ac_cm_01_retail_access`: street access 116 (Dubai) and 115 (Abu Dhabi); mall entrance 112; the case recorded |
| AC-CM-02 | `test_ac_cm_02_ad_restaurants`: fine dining 121, casual restaurant 122 and fast food chain 123 with no flag; café 122 and drive-through 123 each with one flag naming 122 and 123 (differs from the FRD text, W4) |
| AC-CM-03 | `test_ac_cm_03_residents_only`: residents-only gym excluded; public gym its own line |
| AC-CM-04 | `test_ac_cm_04_one_flag_two_classes`: clear match no item; each judgement call one flag naming both |
| AC-CM-05 | `test_ac_cm_05_nearest_class`: no class fits, nearest used and flagged |
| AC-QR-01 | `test_ac_qr_01_unit_from_sheet`: unit from the rate table; stated beats derived beats assumed |
| AC-QR-02 | `test_ac_qr_02_ladder_rung`: missing GFA filled from rung 4, rung and assumption stored, flag raised |
| AC-QR-03 | `test_ac_qr_03_four_missing_flags`: each of the four cases raises one flag with its specific reason, the run completes, and the result is provisional until the value is given; no other gap raises one |

- **Fixtures:** lines and values built by code on invented developments; recorded shortlist answers; a client TG table fact set.

## Out of scope
Trips and levels (B05). Flag payload, trip effects, Low flags, `result.provisional` and `result.leftOut` (B13a). Assumption email items and replies (B14). Class and quantity changes (B13b). Dictionary and rule editing (B19, B16).

## Done
- [ ] README §7 checklist
- [ ] No class code, threshold or ratio in code that is not in Rule Book Step 3, 5 or the TG sheets (reviewed line by line)
- [ ] A shortlist answer outside the list is never accepted (test)
- [ ] No rate or rate-sheet value is ever sent to the model (test); shortlist calls are batched and never repeated for an answered line (tests)
- [ ] Dictionary seed file and command in place, run in CI setup, starter list reviewed by TrafQuest or noted open in the PR (BQ34)
- [ ] `plan_b_ratios` keys agreed with B04's seed

## As built (G6, 21 December 2026)
- Class order: engineer correction, taught rule, dictionary (as of `dictionary_as_of`), rule-book special case, exact class name, then the shortlist. Audit names the deciding level.
- The shortlist is trigram only for now: `search_chunk` has no class-description `source_kind` or `rate_table_version_id`, and `LlmPurpose` has no `embedding`. Vectors are used once B17a builds them; until then one `vector_unavailable` log per run.
- Shortlist answers are stored in `ai_answer` per question (wording, quotes, candidates) and reused; batches of up to 10 lines; a code outside the shortlist is refused and the line retried alone once.
- Abu Dhabi restaurants: fine dining 121, casual 122, clear fast food 123; café, juice bar and drive-through flagged with both classes (W4).
- Abu Dhabi apartments split into 311, 312 and 313 lines (`special_case_key` ending `:split`); step 3 skips split lines, so a re-run keeps three lines and asks nothing.
- `assumption_flag` is a generated column; code sets only `quantity_basis`.
- Migration 0012: `land_use_line.alt_rate_class_id` (FK, indexed) and `special_case_key`.
- Dictionary seed: `seed/dictionary/land_use_aliases.csv` (98 rows), command `python -m app.seed.dictionary [--file] [--dry-run]`, all-or-nothing, run twice in CI. It refuses only generic family wordings (decided by special cases); audit CREATE with reason `dictionary_seeded`. BQ34 review still open.
- Settings added: `class_shortlist_size` 8, `class_shortlist_rrf_k` 60, `class_batch_size` 10.
