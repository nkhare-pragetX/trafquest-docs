# B23 Test set and quality report

**Branch:** `feature/be-b23-test-set` · **Depends on:** B10a, then runs throughout · **Status:** see [README](README.md) §2 (not blocked; W8 is accepted for now)

## Goal
A harness that runs the whole pipeline on a test set of RFPs with known answers and scores it against the W §18.4 targets: fields read, source references, duplicates without a flag, conflicts found, calculation against the workbooks, and classes outside the manual. Every result stores the prompt, model and scorer versions. It runs in CI on invented RFPs with recorded model answers, and by hand on the 50 real RFPs (W8, accepted for now), with that data kept outside the repo.

## FRD IDs and workflow sections
- NFR-03 (90% field accuracy, 95% correct source references), NFR-12 (confidence calibration report), NFR-04 (the source chain is what the source metric checks), NFR-07 (cost per run from `llm_call`).
- W §12 ("Prompts: released only after the test set passes"), §17, §18.3 (test cost), §18.4. W8, BQ9.

## Depends on
| Session | What this session uses |
|---|---|
| B10a | The pipeline up to facts, `FactOut`, prompt versions on `fact` and `llm_call`. The harness grows as later stages land. |
| B06a, B06b | Creating an RFP with files through the services, and running the pipeline in-process (worker functions called directly). |
| B09 | The fake `InferenceClient` with recorded answers (CI) and the real one (live runs); `llm_call` rows with `model_name`, `model_version`, `prompt_version`, `cost_usd`. |
| B10b, B11, B12a, B12b, B05, B13a | Scores, lines, sources, flags, classes, trips and levels, read from the database after a run. |
| B04 | The two TG workbooks and the published rate tables for the calculation check. |

## Inputs and outputs
- **In:** a test-set folder. One sub-folder per RFP: `documents/` (the files, any folders inside kept as the ZIP path), `truth.json` and, for `recorded` mode, `recorded/` (model answers in `recorded/<prompt>@<version>/`, OCR answers in `recorded/ocr/`).
- **Out:** `report.json` and `report.md` in an output folder, and an exit code (non-zero when a target is missed). Nothing is written to the repo by a run.

`truth.json` (written by an engineer, camelCase):
```json
{
  "rfpKey": "INV-001", "real": false, "verified": true,
  "emirate": "dubai", "manual": "dubai_rta", "rateZone": null,
  "plots": ["0000000"],
  "developments": [ { "label": "Development 1", "lines": [
    { "wording": "Retail", "classCode": "116", "measure": "gfa", "quantity": 600, "unit": "sqm",
      "source": { "file": "Area_Statement.pdf", "page": 4, "sheet": null, "cell": null } } ] } ],
  "expectedConflicts": [ { "line": "Retail", "field": "line.gfa", "values": [600, 650] } ],
  "duplicateTraps": [ { "line": "Retail", "facts": 3 } ],
  "expectedBlockingFlags": [],
  "expectedTrips": { "am": 486, "lt": 455, "pm": 452, "governing": "am", "level": "Level 1" },
  "lateDocuments": [], "engineerValues": []
}
```
Also allowed (added while building):
- On a line: `quantityInDocuments`, for when the documents state a different figure from the one truth counts, such as a units rung derived from GFA. Also `attributes`, a map of `field_key` to an expected value.
- `expectedTrips` on each development when there is more than one development. The top-level form needs exactly one development.
- `lateDocuments`: file names under `documents/` that are uploaded after the first run ends.
- `engineerValues` (`line`, `field`, `value`, `note`): set through the B13b change service after the first run and before the late documents.

Validation errors name the location only, never the value.

## Rules
**Running (W §18.4)**
1. For each RFP: create it in the run's throwaway database (one database per run, created from the migrations plus the reference seed, and dropped afterwards even on failure), upload its files, start processing, run every stage in-process, wait for the end state (`flags_to_review` or `processing_failed`), then read the results. One RFP's failure is recorded and the next one runs.
2. Each run records: git commit SHA, `prompt_version` per purpose, `model_name` and `model_version` (from `llm_call`), `scorer_version`, rate-table version IDs, setting versions, mode (`recorded` or `live`), tokens and cost. These go on every per-RFP result, not only the run header (W §18.4 "save the prompt and model version with every result").
3. A set marked `"real": true` is refused unless `QUALITY_REAL_DATA_ALLOWED=true` and the inference mode is Vertex AI `eu` with logging and caching off (README §3, W §3.2). The default is `false` in every environment.

