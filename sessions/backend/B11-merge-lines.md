# B11 Merge facts into land-use lines

**Branch:** `feature/be-b11-merge-lines` · **Depends on:** B10b (start on hand-written facts after B02b) · **Status:** see [README](README.md) §2

## Goal
Pipeline stage D. Turn every checked fact of an RFP into land-use lines with one line per use, never two lines for the same use. Each field of a line gets one resolved value with all its sources, and conflicts are marked, never chosen in silence. Every fact ends with exactly one outcome, so nothing is lost or counted twice. This is the stage with the most risk (W §19.2): one duplicate can move the study level (W §17).

## FRD IDs and workflow sections
- FR-EX-03, FR-EX-04 (one line per use; class mapping itself is B12b), FR-EX-06 (agreement part and caps, through the B10b scorer), FR-MD-05 (lines stable across re-runs), CR-02 (workbook sources as `sheet!cell`).
- AC-EX-03, AC-EX-04 (the line half), the E4 corner cases "two documents give different areas" and "each use becomes its own line".
- W §7 in full (7.1 to 7.7), §10.1 (`cross_doc_conflict`, `possible_duplicate`, `not_traceable`, `ocr_mismatch`), §10.5, §17. BQ2.

## Depends on
| Session | What this session uses |
|---|---|
| B02b | `fact` with `outcome` (`fact_outcome`: `used`, `supports`, `conflict`, `superseded`, `total_or_part`, `excluded`, `rejected`, `context`) and `land_use_line_id`; `field_value`, `field_value_source` (with `sheet_name`, `cell_ref`, nullable `page_no`), `field_value_input`, `land_use_line`, `rfp_development`, `calc_option`. |
| B10a | Fact columns `page_type`, `processing_run_no`, `prompt_rule_versions`; `raise_item`. |
| B10b | `check_status`, `value_converted`, fact parts, `score_value`, `band_for`. |
| B09 | `InferenceClient` for the pair check (`llm_purpose = 'merge'`). |
| B16 | `rules.active_for(stage="merge", type="preferred_source", scope)` (exact rules, run in code). Empty until B16 is Done. |
| B05 | Only in tests: the calculation engine for the W §17 trip check. |

## Inputs and outputs
- **In:** all facts of the RFP. New facts have `outcome IS NULL`; facts from earlier runs keep their outcome and line.
- **Out:** `land_use_line` rows (wording, existing or proposed, phase, option, key; class and quantity are left to B12b), `field_value` + `field_value_source` + `field_value_input`, development-level values (plot area, FAR, permissible and total GFA), `fact.outcome` and `fact.land_use_line_id`, flags.

## Rules
**Step 1: copies and old revisions (W §7.1)**
1. Same file hash: already one document (B06a). Nothing to do.
2. Same page in two files (same normalised page text, SHA-256 of `text_content`): keep the facts of the first document by upload order; the copies get `supports` and become extra sources.
3. Same `attributes.drawing_number` in several documents: the latest by `revision`, then `document_date`, wins. Older facts get `superseded`. If the order cannot be told, keep both and let step 4 treat any difference as a conflict.

**Step 2: group facts about the same use (W §7.2)**
4. Key per fact: `development | plot | building | phase | option | existing-or-proposed | use`.
   - Text parts are lower-cased, trimmed, with spaces and dashes removed ("Tower-A" = "tower a").
   - Existing-or-proposed: `existing` and `approved` → `existing`; `proposed` and `permissible` → `proposed` (Rule Book Step 2: existing comes from the last approved TIS).
   - `use` is the use family from `app/services/merge/use_family.py`: a word table in code (residential, retail, office, hotel, hotel_apartment, restaurant, school, nursery, clinic, hospital, gym, pool, mosque, warehouse, industry, parking, park, marina and so on). Level words (ground floor, G/F, GF, podium) are removed and kept as attributes, so "G/F shops", "Retail (Ground Floor)" and "podium retail" meet. Unknown wording keeps its normalised text.
5. Facts with no use (location, plot, structure, project identity) do not form lines. Plot area, FAR, permissible GFA and totals without a use become development-level values (step 3).
6. Case table:

| Case | Result |
|---|---|
| Keys equal | Same line |
| Only a missing part differs (one fact names no building) and exactly one line fits | Same line |
| Different plot, phase, option or existing/proposed | Different lines, even if the class would be the same |
| Two named tenants or towers, each with its own area | Different lines |
| Unclear (below) | Ask Gemini with both quotes |
| Gemini `unsure` | Same measure and same value within tolerance: one line. Otherwise two lines. Always flag `possible_duplicate` |

