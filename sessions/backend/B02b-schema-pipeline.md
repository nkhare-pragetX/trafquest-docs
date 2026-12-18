# B02b Schema part 2: extraction, calculation, review, rules, chat, output

**Branch:** `feature/be-b02b-schema-pipeline` · **Depends on:** B02a · **Status:** see [README](README.md) §2

## Goal
Create the models and the second Alembic migration for the 38 tables README §4 marks "Created in B02b", with the W §19.1 changes: the new `fact` and `search_chunk` tables, sheet and cell sources, the new flag reasons, and no `review_section_state`. Close the three foreign keys from B02a tables into these tables, and install pgvector.

## FRD IDs and workflow sections
- FR-EX-06 (score parts, caps), FR-EX-08 (value source, rule version link), FR-XL-03 (file, sheet and cell or row reference), FR-CL-01 (one thread per RFP plus a general thread), FR-OP-01 (gate: every flag reviewed), NFR-04 (every value traces to a source, an action or a rule version).
- W §19.1, W §6.3 to §6.5 (fact, checks, score), W §7.5 (fact outcomes), W §10.1 (flags), W §11.2 (RAG pieces).
- README §4 changes 1, 2, 4, 6, 7 and 8; README §5 FQ9, FQ14, BQ22.
- FRD 1.1 FR-QR-03, AC-QR-03 (provisional totals), FRD 1.1 AC-IN-07 (skipped and corrupted documents are flags), FRD 1.1 FR-AM-01 (no separate needs-input email).

## Depends on
- B02a:
  - `app/models/mixins.py` and `app/models/enums.py`
  - the shared enum types (`rate_zone`, `day_type`, `peak_period`, `job_status`, `record_status`, `value_driver`, `precedence_level`)
  - `tq_block_change()`
  - the columns `rfp.jurisdiction_rule_id`/`jurisdiction_rule_version`, `audit_entry.rule_id`/`rule_version` and `audit_entry.field_value_id`
- B01: `empty_database`, and CI `alembic check`.

## Inputs and outputs
- **In:** DB design v2 TSVs for the tables below. README §4. W §6.3 and §11.2 for the two new tables.
- **Out:**
  - `app/models/{calculation,review,rules,chat,output}.py`
  - additions to `app/models/extraction.py` and `app/models/enums.py`
  - FK constraints added to the `rfp` and `audit_entry` models
  - `alembic/versions/0002_schema_pipeline.py`

## Rules
1. **Same conventions as B02a, rules 1 to 8:** columns from the design, naming through `app/db/base.py`, `uuidv7()` keys, `created_at`/`updated_at` with ORM `onupdate`, `created_by`, `lock_version` as `version_id_col`, native enums, `RESTRICT` FKs.
   - `lock_version` here: `output_template` (added), and `rule`, `email_draft`, `proposal` (already in the design).
   - Soft delete here: `rule` (`status = 'deleted'` plus `deleted_at`) and `output_template` (`status = 'retired'`).
2. **Extensions:** `CREATE EXTENSION IF NOT EXISTS vector` first. The migration role must be allowed to create it (the default user on managed PostgreSQL; superuser in the B01 image). New dependency: `pgvector` (Python, for the `Vector` type), approval first (README §3).
3. **W §19.1 changes in this migration:**

