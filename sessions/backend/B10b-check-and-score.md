# B10b Check facts and score confidence

**Branch:** `feature/be-b10b-check-score` · **Depends on:** B10a · **Status:** see [README](README.md) §2

## Goal
Check every extracted fact in code before it is used: schema, quote found on the page, number in the quote, unit converted, workbook cell read again. Then give each fact, and later each resolved value, a confidence score from 0 to 100 with four parts and a band. The checks run as the last step of stage C. The scorer is a library that B11, B12b and B13b call.

## FRD IDs and workflow sections
- FR-EX-06, FR-EX-07 (the score and the Low rule; the flag itself is raised by B13a), FR-EX-08 (page, quote and highlight box), FR-XL-03, FR-IN-02 (OCR as the second check), NFR-12 (scores provisional).
- AC-EX-06, AC-EX-08 (the data half), AC-XL-03, AC-XL-05 (the score half).
- W §5.2, §5.3 step 4, §6.4, §6.5, §10.1 (`not_traceable`, `ocr_mismatch`, `low_confidence`).

## Depends on
| Session | What this session uses |
|---|---|
| B10a | `fact` rows with `check_status = 'unchecked'`, `FactOut` schema, stage C registration (this adds step `check`). |
| B07 | `document_page.text_content` (OCR text on scanned pages), `extraction_method`, `ocr_confidence`, `blocks` (char offsets and bbox). |
| B08 | `read_cell(document_id, sheet, cell)`: the calculated value of one cell; the row text for a cell. |
| B04 | The setting rows `confidence_high_from`, `confidence_low_below` (defaults 85 and 60). |
| B09 | `llm_call.attempt` (first answer or retry). |

## Inputs and outputs
- **In:** the RFP's facts with `check_status = 'unchecked'`, their pages or cells.
- **Out:** on each fact: `check_status`, `check_detail`, `value_converted`, `unit_converted`, `ocr_value`, `box`, `block_no`, `confidence_parts` (`ocr`, `model`, `grounding`, `agreement`), `confidence_score`, `quote_found`. A scoring API for values (`field_value` parts, score, cap, band, note).

## Rules
**Checks, in order, per fact (W §6.4).** The first failure decides the status.

| # | Check | Fail result | `check_detail` |
|---|---|---|---|
| 1 | Pydantic again on the stored fact, plus what the schema cannot say: value ≥ 0; value null only with measure `none`; area measures use `sqm` or `sqft`, counts use `count`, `far` uses `ratio`; quote 1–500 characters; page within `page_count`; cell matches `^[A-Z]{1,3}[0-9]{1,7}$` on a visible sheet | `rejected` | `schema` |
| 2 | Find the quote on the page (below) | `not_traceable` | `quote_not_found` |
| 3 | Same place found, numbers differ | scan: `ocr_mismatch`; native text: `not_traceable` | `number_differs` |
| 4 | The fact's `value` is one of the numbers in its quote | `rejected` | `value_not_in_quote` |
| 5 | XLSX: `read_cell` returns the same value | `rejected` | `cell_mismatch` |
| — | All pass | `passed` | null |

- `not_traceable` and `ocr_mismatch` facts still go to the merge. Their values are flagged by B11 and cannot pass the proceed gate until resolved (W §6.4, FRD E4 failure case). `rejected` facts get the outcome `rejected` in B11 (W §7.5).
- On a native page the text layer is exact, so a different number means the model misquoted: `not_traceable`, with both readings in `check_detail` context (our reading of W §6.4; `ocr_mismatch` is for scans only, W §10.1).
- On `ocr_mismatch` keep the model's value, store the OCR number in `ocr_value`, and lower the score (W §5.2).

**Quote match (W §6.4 step 2).** Tolerant of letters and spacing, never of digits. `rapidfuzz` (README §3).
1. Text to search: XLSX the row text of `cell_ref` (B08); scanned page the OCR text; native page `text_content`.
2. Normalise both: Unicode NFKC, casefold, one space for any whitespace run, one form for dashes and quotes.
3. Replace every digit with `#` in both, then `fuzz.partial_ratio_alignment(quote, page, score_cutoff=QUOTE_MATCH_MIN_SCORE)` (90). No alignment: check 2 fails.
4. Take the aligned span of the unmasked page text. Read the numbers from the quote and from the span with one regex; drop thousands separators (`14,864` → `14864`); compare as `Decimal` lists. Different: check 3 fails.
5. Highlight: the `blocks` whose char ranges overlap the span give `block_no` (first block) and `box` (union of their bbox). XLSX has no box.