7. Unclear means: everything but `use` is equal and either the families are equal but the wording differs beyond level words, or the families differ and `rapidfuzz.token_set_ratio ≥ MERGE_SIMILAR_WORDING_MIN` (70), or one family is unknown; or a missing part fits more than one line.
8. Pair check (`merge` prompt, no tools, JSON only): input is the two wordings, quotes and places, never pages. Output `{ "answer": "same" | "part_of" | "different" | "unsure", "reason": "…" }`; a missing reason is invalid JSON (retry once, then `unsure`). `part_of` makes the containing fact a total for step 3.
   - **Answers are kept across jobs in `ai_answer`** (Data below), never only in the job checkpoint. The `cache_key` is the SHA-256 of `merge@{VERSION}` plus the canonical JSON of exactly what is sent: the two wordings, quotes and places, as a pair sorted by fact ID. Before calling, the stage reads `ai_answer` for (`rfp_id`, `merge`, `cache_key`); a hit is used as the answer and no call is made. So a retry, a late-document run or a re-run asks Gemini only about pairs it has not seen. A prompt version change gives a new key, so old answers are not reused under a new prompt.
   - A valid answer is written in its own short transaction right after the call, as B09 does for `llm_call`. A stage that rolls back still keeps what it paid for. Only answers that passed the schema are stored; an `unsure` that came from a failure (rule 6) is not stored, so the next run asks again.
   - **Recalculation from `merge` (B13b, W §10.3) calls no AI.** It uses `ai_answer` hits. A pair with no stored answer is treated as `unsure` (rule 6: one line if the same measure and value agree within tolerance, otherwise two, and always flagged `possible_duplicate`), and no call is made.
   - `ai_answer` rows belong to their RFP and are never read for another RFP.
9. **Never group by class code** (W §7.2). Classes do not exist yet at this stage; B12b must not merge lines either.

**Step 3: totals and parts (W §7.3, Rule Book Step 5 GFA rung 2)**
10. A fact with `covers = total_of_several` never becomes a line on its own when its parts are known. It gets `total_or_part`.
11. Total plus some uses: when exactly one use of the same plot has no value for that measure, it gets the remainder as a derived value (`driven_by = 'derivation'`, `basis = 'derived'`, inputs = the total and each part, `derivation_explanation` "Total 512,362 sq ft − retail 2,185 sq ft = residential 510,177 sq ft"). With more than one use left, no remainder is made; B12b's ladders handle them.
12. All parts given: their sum must equal the total within tolerance. Sum above the total: flag `possible_duplicate` on the total. Sum below with no use left for the remainder: flag `other` "Parts add up to {sum} sqm; the stated total is {total} sqm". Open: reported (no `sum_mismatch` reason in the enum).
13. Dubai area calculation letters: trip GFA = A + B + C + D as a derived value with four inputs; E (parking) is left out (W §6.2, Rule Book Step 4). Planning GFA stays its own measure. Which GFA is used is B12b's ladder.
14. `per_floor` × `attributes.floor_count`, and `per_unit` × the line's unit count, are multiplied in code with `Decimal` and stored as derived with their inputs. A `per_floor` fact with no floor count stays a fact (`total_or_part`) and B12b flags the gap.
15. `maximum_allowed`, `plot_area`, `far`, `permissible_gfa` and plot totals become development-level values (`field_key` `development.permissible_gfa`, `development.plot_area`, `development.far`, `development.total_gfa`) with outcome `total_or_part`. B12b uses them for ladder rungs 4 and 5.

**Step 4: one value per field (W §7.4)**
16. Each field of a line is resolved on its own: `line.wording`, one key per measure (`line.gfa`, `line.bua`, `line.gla`, `line.planning_gfa`, `line.parking_area`, `line.units`, `line.units.<unit_type>`, `line.bedrooms`, `line.rooms`, `line.keys`, `line.seats`, `line.students`, `line.doctors`, `line.berths`, `line.fuel_positions` …), and one per attribute (`line.street_access`, `line.star_rating`, `line.tenant_name` …). Only the same measure is compared: GFA against BUA is two fields, not a conflict.
17. Precedence ladder (FR-EX-03, Rule Book "rule of thumb"):
    1. Engineer's value on this RFP: a current `field_value` with `driven_by` in (`engineer_override`, `chat_correction`, `professional_figure`, `client_reply`). It is never replaced.
    2. Value stated by the client (`basis = 'client_stated'`).
    3. Value derived from stated values (`derived`).
    4. Assumed value (B12b).
    Active `preferred_source` rules reorder sources inside levels 2 to 4 only, and the value stores `set_by_rule_id` and version.
