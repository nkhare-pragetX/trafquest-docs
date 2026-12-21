# B13b Corrections, overrides and recalculation

**Branch:** `feature/be-b13b-corrections` · **Depends on:** B13a · **Status:** see [README](README.md) §2

## Goal
One review-change service for every change an engineer makes to an RFP: a correction (Fix or `/correct`), a conflict choice, a jurisdiction or grouping override, line include, exclude, merge and split, and a level decision. Each change is saved on top of what the documents say, and the RFP recalculates from the step that owns the value, as a job, with no new AI reading.

## FRD IDs and workflow sections
- FR-CL-04 (AC-CL-04: one review-change service; FRD 1.1: Fix on a flag opens the chat with the flag context and `/correct` prefilled, confirming closes the flag as Fixed, and the affected flags reopen), FR-CL-10 (correction beats rule, dictionary, baseline), FR-DV-05 and AC-DV-05 (classification change, through rule 7)
- FR-CM-04, FR-CM-06 (resolve a judgement-call flag by changing the class)
- FR-LV-03, FR-LV-04 (AC-LV-03, AC-LV-04: the level changes only by an engineer decision with a reason)
- FR-MD-06 (AC-MD-06), FR-AC-05 (AC-AC-05: grouping through an explicit action, recorded and recalculated)
- FR-JD-06 (override emirate, manual or rate variant with a reason; FRD 1.1: correct the emirate on a `no_default_manual` flag), FR-QR-04 (a supplied figure replaces the assumption)
- FRD 1.1 FR-QR-03 (a missing value is given with Fix and the flag closes as Fixed), FRD 1.1 FR-AM-06/07 (Fix with a professional figure and a reason, no clause; BQ23)
- W §7.6, §10.3, §12.3. FRD 1.1 FR-CL-04: "confirmations reset" is now "the affected flags reopen and the RFP recalculates from the owning step"
- README §5: FQ9, FQ12, FQ14, W7, BQ7, BQ23, FQ4

## Depends on
| Session | Uses |
|---|---|
| B13a | `flags.rebuild`, `review.build_payload`, `fieldId` format, flag status rules |
| B12a, B12b | Step 1 to 5 functions, run from a given step on stored lines and facts |
| B05 | `calculate(rfp_development)` and level assignment |
| B11 | Stage D checks (nothing lost or doubled) for merge, split and exclude |
| B06b | `pipeline.start_recalculation(rfp_id, from_step, reason)`, job kind `recalculation`, `background_job`, the one-run-per-RFP lock |
| B03 | Session user, `audit.record(...)` |
| B16 | `rfp.rules_as_of`, `rule_version.applies_to_source_rfp` |
| B10b | `score_value()` / `needs_low_flag()` when a conflict pick turns a value into a stated one |

## Inputs and outputs
- **In:** a change request with `baseVersion`.
- **Out:** a new current `field_value` (old ones kept, `superseded_by_id` set), a `correction` row, the recalculated RFP and the new review payload.
- **Service functions other sessions call:** `review_change.apply(rfp_id, change, user, channel) -> ChangeResult` (B14 client reply and professional figure, B17b `/correct` and "Also correct this RFP now"); `recalc.from_step_for(change) -> int` (the owning-step table in rule 3). The job itself is started with `pipeline.start_recalculation(rfp_id, from_step, reason)` (B06b), the same service B14, B15 and the B18/B19 marks use.

## Rules