**Metrics**

| Metric | How it is counted | Target |
|---|---|---|
| Fields read correctly | Truth fields (emirate, plots, each line's wording found, each line quantity, the attributes listed in truth) matched by the current `field_value`: numbers within the B11 tolerance (`agrees`), text equal after normalisation, counts exact | ≥ 90% (NFR-03) |
| Correct source reference | For each matched value, the chosen `field_value_source` has the truth file and page, or sheet and cell | ≥ 95% (NFR-03) |
| Same use counted twice without a flag | Two of our lines matched to one truth line, with no `possible_duplicate` or `cross_doc_conflict` flag on either | 0 |
| Conflicts found | Each `expectedConflicts` entry has a `cross_doc_conflict` flag on that line and field | 100% |
| Calculation against the workbooks | B05 on the truth lines (truth class and quantity) equals `expectedTrips`, period by period, and the level matches | Exact |
| Classes outside the manual | Lines whose class is not in the RFP's manual and rate-table version, or is reserved or superseded, plus shortlist answers outside the list that were accepted | 0 accepted |

Also reported, without a target: **token checks** for the AI budget (README §3), namely field accuracy per page type for pages sent as text and pages sent as images (B10a rule 8), so a type whose text form loses facts is taken out of `EXTRACTION_TEXT_PAGE_TYPES`; class decisions by level (correction, rule, dictionary, special case, exact name, shortlist, nearest); shortlist recall (the true class is in the 8 candidates), with and without class vectors; Gemini calls and tokens per RFP by purpose; and `ai_answer` reuse on a late-document re-run. Also class accuracy against truth, blocking flags (`missing_input` reasons, `no_default_manual`) against `expectedBlockingFlags` (the run never stops early, FRD 1.1 FR-QR-03), end-to-end governing trips and level against truth, flags per RFP, run time per RFP against NFR-01 (10 minutes for 50 pages), cost per RFP against the $2 plan (W §18.3), with a list of the RFPs that passed the B09 cost limit, so the limit can be set again (BQ18).

4. **Calibration (NFR-12):** accuracy of values per confidence band (`band_for` with the current settings). The report shows whether High meets the agreed accuracy. Until it does, scores stay `is_provisional = true` and the weights setting `confidence_weights` (B10b) is tuned from this table, never in code.
5. **Release rule (W §12):** a prompt, model or parser change ships only when the set passes. The PR that changes a prompt version attaches the report summary (numbers only).

Shortlist recall is reported for the configuration that ran. A fresh throwaway database has no class vectors, so the invented set reports the run without vectors. A run against a database that has vectors reports that configuration.

**Invented test set (not blocked)**
6. At least 12 invented RFPs, built by code in `tests/fixtures/quality/` with the B07/B10a fixture builders: the W §17 example; separate plots; a master plan with internal roads; existing plus proposed with phases; Al Ain (W1); Al Marjan Island exception; Ajman (`no_default_manual` flag, no trips for that development); a Plan B GFA rung 4 and an Abu Dhabi units rung 5; an XLSX with merged headers; a scan with an OCR mismatch; two drawing revisions; a late document against an engineer value; a residents-only gym; a podium retail judgement call. Names and plots are invented ("Example Harbour", "0000000").
7. Each has `truth.json`, recorded model answers and recorded OCR answers, so the CI run makes no network call and costs nothing.
   - OCR recordings are keyed by a hash of the inflated PDF content streams plus the page numbers, because the subset PDF gets a new date and `/ID` on every save.
   - The harness swaps the OCR client through `override_ocr_client` (in `app/integrations/ocr`, mirroring `override_inference_client`).
   - `python -m tests.fixtures.quality.build --out <folder> [--only K] [--record]` writes the set. `--record` regenerates the answers from a scripted model after a case changes.

**Real test set (W8 accepted for now)**
8. The 50 past RFPs are available, each with its final TG sheet (BQ9, answered). The final TG sheet is the reference: it gives the classes, quantities, trips, governing figure and level in `truth.json`. It does not say which file and page each value came from, nor which documents disagreed, so an engineer adds `source`, `expectedConflicts` and `duplicateTraps`, and checks the file before `verified` is set to true. Where the final sheet uses a value that is not in the RFP files (a later client reply, a professional figure), the engineer leaves that field out of the field-accuracy count.
9. The files and truth stay outside the repo, in a bucket in TrafQuest's own Google Cloud project (EU region), readable only by named accounts.
10. W8 is accepted for now, so runs may start before TrafQuest confirms the terms in writing. They need the rule 3 settings and run from a job in that project, by a named person. The report goes to the same bucket. Only aggregate numbers (no file names, wording or values) may be copied into a PR or this repo.
11. One full run costs about $25 to $50 (W §18.3); a budget alert covers it.

## Data
- **Reads** (after a run): `rfp`, `source_document`, `fact`, `field_value`, `field_value_source`, `land_use_line`, `rate_class`, `coefficient`, `review_item`, `calculation`, `calculation_period_total`, `llm_call`, `setting`.
- **Writes:** only through the normal pipeline, into a throwaway test database. No new table and no migration: results are files, so real-data results never land in the application database.
- **Seed:** the invented test set in `tests/fixtures/quality/`.
- **Config** (`app/core/config.py` and `.env.example`): `QUALITY_REAL_DATA_ALLOWED=false`.

## API
None. Entry points:
- `python -m app.quality.run --set <folder> --out <folder> [--mode recorded|live] [--only INV-001]`.
- `app/quality/metrics.py`: one pure function per metric, unit-tested.
- `app/quality/report.py`: JSON and Markdown writers.

**CI job** (added to `.github/workflows/ci.yml`): `quality-invented`. It runs on pull requests once the workflow trigger is turned back on; while the trigger is paused (`workflow_dispatch` only), the job follows it. It runs with the PostgreSQL 18 service container (B01), runs the invented set in `recorded` mode, uploads `report.md` and `report.json` as artifacts, and fails when a target is missed. Timeout 20 minutes. No secrets.

## Background jobs
None in the app. The harness calls the pipeline stages in-process; it uses `background_job` only because the pipeline does. A live run on the real set is a one-off job in TrafQuest's project (rule 10).

## Errors
The CLI exits 0 (all targets met), 1 (a target missed), 2 (harness error, such as a bad `truth.json` or a refused real set). It raises no `AppError` and serves no response.

| Class | HTTP | Code | Message |
|---|---|---|---|
| none | | | |

## Security and audit
- Real data never enters the repo, CI, logs or artifacts (rules 3, 9, 10; README §3 "real RFPs go to Gemini only through Vertex AI `eu` with caching and logging off").
- `report.md` for a real set lists RFP keys and numbers only; no wording, quotes or file names. A test asserts the report writer drops those fields when `real` is true.
- Audit entries are written by the pipeline into the throwaway database and discarded with it.
- Never logged: document text, truth values.

## Scale and performance
- Invented set: 12 RFPs, recorded answers, under 10 minutes in CI.
- Real set: 50 RFPs; RFPs run one after another so per-RFP time is comparable with NFR-01; the report flags any 50-page RFP over 10 minutes.

## Observability
- Log lines per RFP: `quality.rfp.done` (`rfp_key`, mode, seconds, cost, pass or fail per metric). No RFP text.
- The report itself is the metric output. Optional metric `quality_field_accuracy` pushed only from live runs.

## Tests
- **Unit:** each metric on hand-made results (a duplicate with and without a flag; a source on the wrong page; a number inside and outside tolerance; a class from the other manual); calibration table; the real-set guard; the report writer drops text for real sets.
- **Integration:** the harness on two invented RFPs end to end in `recorded` mode, with the database container.

| Requirement | Test |
|---|---|
| NFR-03 field accuracy | `test_nfr_03_field_accuracy_metric`: 9 of 10 truth fields matched gives 90% and passes |
| NFR-03 source reference | `test_nfr_03_source_reference_metric`: a value from `Areas!C5` matches truth `sheet`/`cell` |
| NFR-12 calibration | `test_nfr_12_calibration_table`: accuracy per band from known results |
| W §18.4 duplicates | `test_w184_duplicate_without_flag`: the W §17 two-retail-lines case counts 1 and fails |
| W §18.4 calculation | `test_w184_calculation_exact`: W §17 truth gives AM 486, LT 455, PM 452, Level 1 |

- **Fixtures:** the invented set and its recorded answers (rule 6), built by code.

## Out of scope
The pipeline stages themselves (B07 to B13a). Prompt writing (B10a, B11, B12b). Confirming W8 (TrafQuest and Google).

## Done
- [x] README §7 checklist
- [ ] `quality-invented` CI job green, report uploaded as an artifact
- [x] Every per-RFP result carries prompt, model and scorer versions and the commit SHA
- [x] Real-set guard tested; no real file, truth or report in the repo
- [ ] Written confirmation of W8 from TrafQuest collected before go-live