18. Tolerance: areas agree when `|a − b| ≤ max(0.5% × max(a, b), 1 sqm)` (`MERGE_TOLERANCE_PCT`, `MERGE_TOLERANCE_MIN_SQM`, W §7.4 [Proposed]); counts, ratios and percents must be equal.
19. Same value within tolerance: one `field_value` (`value_kind = 'stated'`), one `field_value_source` per fact, the first in search order `is_chosen`; the others get `supports`; agreement part 100.
20. Different values: `value_kind = 'conflict'`, one source per option (`option_index` 0, 1 …), calculate with the first in the **search order**, flag `cross_doc_conflict`, cap the score (B10b). The run does not stop (W §7.4). The other facts get `conflict`.
21. Search order (Rule Book Step 4, W §7.4): `area_statement` (with workbook schedules and brief tables) and `unit_schedule` → `area_calculation` → a document of kind `prior_tis` → `letter_or_email` → `brief_text` → `floor_plan` → `client_tg_table`. Inside one rank: the newer `document_date`, then the later upload.
22. A fact with `attributes.supersedes_reference` naming the other document ("this supersedes our letter of …"): use it, mark the other `superseded`, still flag `cross_doc_conflict` (W §7.4). "Retail is now about 650 sqm" is not a supersede statement.
23. Every field value gets its score from `score_value` (B10b). A value with a `not_traceable` source gets the flag `not_traceable`; one with an `ocr_mismatch` source gets `ocr_mismatch` with both readings in the detail. One problem, one flag (W §10.1): if a value already has `cross_doc_conflict`, the other reasons go into that flag's `reasons`.

**Step 5: outcomes and automatic checks (W §7.5)**
24. Outcomes: `used` (chosen source on a line), `supports`, `conflict`, `superseded`, `total_or_part`, `rejected` (`check_status = 'rejected'`), `context` (no number: helps class, location or structure; attached to the line when it has a use). `excluded` is set later by B12a (phase not studied) and B12b (residents-only).
25. Checks before stage E, in the same transaction:
    - Facts in = facts with an outcome. A gap is a bug: the stage fails with `MERGE_INVARIANT`, nothing is written.
    - No fact is the chosen source on two lines.
    - Sum of line GFA per development is not more than a stated total GFA plus tolerance; otherwise `possible_duplicate`.
26. `check_possible_duplicates(rfp_id)`: two lines with the same class, plot and quantity raise `possible_duplicate`. Classes come in B12b, so B12b calls it after class matching.

**Lines and developments**
27. Every line needs `rfp_development_id` and `calc_option_id`. On the first run the stage creates one provisional development ("Development 1", `plot_scope = 'single_plot'`) and one `calc_option` per option label ("Option 1" when none). B12a splits or joins developments and moves lines; line IDs never change.
28. `land_use_line`: `rfp_wording` (the wording of the first source in search order), `wording_field_value_id`, `is_existing`, `phase_label`, `merge_key`, `line_no` in order of first appearance.

**Late document or re-run (W §7.7, BQ2)**
29. Earlier facts keep their outcome and line. Only facts with `outcome IS NULL` are grouped, first against existing lines by `merge_key`, then with each other. Lines are never rebuilt from zero.
30. A new fact that agrees becomes an extra source (`supports`); one that disagrees makes the field a conflict.
31. If the field holds an engineer's value (rule 17.1), the new fact is added as a source but never chosen, and a `cross_doc_conflict` flag says "New document says {new}. Your value is {current}." (W §7.7).
32. A changed field writes a new `field_value` and sets `is_current = false`, `superseded_by_id` on the old one; history is kept. The stage returns the IDs of changed lines; B13a reopens only their flags.

## Data
**Reads:** `fact`, `source_document` (`kind`, `document_date`, upload order), `document_page` (text hash), `field_value` (current engineer values), `rule`/`rule_version` (B16), `setting`.
**Writes:** `ai_answer` (pair-check answers, rule 8), `land_use_line`, `rfp_development` and `calc_option` (provisional), `field_value`, `field_value_source` (`source_document_id`, `document_page_id`, `block_no`, `page_no` or `sheet_name` + `cell_ref`, `section`, `quote`, `model_reading`, `value_numeric`, `precedence`, `option_index`, `is_chosen`), `field_value_input`, `fact.outcome`, `fact.land_use_line_id`, `review_item` (through `raise_item`).