**1. The one service** (FR-CL-04, AC-CL-04). Every endpoint below and every B14 and B17b change calls `review_change.apply`. It, in one transaction:
1. Checks `baseVersion = rfp.lock_version` (BQ7) and the RFP status (`flags_to_review`).
2. Checks no pipeline or recalculation job is queued or running for the RFP (409 `PIPELINE_RUNNING`).
3. Writes the new `field_value`: `driven_by` per channel (table below), `set_by_user_id`, `value_kind`; the old current value gets `is_current=false` and `superseded_by_id`. Old values and sources stay (W §7.6.1).
4. Writes a `correction` row: `field_key`, `previous_field_value_id`, `new_field_value_id`, `old_value_text`, `new_value_text`, `note`, `channel`, `learn_choice='correct_once'`, `recalculated_from_step`, `pattern_key`, `created_by`.
5. With `flagId`: sets that flag to `resolved` (state `fixed`) with `resolved_field_value_id`, `resolution_note`, `resolved_by`, `resolved_at`. This is how a `missing_input` flag closes. Fix on a flag opens the chat with the flag context (RFP, development, value, source) and `/correct` prefilled (B17b); the chat sends the `flagId`, so confirming closes the flag as Fixed (FRD 1.1 FR-CL-04). Then it reopens the affected flags: kept or fixed flags on values that take the changed value as an input (`field_value_input`), and the development's `borderline` flag, go back to `open` (FRD 1.1 FR-CL-04). The recalculation's flag rebuild clears those whose cause is gone (B13a rule 5).
6. Increments `rfp.lock_version`, writes `audit_entry` (`update`, `driven_by`, `reason` = note).
7. Calls `pipeline.start_recalculation(rfp_id, from_step, reason)` (B06b) with the owning step (rule 3). The job's last stage runs `flags.rebuild` and clears open `recalc` items.

| Change | Endpoint | `channel` | `driven_by` |
|---|---|---|---|
| Fix or `/correct` | `POST /corrections` | `chat_correct` | `chat_correction` |
| Fix with a professional figure | `POST /corrections` with `basis: "professional_figure"` (B14) | `professional_figure` | `professional_figure` |
| Conflict pick | `POST /values/{valueId}/choice` | `conflict_pick` | `engineer_override` |
| Emirate, manual, rate variant | `POST /corrections` with `rfp:` field and note | `review_dialog` | `engineer_override` |
| Grouping | `PUT /grouping` | `review_dialog` | `engineer_override` |
| Include or exclude a line | `PATCH /lines/{lineId}` | `line_inclusion` | `engineer_override` |
| Merge, split | `POST /lines/merge`, `/split` | `review_dialog` | `engineer_override` |
| Level | `PUT /level`, or `POST /corrections` on `dev:{id}:study_level` | `level_decision` | `engineer_override` |
| Client reply | B14 | `client_reply` | `client_reply` |

**2. Correction strength** (W §7.4, FR-CL-10). An engineer's value is level 1: no rule, dictionary, taught source preference or later document overwrites it. A late document that disagrees raises a `cross_doc_conflict` flag on the line, with the detail "New document says {a}. Your value is {b}." (W §7.7), and the engineer's value stays in use.

**3. Recalculate from the owning step** (W §10.3). Nothing is read by the AI again (W §10.3); no `InferenceClient` call is allowed in the job (a test fakes the client and asserts zero calls). The merge pair check and the class pick reuse the answers stored in `ai_answer` on earlier runs. A question with no stored answer takes its no-AI default: `unsure` for a pair (B11 rule 8), or the top shortlist candidate with a `nearest_class` flag for a class (B12b rule 5f). A recalculation for `rate_publish` moves the RFP to the new published rates before stage F (B12a rule 15a, B06b rule 10a).

| Change | From | Runs |
|---|---|---|
| Emirate, manual, rate variant | Step 1 | Steps 1 to 5, calculation, flags |
| TIS or master plan, grouping | Step 2 | Steps 2 to 5, calculation, flags |
| Merge, split, include, exclude | Stage D checks, then Step 3 | Stage D checks, Steps 3 to 5, calculation, flags |
| Class | Step 4 | Steps 4 and 5 (the unit may change), calculation, flags |
| Quantity, conflict pick on a quantity | Step 6 | Calculation, flags |
| Level decision | none | Flags only (the level is not a calculation input) |
| Value on a `missing_input` flag | Its `resumes_at_step` (Step 4, or Step 1 for the emirate) | That step onwards, calculation, flags |