**Number in quote (step 4).** Compare the fact's original `value_numeric` (before conversion) with each number in the quote as `Decimal`, after dropping separators. `percent` values match "5%" or "5 percent".

**Units (W §6.4 step 4, Rule Book Step 4).** `sqft` → `value_converted = value_numeric / Decimal("10.764")`, quantised to 6 decimals, half up; `unit_converted = 'sqm'`. Everything else: copy `value` and `unit`. The original stays in `value` and `unit` (both kept).

**Fact parts (W §6.5).** Stored on the fact; each 0–100.

| Part | Value |
|---|---|
| `confidence_parts.ocr` | Native page or XLSX 100. OCR page: `round(document_page.ocr_confidence)`. `ocr_mismatch`: 0 |
| `confidence_parts.model` | `CONFIDENCE_MODEL_PART_DEFAULT` (70) on the first valid answer, 50 when the JSON needed the retry. Confirmed (BQ15): the W §6.3 schema has no model certainty, so these are fixed values |
| `confidence_parts.grounding` | `passed`: the alignment score (90–100); XLSX cell read back equal: 100; `ocr_mismatch`: 50; `not_traceable`: 0 |

**Value score (W §6.5, FR-EX-06).** `score_value(...)` in `app/services/confidence/scorer.py`, pure Python, no database writes:
1. Parts of a value: `ocr`, `model`, `grounding` from its chosen source fact; `agreement` = 100 when another document states the same value within the B11 tolerance, 60 when it has one source, 30 when documents disagree.
2. `score = round((wg·grounding + wa·agreement + wo·ocr + wm·model) / 100)`. Weights from the setting `confidence_weights`, default `{ "grounding": 40, "agreement": 20, "ocr": 20, "model": 20 }` (W §6.5 [Proposed]). The weights must total 100.
3. Caps, applied after the formula:

| Case | Result | `confidence_cap` | `confidence_note` |
|---|---|---|---|
| Derived | Score of the lowest input; `lowest_input_field_value_id` set | `derived_lowest_input` | "Takes the score of its lowest input: {label}" |
| Disputed (`value_kind = 'conflict'`, no option picked) | `min(score, 55)` | `disputed_capped` | "Documents disagree. Capped until one is picked." |
| Assumed (`basis = 'assumed'`) | 30, all parts 0, band always `low` | `assumed_capped_low` | "Assumed values are capped at Low." |

4. Band: `high` from `confidence_high_from`, `low` below `confidence_low_below`, `medium` between. Store `band_at_scoring`. The review payload re-derives the band from the current setting, so a band change relabels without recalculating (AC-EX-06).
5. `scorer_version = 'conf-v1'` (a constant in code), `is_provisional = true` until calibration on the test set (NFR-12, B23).
6. `needs_low_flag(value) -> bool`: true when the current band is `low` and the value is not assumed (assumptions have their own flag). B13a uses it to raise one `low_confidence` flag per value, or to add "low confidence" to the value's existing flag `reasons` (FR-EX-07, W §10.1).
7. After an engineer picks a conflict option, B13b calls `score_value` again without the dispute cap.

## Data
**Reads:** `fact`, `document_page`, `source_document`, `llm_call` (`attempt`), `setting`.
**Writes:** `fact` (check columns below). No `field_value` writes (B11 writes them with this scorer).

**Migration `b10b_fact_checks`:**

| Table.column | Type | Null | Default / check |
|---|---|---|---|
| `fact.check_status` | varchar(20) | NO | `'unchecked'`; `ck_fact_check_status` in (`unchecked`, `passed`, `ocr_mismatch`, `not_traceable`, `rejected`) |
| `fact.check_detail` | varchar(40) | YES | |
| `fact.block_no` | integer | YES | |
| `setting_key` enum | add value `confidence_weights` | | |

- Index `ix_fact_rfp_id_check_status` on `fact (rfp_id, check_status)` (this step's "unchecked" read, B11's read, B23 counts).
- Seed (data migration): `setting` row `confidence_weights`, version 1, `{ "grounding": 40, "agreement": 20, "ocr": 20, "model": 20 }`, `change_note = 'Start weights, W §6.5'`.
- Downgrade: drop the index, checks and columns, delete the setting rows for the key, and recreate `setting_key` without `confidence_weights` (rename, create, cast, drop).
- No screen edits the weights. They change through a new setting version after tuning on the test set (B23). No endpoint is added.

**Config:** `QUOTE_MATCH_MIN_SCORE=90`, `CONFIDENCE_MODEL_PART_DEFAULT=70`.