**Migration `b11_merge_keys`:**

| Table.column | Type | Null | Notes |
|---|---|---|---|
| `land_use_line.merge_key` | varchar(400) | YES | The step 2 key; late facts match on it |
| `field_value_source.fact_id` | uuid | YES | FK `fact.id` ON DELETE RESTRICT; the fact behind the source (W §10.5 chain) |

- Index `ix_land_use_line_rfp_development_id_merge_key` on `(rfp_development_id, merge_key)`.
- Index `ix_field_value_source_fact_id` on `(fact_id)`.
- Downgrade drops both indexes and columns.

**Migration `b11_ai_answer`** (new table, domain `extraction.py`). B11 creates it, and B12b also uses it for class picks. It stores validated model answers, so the same question is never paid for twice on one RFP (README §3 "AI token budget"):

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | uuid | NO | PK, `uuidv7()` |
| `rfp_id` | uuid | NO | FK `rfp.id` ON DELETE CASCADE |
| `purpose` | `llm_purpose` | NO | `merge` (B11) or `terminology_mapping` (B12b) |
| `prompt_version` | varchar(80) | NO | `{NAME}@{VERSION}`, as in `llm_call` |
| `cache_key` | char(64) | NO | SHA-256 of the prompt version and the canonical JSON of the inputs sent |
| `answer` | jsonb | NO | The validated answer, for example `{ "answer": "same", "reason": "…" }` |
| `llm_call_id` | uuid | YES | FK `llm_call.id` ON DELETE SET NULL; the call that produced it |
| `created_at`, `updated_at` | timestamptz | NO | |

- Unique `uq_ai_answer_rfp_id_purpose_cache_key` on `(rfp_id, purpose, cache_key)`. Inserts use `ON CONFLICT DO NOTHING`, so two workers that race write one row.
- Index `ix_ai_answer_llm_call_id` on `(llm_call_id)` (FK).
- No `lock_version`: rows are written once and never updated. They are deleted only with their RFP.
- This is the platform's own answer store in its own database. It is not Gemini context caching, which stays off (B09 rule 7, NFR-05).
- Downgrade drops the table. The B12b migration that follows does not depend on it.

**Config:** `MERGE_TOLERANCE_PCT=0.5`, `MERGE_TOLERANCE_MIN_SQM=1`, `MERGE_SIMILAR_WORDING_MIN=70`.

## API
None. Service functions:
- `app/pipeline/merge/stage.py::run_stage_d(ctx) -> MergeResult(changed_line_ids)`: registered as stage `D` in the B06b runner.
- `app/services/merge/checks.py::check_possible_duplicates(session, rfp_id)`: called by B12b.
- `app/services/merge/tolerance.py::agrees(a, b, measure) -> bool`: used by B10b (agreement part), B13b and B23.

## Background jobs
- Inside the pipeline job. Pair checks run first (outside the transaction; each answer read from or written to `ai_answer`, rule 8); then the whole merge writes in **one transaction**. A crash leaves the earlier state; a retry redoes stage D.
- Progress: `current_step = 'merging'`, `progress = { factsTotal, pairsChecked, pairsTotal, linesWritten }`.
- Pair-check calls retry through B09. If they still fail, the pair is treated as `unsure` (two lines unless equal, flagged), so the run continues.

## Errors
| Class | HTTP (job state) | Code | Message |
|---|---|---|---|
| `MergeInvariantError` (AppError) | 500 | `MERGE_INVARIANT` | "Processing stopped at the merge step. Try again." |

## Security and audit
- Worker only; every query filters by `rfp_id`; the pair check sends two quotes of the same RFP.
- `audit_entry`: one per run (`action = 'facts_merged'`, counts per outcome, lines created, lines changed); one per field changed on a re-run (`driven_by = 'extraction'`, old and new value IDs). Never an entry that overwrites an engineer value, because that never happens.
- Never logged: wordings, quotes, values.

## Scale and performance
- 50 to 400 facts, 3 to 30 lines, 0 to 20 pair checks per RFP. Target under 60 seconds including pair checks at 50 pages.
- Queries: facts by `ix_fact_rfp_id_check_status`; lines by `ix_land_use_line_rfp_development_id_merge_key`; current values by `ix_field_value_land_use_line_id`.