Taught rules on a recalculation (B16): the RFP keeps `rfp.rules_as_of`, so a rule taught after the RFP started is applied only when its version has `applies_to_source_rfp = true` and this RFP is the one it was taught on ("Also correct this RFP now", W §12.1 step 5, FR-CL-08). Other new rules wait for the next RFP.

Step 3 on a recalculation reuses each line's stored class decision. A split line takes its parent's class; a merged line takes the class of the first line. The engineer changes it with Fix if needed. No Gemini shortlist call.

**4. Value checks** (by `correctableFields.type` from B13a):
- `number`: a decimal ≥ 0 with at most 6 decimals; counts (units, beds, berths, seats) are whole numbers.
- `class_code`: a code in the RFP's rate version that applies to the RFP's zone; reserved classes refused.
- `emirate`, `manual`, `rate_zone`: one of the `options`.
- `level`: a band of the development's study-level scheme.
- `note` is required for every change (C03b "Note (required)"); for a professional figure it is the reason (BQ23). Grouping, merge, split, include, exclude and level need a `reason` (FR-JD-06, FR-MD-06, FR-LV-03).

**5. Conflict choice.** Marks the picked `field_value_source` `is_chosen` with `chosen_by`, `chosen_at`; the value becomes `stated` from that source. The value's `cross_doc_conflict` flag closes as `resolved` whether the pick came from Source or from Fix (S06a step 6, S06b step 3), with `how` "used {value} from {file}."

**6. Lines** (W §7.6, W7)
- Exclude: `land_use_line.is_excluded=true`, `exclusion_reason='engineer_excluded'`; the line stays visible with no trips. Include reverses it.
- Merge two or more lines of the same development and option: a new line takes the first line's wording and class and the sum of quantities (same unit required); the merged lines are excluded with reason `engineer_excluded` and kept. Facts move to the new line (`fact.line_id`), so the Stage D check still finds one outcome per fact.
- Split one line into 2 to 10 parts, each with a label and a quantity in the line's unit; the parts must add up to the line quantity within the W §7.4 tolerance (0.5 percent or 1 sqm). The parent is excluded and kept.

**7. Grouping** (FR-MD-06, FR-DV-05, FR-AC-05). `grouping_choice` is one of `single_development`, `master_plan`, `separate_plots`, `existing_plus_proposed`. Sets `rfp.grouping_choice`, `grouping_confirmed_by`, `grouping_confirmed_at`; `rfp_development` rows are rebuilt by B12a Step 2 from the stored signals and plots.

**8. Level decision** (FR-LV-03, FR-LV-04). Sets `calculation.level_decision` (`kept` when the band equals the calculated one, else `set_by_engineer`), `decided_level_band_id`, `level_reason`, `level_decided_by`, `level_decided_at`. A later recalculation keeps a `set_by_engineer` level only while the calculated band is unchanged; otherwise the decision is cleared and the borderline flag reopens.

**9. Three identical corrections suggest a rule** (W §12.3 [Proposed]). `pattern_key` = `{field kind}|{manual code}|{normalised wording}|{new value}` for class and quantity-basis corrections (null otherwise). After commit, when 3 or more corrections with the same `pattern_key` exist on 3 different RFPs, the service calls the hook `rules.suggestions.on_repeated_correction(correction_id, count)`. B17b implements it (a chat message suggesting `/teach`). B13b only counts. A correction never changes another RFP (W §12.3).

## Data
**Reads:** `rfp`, `field_value`, `field_value_source`, `land_use_line`, `rfp_development`, `calculation`, `coefficient`, `rate_class`, `study_level_band`, `review_item`, `fact`.
**Writes:** `field_value`, `field_value_source.is_chosen`, `field_value_input`, `correction`, `land_use_line`, `fact.line_id`, `rfp` (jurisdiction fields, `manual_forced_reason`, `grouping_*`, `lock_version`), `calculation` (level fields), `review_item`, `background_job`, `audit_entry`.