| Table or type | Change | Source |
|---|---|---|
| `fact` | New table, rule 4 | W §6.3, §7.5 |
| `field_value_source` | Adds `sheet_name varchar(31) NULL` and `cell_ref varchar(32) NULL` (a cell such as `C7`, or a row range such as `A7:F7`). `page_no` becomes `NULL` | FR-XL-03 |
| `field_value_source` | `ck_field_value_source_page_or_cell`: `page_no IS NOT NULL OR cell_ref IS NOT NULL`. `ck_field_value_source_sheet_with_cell`: `(sheet_name IS NULL) = (cell_ref IS NULL)`. `source_document_id` stays `NOT NULL`, so the check always applies. `ck_field_value_source_page_positive` stays (null passes) | README §4.2 |
| `review_section_state` | Not created, and neither is enum `section_confirm_state` | W §2, FQ14 |
| `review_item.section_no` | Stays `smallint NULL` with its 1–9 check, for the audit export only | FQ14 |
| `field_value` | `review_section_no` stays nullable. Its index `ix_field_value_rfp_id_review_section_no` is not created: no query uses sections (reported) | FQ14 |
| `search_chunk` | New table, rule 5 | W §11.2 |
| `review_reason` | Created with the design values plus `possible_duplicate`, `ocr_mismatch`, `zone_unclear`, `structure_unclear`, `skipped_document`, `corrupted_document`, `superseded_class`, `missing_value`, and also `location_exception` (W §10.1 lists it; beyond README §4, reported). There is no `unread_file` | W §10.1, FRD 1.1 AC-IN-07 |
| `output_template` | `lock_version integer NOT NULL DEFAULT 0` | README §4.8 |
| `template_kind` | Created without `needs_input_email`: `tg_sheet`, `proposal`, `cover_email`, `clarification_email` | FRD 1.1 FR-AM-01, BQ22 |
| `email_kind` | Created without `needs_input`: `clarification`, `cover` | FRD 1.1 FR-AM-01, BQ22 |
| `output_approval` | `fee_amount` and `fee_currency` become `NULL`: no fee field for now | BQ24 |
| `review_item` | `ck_review_item_flag_has_section` is not created: flags have no section once sections are gone (reported, G2 build) | FQ14 |
| `calculation_period_total`, `calculation_parking_total` | The four ROUNDUP checks use `ceiling(round(x, 6))`, which takes in B05's `b05_roundup_six_decimals` | W §9 |
| `calculation` | `is_provisional boolean NOT NULL DEFAULT false`: true when a line was left out of the totals because of an open `missing_input` item (B05). Not in DB design v2 (reported) | FRD 1.1 FR-QR-03, AC-QR-03 |
| `calculation_period_total` | `ck_calculation_period_total_in_roundup`, `_out_roundup`, `_total_roundup` become `x_rounded = ceiling(round(x_raw, 6))` (was `ceiling(x_raw)`) | W §9, B05 |
| `calculation_parking_total` | `ck_calculation_parking_total_roundup` becomes `requirement_rounded = ceiling(round(requirement_raw, 6))` | W §9, B05 |

4. **`fact`** (`app/models/extraction.py`). One row per fact Gemini returned (B10a), checked and scored (B10b), given an outcome (B11).

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | uuid | no | `uuidv7()` |
| `rfp_id` | uuid | no | FK `rfp` |
| `source_document_id` | uuid | no | FK `source_document` |
| `document_page_id` | uuid | yes | FK `document_page` |
| `llm_call_id` | uuid | yes | FK `llm_call`: the call that returned it |
| `processing_run_no` | integer | no | `rfp.processing_run_no` of the run. A retry replaces the rows of its run |
| `model_fact_key` | varchar(40) | yes | The model's `fact_id`, for example `f-0183` |
| `page_no`, `sheet_name`, `cell_ref`, `section` | integer, varchar(31), varchar(32), varchar(300) | yes | `where`. Same checks as `field_value_source` |
| `box` | numeric(10,2)[] | yes | `ck_fact_box_four`: `box IS NULL OR cardinality(box) = 4` |
| `quote` | text | no | Verbatim snippet |
| `use_wording` | varchar(300) | yes | |
| `place_plot`, `place_building`, `place_level` | varchar(40), varchar(120), varchar(40) | yes | `place` |
| `measure` | varchar(40) | yes | Validated in B10a against `rate_variable.code` and the W §6.2 list |
| `value_numeric`, `value_text`, `unit` | numeric(18,6), text, varchar(20) | yes | Original reading. A fact may have no number |
| `value_converted`, `unit_converted` | numeric(18,6), varchar(20) | yes | After conversion in code (W §6.4 step 4) |
| `covers` | `fact_covers` | yes | `one_use`, `total_of_several`, `per_floor`, `per_unit`, `maximum_allowed` |
| `state` | `fact_state` | yes | `existing`, `proposed`, `approved`, `permissible` |
| `phase`, `option_label` | varchar(80) | yes | |
| `attributes` | jsonb | no | Default `'{}'` |
| `quote_found` | boolean | yes | Set by B10b |
| `ocr_value` | numeric(18,6) | yes | The OCR reading when it differs (`ocr_mismatch`) |
| `confidence_score` | smallint | yes | `ck_fact_score_range`: 0–100 |
| `confidence_parts` | jsonb | yes | `{ ocr, model, grounding, agreement }` (FR-EX-06) |
| `outcome` | `fact_outcome` | yes | `used`, `supports`, `conflict`, `superseded`, `total_or_part`, `excluded`, `rejected`, `context`. Null until B11 runs |
| `outcome_note` | varchar(300) | yes | |
| `land_use_line_id` | uuid | yes | FK `land_use_line`. One column, so a fact is never `used` on two lines |

   - Checks:
     - `ck_fact_used_has_line`: `outcome IS DISTINCT FROM 'used' OR land_use_line_id IS NOT NULL`
     - `ck_fact_page_or_cell`
     - `ck_fact_sheet_with_cell`
   - Indexes:
     - `ix_fact_rfp_id_processing_run_no`
     - `ix_fact_source_document_id_page_no`
     - `ix_fact_land_use_line_id`