## Observability
- Logs: `merge.done` (`rfp_id`, `job_id`, `request_id`, facts per outcome, lines, conflicts, unsure pairs, seconds), `merge.invariant_failed` (counts only).
- Metrics: `merge_facts_total{outcome}`, `merge_pair_checks_total{answer}`, `ai_answer_reuse_total{purpose,result}` (`hit`, `miss`, `miss_no_ai`), `merge_conflicts_total`, `merge_possible_duplicates_total`, `merge_stage_seconds`.

## Tests
All with hand-written facts built by code (B11 starts before B10a is done).
- **Unit:** key building and normalisation; use families ("G/F shops", "Retail (Ground Floor)", "podium retail" meet; "staff gym" and "public club" do not); tolerance (14,864 vs 14,864.36 agree; 600 vs 650 do not; 120 vs 121 units do not); search order; remainder (512,362 − 2,185 = 510,177 sq ft); A + B + C + D; per-floor 10 floors × 6 units = 60.
- **Integration:**
  - Every fact gets one outcome; the invariant check fails a broken fixture with nothing written.
  - Different plot, phase, option or existing/proposed give two lines; two named towers give two lines.
  - Pair check `unsure` with equal values gives one line, otherwise two, both flagged (fake `InferenceClient`).
  - Late document: an agreeing fact becomes `supports`; a disagreeing one makes a conflict; against an engineer value it raises "New document says 700. Your value is 650." and the engineer value stays chosen; line IDs do not change.
  - Re-run after a crash writes the same lines once.
  - **Answer reuse** (fake `InferenceClient` counting calls): a pair asked in run 1 is not asked again in a late-document run (`ai_answer` hit, zero calls for it); a stage that rolls back after the call still leaves the `ai_answer` row; a prompt version bump misses and asks again; two concurrent inserts of the same key leave one row; a failed call (treated as `unsure`) stores nothing; a recalculation from `merge` makes zero calls and treats a stored-answer miss as `unsure` with `possible_duplicate`; another RFP with the same quotes does not reuse the row.
  - Migration `b11_ai_answer` upgrade and downgrade.
- **W §17 example** (`test_w17_worked_example`): brief (street access), scanned area statement (14,864 / 18,200 / 600 sqm), `Areas!C5` 160,000 sq ft, email 650 sqm. Expect three lines; residential one value with two sources; retail one line with a conflict, 600 chosen. With classes set by hand (701, 222, 116) the B05 engine gives AM 486; the test also builds the wrong two-retail-line case and asserts it would give 521, so a regression that splits retail fails loudly.

| AC ID | Test |
|---|---|
| AC-EX-03 | `test_ac_ex_03_conflict_flagged_not_chosen`: stated beats derived beats assumed; a conflict keeps both sources and is flagged |
| AC-EX-04 | `test_ac_ex_04_one_line_per_use`: a mixed-use tower gives one line per use |

- **Fixtures:** `tests/fixtures/facts.py` builders for facts and documents, the W §17 set, a late-document set, a revision set.

## Out of scope
Class, quantity and Plan B (B12b). Developments and grouping (B12a). Flag payload and trip effects (B13a). Merge, split and exclude actions (B13b, W7). Chat questions about conflicts (B17a).

## As built (G5, 21 December 2026)
- Every fact becomes its own `field_value_source` with a sequential `option_index`; only the chosen one has `is_chosen`. `field_value_source.fact_id` (migration 0009) links each back.
- Development values are keyed per plot (`development.<name>.<plot>`); unit counts split by bedrooms as `line.units.br_<n>`.
- An engineer value gets the new sources added and a `cross_doc_conflict` flag ("New document says 700. Your value is 650."), never a new version.
- Audit event: CREATE `land_use_line`, reason `facts_merged`, with the outcome counts.
- `check_possible_duplicates` compares lines inside one option only: the same use in two options is not a duplicate.
- No `assumed` values are produced in B11 (assumptions come from rules later); stated beats derived is tested.
- Concurrent `ai_answer` inserts are covered by `ON CONFLICT DO NOTHING`; the test runs both inserts on one connection, not two workers.

## Done
- [ ] README §7 checklist
- [ ] W §17 test passes (one retail line, AM 486; the duplicate case gives 521)
- [ ] The outcome invariant runs on every merge and is covered by a failing fixture
- [ ] No code path writes over an engineer value (test)
- [ ] A pair already answered on this RFP is never sent to Gemini again (test)