**Migration `b13b_correction_pattern_key`:**
| Change | Detail |
|---|---|
| `correction.pattern_key` | `varchar(200) NULL` |
| index `ix_correction_pattern_key_created_at` | btree `(pattern_key, created_at)` `WHERE pattern_key IS NOT NULL` (rule 9 count) |

Downgrade: drop the index and column. The `recalculation` job kind comes from B06b. The latest-correction lookup uses `ix_correction_rfp_id_field_key_created_at`.

## API
All bodies extend `StrictModel` and carry `baseVersion`. The change response, unless stated:
```json
{ "review": { "B13a payload" }, "nextFlagId": "uuid | null", "recalculatedFromStep": 6, "jobId": null }
```
The API enqueues the job and waits up to `RECALC_INLINE_WAIT_SECONDS` (default 15) for it, then answers **200** with the recalculated review. If the job is still running, it answers **202** with `jobId` and the review with `recalculating: true`; the screen polls `GET /review`. A recalculation of a typical RFP takes well under a second, so 202 is rare.

| Method and path | Request | Status codes | Frontend |
|---|---|---|---|
| `POST /rfps/{id}/corrections` | `{ fieldId, value, note, flagId?, basis?, baseVersion }` (`basis`: `engineer_entry` default or `professional_figure`, B14) | 200, 202, 404, 409 `VERSION_CONFLICT` / `PIPELINE_RUNNING` / `WRONG_STATUS`, 422 `VALIDATION_ERROR` | C03b, S06b: match; adds `recalculatedFromStep`, `jobId` |
| `POST /rfps/{id}/values/{valueId}/choice` | `{ optionIndex, baseVersion }` | as above | S06a: match; returns the change response instead of nothing |
| `PUT /rfps/{id}/grouping` | `{ choice, reason, baseVersion }` | as above | gap (FQ12) |
| `PATCH /rfps/{id}/lines/{lineId}` | `{ included, reason, baseVersion }` | as above | gap (FQ12, W7) |
| `POST /rfps/{id}/lines/merge` | `{ lineIds: [uuid, uuid], reason, baseVersion }` | as above | gap (W7) |
| `POST /rfps/{id}/lines/{lineId}/split` | `{ parts: [{ label, quantity }], reason, baseVersion }` | as above | gap (W7) |
| `PUT /rfps/{id}/level` | `{ rfpDevelopmentId, levelBandId, reason, baseVersion }` | as above | gap (FQ12) |

`value` is a string; the server parses it by field type ("3,100" and "3100" both accepted for numbers). 422 `details` names the field: `[{ "field": "value", "message": "Enter a number of sqm." }]`. 409 `VERSION_CONFLICT` `details`: `[{ "currentVersion": 13 }]`. No list endpoints, so no pagination.