5. **`search_chunk`** (`app/models/chat.py`). Text pieces for chat search (B17a).

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | uuid | no | |
| `source_kind` | `search_source_kind` | no | `rfp_document`, `rule_book`, `rate_class`, `rule` |
| `rfp_id` | uuid | yes | FK `rfp`. Null for shared content (rule book, class descriptions, rules) |
| `source_document_id` | uuid | yes | FK `source_document` |
| `page_no`, `sheet_name`, `cell_ref` | integer, varchar(31), varchar(32) | yes | Where the piece starts |
| `rate_class_id` | uuid | yes | FK `rate_class` |
| `rule_id`, `rule_version` | uuid, integer | yes | FK `rule_version (rule_id, version_no)`, as a pair |
| `chunk_no` | integer | no | Order inside the source |
| `content` | text | no | 300 to 800 tokens; a table is never cut |
| `token_count` | integer | yes | |
| `embedding` | vector(768) | yes | Null until embedded |
| `embedding_model` | varchar(80) | yes | Model ID, so a model change can re-embed |
| `content_tsv` | tsvector | no | `GENERATED ALWAYS AS (to_tsvector('simple', content)) STORED`. The `simple` dictionary keeps class codes and plot numbers exact |

   - Checks:
     - `ck_search_chunk_rfp_document_scoped`: `source_kind <> 'rfp_document' OR (rfp_id IS NOT NULL AND source_document_id IS NOT NULL)`
     - `ck_search_chunk_rule_pair`
   - Indexes:
     - `ix_search_chunk_rfp_id_source_kind` (btree). Search filters by RFP first.
     - `ix_search_chunk_content_tsv` (GIN).
   - No vector index: a per-RFP filtered exact scan over a few hundred rows is fast enough. shortcut: exact cosine scan; B17a adds HNSW if search passes 200 ms.
6. **FK cycles.**
   - Inside B02b:
     - `rule (id, current_version)` → `rule_version`, against `rule_version.rule_id` → `rule`.
     - The three `land_use_line.*_field_value_id` → `field_value`, against `field_value.land_use_line_id` → `land_use_line`.
   - Both are declared with `use_alter=True` and added with `op.create_foreign_key` after the tables. The second cycle is broken at `field_value.land_use_line_id` (`fk_field_value_land_use_line_id_land_use_line`), one FK instead of three (reported, G2 build).
   - Into B02a tables, added at the end of the upgrade:
     - `fk_rfp_jurisdiction_rule_id_rule_version`: `rfp (jurisdiction_rule_id, jurisdiction_rule_version)` → `rule_version (rule_id, version_no)`, `RESTRICT`
     - `fk_audit_entry_rule_id_rule_version`: `audit_entry (rule_id, rule_version)` → `rule_version (rule_id, version_no)`, `RESTRICT`
     - `fk_audit_entry_field_value_id_field_value`: `audit_entry.field_value_id` → `field_value.id`, `RESTRICT`
   - The FK is declared on the B02a model in this PR, so `alembic check` stays clean.
7. **Immutable snapshot.** Trigger `rfp_snapshot_no_change`, `BEFORE UPDATE OR DELETE`, using `tq_block_change()` (the design marks the snapshot immutable).

### Tables and types by domain

| Domain, module | Tables | Enum types | Notable constraints |
|---|---|---|---|
| Extraction, `extraction.py` | `fact`, `field_value`, `field_value_source`, `field_value_input` | `value_kind`, `source_precedence`, `confidence_band`, `confidence_cap`, `fact_covers`, `fact_state`, `fact_outcome` | one chosen source per value (`ix_field_value_source_field_value_id`, partial on `is_chosen`); `uq_field_value_source_field_value_id_option_index`; page or cell |
| Calculation, `calculation.py` | `rfp_development`, `development_signal`, `rfp_plot`, `calc_option`, `land_use_line`, `client_tg_line`, `calculation`, `calculation_line`, `calculation_line_period`, `calculation_line_parking`, `calculation_period_total`, `calculation_parking_total`, `rfp_snapshot` | `plot_scope`, `class_matched_by`, `quantity_basis`, `plan_b_ladder`, `line_exclusion_reason`, `client_tg_result`, `calc_status`, `level_decision`, `firmness` | one working calculation per option (`ix_calculation_calc_option_id`); one governing period (`ix_calculation_period_total_calculation_id`); one client-chosen option; snapshot trigger |
| Review, `review.py` | `review_item`, `correction` | `review_item_kind`, `review_reason`, `review_item_status`, `gap_resolution`, `correction_channel`, `learn_choice` | one live flag per value and reason (`ix_review_item_field_value_id_reason`); `ix_correction_rfp_id_condition_key`; step range 1–7 |
| Rules, `rules.py` | `rule_type`, `rule`, `rule_version`, `rule_conflict`, `rule_event`, `rule_read` | `rule_stage`, `rule_affects`, `rule_status`, `rule_scope_kind`, `conflict_status`, `conflict_decision`, `rule_event_action`, `rule_read_kind` | `pk_rule_version (rule_id, version_no)`; open conflicts index |
| Chat, `chat.py` | `chat_thread`, `chat_message`, `chat_read_state`, `search_chunk` | `chat_thread_kind`, `chat_author_kind`, `chat_command`, `message_status`, `search_source_kind` | one RFP thread per RFP and one general thread per user (partial uniques) |
| Output, `output.py` | `output_template`, `template_version`, `email_draft`, `generated_output`, `output_approval`, `proposal`, `proposal_edit`, `export_job`, `export_job_rfp` | `template_kind`, `template_version_status`, `placeholder_check_status`, `email_kind`, `proposal_status`, `proposal_edit_status`, `output_kind`, `output_status`, `export_kind`, `export_origin`, `export_label` | one published version per template |