## API
None. Service functions:
- `app/pipeline/extract/check.py::run_checks(ctx)`: stage C, step `check`.
- `app/services/confidence/scorer.py`: `fact_parts(fact, page)`, `score_value(parts, kind, basis, inputs, bands, weights) -> Score(score, parts, cap, band, note, lowest_input_id)`, `band_for(score, bands)`, `needs_low_flag(value)`. Used by B11, B12b, B13a, B13b, B23.
- `app/services/confidence/quote.py::match_quote(quote, text) -> Match(found, score, span, numbers_equal)`. B17a may reuse it for chat sources.

## Background jobs
- Inside the pipeline job, after `extract` in stage C. Idempotent: it reads only `unchecked` facts and writes each document's facts in one transaction.
- Progress: `current_step = 'checking'`, `progress = { factsChecked, factsTotal }`.
- No AI calls, so no retries of its own. A crash restarts at `check`.

## Errors
None of its own: a failed check is a fact status, not an error. A database error fails the stage with B06b's generic code.

| Class | HTTP | Code | Message |
|---|---|---|---|
| none | | | |

## Security and audit
- Worker only, scoped by `rfp_id`. No AI call, no network.
- `audit_entry`: one entry per run with counts by status (`action = 'facts_checked'`). No quote text in the audit `details`.
- Never logged: quotes, page text, numbers read.

## Scale and performance
- About 50 to 400 facts per RFP. `partial_ratio_alignment` on a page of 5,000 characters is under 5 ms; the step stays under 10 seconds for 50 pages.
- Each page is loaded once and shared by its facts. Queries use `ix_fact_rfp_id_check_status` and `uq_document_page_source_document_id_page_no`.

## Observability
- Logs: `check.done` (`rfp_id`, `job_id`, `request_id`, counts per status, seconds).
- Metrics: `fact_checks_total{status,detail}`, `fact_ocr_mismatch_total`, `confidence_score` histogram by band.

## Tests
- **Unit:**
  - Quote match: extra spaces, a changed letter and "Ground Floor" vs "Ground  floor" pass; "14,364" vs page "14,864" is `number_differs`; a quote absent from the page fails; separators "14 864" and "14,864" compare equal.
  - Value in quote: 600 in "Retail 600 sqm" passes; 650 fails; `percent`.
  - Units: 160,000 sq ft → 14,864.362690 sqm; sqm unchanged.
  - Scorer: the weights formula; derived takes its lowest input; conflict capped at 55; assumed 30 with parts 0 and band `low`; bands at 85/84/60/59; custom bands; `needs_low_flag`.
- **Integration:** a scanned page fixture whose OCR text says 14,864 and the fact says 14,364 gives `ocr_mismatch` with `ocr_value`; an XLSX fact whose cell reads 610 gives `rejected`/`cell_mismatch`; boxes come from `blocks`; a second run checks nothing new.

| AC ID | Test |
|---|---|
| AC-EX-06 | `test_ac_ex_06_score_parts_caps`: score, band, four parts stored; derived names lowest input; assumed never above Low; band change relabels without rescoring |
| AC-EX-08 | `test_ac_ex_08_page_and_box`: a passed fact has page, section, quote and a box inside the page |
| AC-XL-03 | `test_ac_xl_03_cell_read_back`: the cell is read again; a different value is rejected |
| AC-XL-05 | `test_ac_xl_05_low_workbook_value`: a workbook value scored Low returns `needs_low_flag` true with sheet and cell |

- **Fixtures:** invented pages with text and `blocks`, a scanned page with OCR text, a workbook grid; facts built by code.

## Out of scope
Writing `field_value` and the outcome of each fact (B11). Raising the flags (`not_traceable`, `ocr_mismatch` by B11 on the value; `low_confidence` by B13a). Showing scores (C06, B13a payload). Calibration (B23).

## As built (G5, 21 December 2026)
- Tolerance settings (`MERGE_TOLERANCE_PCT`, `MERGE_TOLERANCE_MIN_SQM`) and `QUOTE_MATCH_MIN_SCORE` were added here, as the scorer's agreement part needs them.
- Workbook facts skip check 4 (quote on page); the cell read-back replaces it.
- On a native page, the page's own reading of the number is stored in `ocr_value`, so the `not_traceable` flag can show both.
- Fact-level agreement is keyed on (measure, use, plot, building).
- Audit event: UPDATE `fact`, reason `facts_checked`.

## Done
- [ ] README §7 checklist
- [ ] `rapidfuzz` approved and pinned
- [ ] Digit changes never pass the quote match (property test over random numbers)
- [ ] `confidence_weights` seeded; weights read from the setting, not code