## Background jobs
**Recalculation** (`background_job.kind='recalculation'`, runner in B06b; this session supplies the from-step and the stages' no-AI guarantee):
- Trigger: every change in rule 1 through `pipeline.start_recalculation`; the same service is used by B14, B15 and for B18/B19 marks.
- Idempotency key: `recalc:{rfp_id}:{lock_version}`. A second start for the same version returns the running job.
- One active run per RFP (README §3 partial unique index); the rate lock (FQ4) counts queued and running recalculation jobs.
- Steps (`current_step`): `step_1` … `step_5`, `calculation`, `flags`; `progress` `{ "fromStep": 4, "done": 2, "total": 4 }`.
- Each step writes its rows in one transaction and replaces its earlier rows for the same RFP revision; a retry starts at the failed step (`stage_checkpoint`).
- No AI calls, so no AI retries. A failed step retries 3 times (1 s, 4 s, 16 s); after that the job is `failed` with `error_code`, the RFP keeps its last good calculation, and `GET /review` shows the blocker `recalculating` with the text "the recalculation failed. Try the change again." The next change starts a new job.
- The status stays `flags_to_review` throughout (no recalculating status). On success, `result.provisional` follows the open `missing_input` items (B13a rule 5).

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This value does not exist on this RFP." / "This line does not exist on this RFP." |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this RFP. It has been reloaded; check the value and apply again." (C03b) |
| `PipelineRunningError` | 409 | `PIPELINE_RUNNING` | "The RFP is recalculating. Try again in a moment." |
| `WrongStatusError` | 409 | `WRONG_STATUS` | "This RFP is not in review. Reopen review from the output screen to change it." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Enter the new value and a note." (C03b); "Class {code} is not in the {manual} rate table."; "The parts must add up to {quantity} {unit}."; "Pick a value from the list."; "Enter a reason." |

## Security and audit
- Signed-in session; the user comes from the session, never the body (W §13.5). `lineId`, `valueId`, `flagId` and the IDs inside `fieldId` must belong to the RFP, or 404.
- Every change writes `audit_entry` with field key, old and new value, `driven_by`, `decision_level`, the note as `reason`, `user_id`, `request_id` (AC-CL-04: the same entries for Fix and `/correct`, as both use the same channel and service).
- Notes and values are RFP data: not logged.

## Scale and performance
- Expected: a few changes per RFP review, rarely two users at once. Targets: the change transaction under 200 ms; recalculation from Step 6 under 1 s, from Step 1 under 5 s for 60 lines.
- Queries: current value by `ix_field_value_rfp_id_field_key`; line values by `ix_field_value_land_use_line_id`; latest correction by `ix_correction_rfp_id_field_key_created_at`; running job by `ix_background_job_rfp_id_kind_created_at`; repeated corrections by `ix_correction_pattern_key_created_at`.

## Observability
- Logs: `review_change.applied` (rfp_id, channel, field_key, from_step, user_id, request_id), `recalc.started`, `recalc.finished` (job_id, rfp_id, from_step, duration_ms), `recalc.failed` (job_id, error_code). The job carries the starting request ID.
- Metrics: `review_changes_total{channel}`, `recalc_duration_ms{from_step}`, `recalc_failures_total`, `recalc_inline_timeouts_total`, `rule_suggestions_total`.

## Tests
**Unit:** owning-step table; value parsing per type; split sum tolerance; `pattern_key` building; level decision kept versus set; correction beats rule and dictionary.
**Integration:** a correction with `flagId` closes the flag as fixed and returns the recalculated review and `nextFlagId`; Fix on a `missing_input` flag closes it as Fixed and the result is no longer provisional; a change reopens a kept flag on a value derived from it; `basis: professional_figure` is stored as a professional figure with the note as its reason; old value kept with `superseded_by_id`; conflict pick closes the conflict flag; stale `baseVersion` → 409 with `currentVersion`; change during a running job → 409 `PIPELINE_RUNNING`; recalculation makes zero `InferenceClient` calls; slow job → 202 then review; merge and split keep the fact outcome check; a late document does not overwrite a correction and raises the "New document says" flag; three corrections on three RFPs call the hook once.

**Acceptance:**
| AC | Test |
|---|---|
| AC-CL-04 | `test_ac_cl_04_correct_and_fix_same_recalc_and_audit`: `/correct` and the same change on screen give identical flag reopening, recalculation and audit entries; a correction sent with the flag context closes the flag as Fixed |
| AC-CM-06 | `test_ac_cm_06_changed_class_recalculates` |
| AC-LV-03 | `test_ac_lv_03_level_kept_as_calculated_until_engineer_decides` |
| AC-LV-04 | `test_ac_lv_04_level_decision_recorded_with_reason` |
| AC-MD-06 | `test_ac_md_06_grouping_change_recorded_and_recalculated` |
| AC-DV-05 | `test_ac_dv_05_classification_change_recorded_and_restructures`: changing `grouping_choice` records the user and reason, rebuilds `rfp_development` and recalculates the level |
| AC-AC-05 | `test_ac_ac_05_grouping_only_through_screen_action` |
| AC-QR-04 | `test_ac_qr_04_supplied_figure_replaces_assumption` |

**Fixtures:** the B13a "Example Tower" RFP; a two-plot invented RFP for grouping; a fake `InferenceClient` that fails the test if called.

## Out of scope
Client reply and professional figure entry points (B14, calling this service). `/correct` and `/teach` chat handling and the rule suggestion message (B17b). Merge and split screens (frontend gap W7). Proceed (B15).

## As built (G7, 21 December 2026)
- `app/services/review/change.py` is the one service (`apply`, then `after_commit` for rule 9). Every change writes an engineer `field_value` and a `correction` row, because `correction.new_field_value_id` is required. Grouping writes `rfp.grouping`, include and exclude write `line.included`, a level decision writes `level.decision`, and a merge or split writes the new lines' quantity values. The audit entry has `decision_level = rfp_correction`.
- The order of checks is version, then status, then an active job. A recalculation that is still queued or running gives 409 `PIPELINE_RUNNING` with "The RFP is recalculating. Try again in a moment." A 422 from a change names the field (`details: [{ field, message }]`).
- From steps (rule 3): a change on a `client_class` (the client's own TG table) runs from `flags`, because it is not an input of our trips. A development figure runs from Step 4, because it feeds Plan B. Value parsing reads unit labels as loaded ("Sqm of GFA", "No. of Units"): a count unit needs a whole number, and an area unit gets the 1 sqm split floor.
- `pattern_key` is built for class corrections only. Quantity-basis corrections are not a field of their own yet. The hook `rules.suggestions.on_repeated_correction(db, correction_id, count)` runs once per pattern, on the change that brings it to three RFPs. A second identical correction on the same RFP does not count again.
- The emirate corrected on a `no_default_manual` item keeps `resolution = emirate_corrected` (`manual_forced` for the manual). Other closed missing items get the channel's resolution.
- Correction strength in later steps:
  - Step 2 rebuilds the developments from the engineer's `grouping_choice` when it differs from the built structure.
  - Step 3 keeps a line the engineer included (`line.included = "true"`) and does not apply its special-case exclusion.
  - The engine carries a level decision while the calculated band is unchanged. Otherwise it clears the decision and reopens the borderline flag.
- Including a line that a rule had excluded restores its facts through Step 3's `restore_excluded_line`.
- Fixes found by these tests:
  - `move_lines` gives every line a temporary number below `_renumber`'s range before the flush, so lines from two options can join one.
  - Stage F skips a development with no line and supersedes its working rows. Step 2 keeps such a row while an old calculation holds it.
  - The review payload lists only developments that still hold lines.
- The inline wait (`RECALC_INLINE_WAIT_SECONDS`, default 15, 0 to 60) polls the job every 0.1 s. The runner logs `recalc.started`, `recalc.finished` and `recalc.failed`, and records duration and failure metrics by `from_step`.
- Fixture: the Example Tower's beach club (class 521, rated per site area) now lacks its site area (`line.site_area`), not seats. No Dubai class is rated per seat, so Step 4 would not use a seat count. Recalculating the hand-built tower from Step 4 drops its hand-made Plan B retail value, so the "no longer provisional" check runs on the real two-plot RFP (`build_two_plots`). Tests that recalculate from `merge` or Step 1 also use that RFP.
- Tests: `tests/unit/test_review_change_unit.py`, `tests/integration/test_review_change.py`, `tests/acceptance/test_ac_review_change.py`.

## Done
- [x] README §7 checklist
- [x] Every change path goes through `review_change.apply` (one test per channel)
- [x] Zero AI calls in recalculation, proved by a test
- [x] `RECALC_INLINE_WAIT_SECONDS` in `config.py` and `.env.example`