## Data
- **Writes:** schema only. 38 tables, 46 enum types (42 from the design without `section_confirm_state`, plus 4 new), and about 67 indexes besides the primary keys.
- **Index policy:** as in B02a. Every index in `Indexes.tsv` for these tables, minus `ix_field_value_rfp_id_review_section_no` and the `review_section_state` index, plus those in rules 4 and 5. Later list filters bring their own index.
- **Downgrade of `0002_schema_pipeline`:**
  1. Drop the three FKs into B02a tables.
  2. Drop the two `use_alter` FKs.
  3. Drop the snapshot trigger.
  4. Drop the 38 tables in reverse dependency order.
  5. Drop the 46 enum types.
  6. `DROP EXTENSION IF EXISTS vector`.

  B02a's tables and `tq_block_change()` stay.
- **Seed data:** none. Rule types are seeded by B16 and templates by B15.

## API
None. Models are imported from `app.models.<domain>`.

## Background jobs
None.

## Errors
None.

## Security and audit
- `search_chunk.rfp_id` is the scoping key for chat search. Shared content has no RFP, and RFP text always has one (check). B17a filters on it before ranking (W §11.2).
- `fact.quote`, `search_chunk.content`, `field_value_source.quote` hold RFP text. They are never logged, and model reprs leave them out (unit test).
- `rfp_snapshot` cannot be changed once written.

## Scale and performance
- About 150 `field_value`, 170 `field_value_source` and 40 `calculation_line_period` per calculation, and about 300 `fact` and 400 `search_chunk` per RFP (W §18.3: 15 to 36 pages, plus shared content of a few thousand chunks).
- Searches filter by `rfp_id` (btree), then rank by vector distance and `ts_rank` on the GIN index.

## Observability
None at run time.

## Tests
- **Unit**
  - The tables in `Base.metadata` equal the 68 README §4 names. `review_section_state` is absent.
  - `review_reason` has the 9 added values and no `unread_file`.
  - `template_kind` has no `needs_input_email`; `email_kind` has no `needs_input`.
  - No model repr contains `quote`, `content` or `password_hash`.
- **Integration** (`empty_database`)
  - `upgrade head`, then `downgrade base`, then `upgrade head` passes.
  - After `downgrade -1`, the tables are exactly B02a's 30 and no B02b enum type is left.
  - `vector` is installed after upgrade and gone after downgrade.
  - A `field_value_source` with neither page nor cell is refused. One with `sheet_name='Areas'`, `cell_ref='C7'` and no page is accepted.
  - A `fact` with `outcome='used'` and no line is refused.
  - A `search_chunk` of kind `rfp_document` without `rfp_id` is refused. `content_tsv` matches `'115-A'` exactly.
  - An `audit_entry` pointing at a missing `field_value` is refused (the closed FK).
  - `UPDATE rfp_snapshot` raises.
  - A period total with `total_raw = 12.0000001` and `total_rounded = 12` is accepted (round to 6 decimals first); `12.000001` needs 13.
- **Acceptance:** none. The owning sessions test the AC IDs.
- **Fixtures:** none. Inline invented rows (plot `0000000`, "Example Harbour").

## Out of scope
- Logic for every table (owners in README §4). Rule type seeds (B16). Template seeds (B15). Vector index tuning (B17a).
- B02a tables. Procrastinate's schema (B06b).

## Done
- [ ] README §7 checklist
- [ ] Every README §4 change for B02b applied and listed in the PR description
- [ ] The three cross-migration FKs exist after upgrade and are gone after `downgrade -1`
- [ ] Upgrade, downgrade, upgrade passes on an empty database in CI. `alembic check` is clean
