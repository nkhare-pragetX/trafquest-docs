# B02a Schema part 1: auth, intake, reference data, rates, jobs, audit

**Branch:** `feature/be-b02a-schema-core` · **Depends on:** B01 · **Status:** see [README](README.md) §2

## Goal
Create the SQLAlchemy models and the first Alembic migration for the 30 tables README §4 marks "Created in B02a", with the W §19.1 changes applied. B03, B04 and B09 can then start in parallel. B02b adds the rest and closes the foreign keys that point from these tables into its tables.

## FRD IDs and workflow sections
- FRD data model (Module 1 to 3 "Data, provenance and audit" paragraphs); FR-LV-01 (a figure on a threshold goes to the upper band); FR-ZP-02 (folder path as provenance); FR-ZP-04, FR-XL-04 (files not read, with the reason); FR-AL-05, NFR-04 (audit on every write); NFR-05 (only hashes for passwords and tokens).
- W §19.1, W §3.3, W §4 (SHA-256 duplicates, read or not read), W §13 (session columns).
- README §4 changes 3, 5 and 8; README §5 BQ1, BQ6, FQ15, FQ8, FQ10.
- FRD 1.1 data model (the eight RFP statuses), FRD 1.1 FR-WS-02 (no DWG-specific reason), FRD 1.1 E12 (no reminder).

## Depends on
- B01: the PostgreSQL 18 image with `pg_trgm`, the CI `alembic check` step, and the `empty_database` and `db` fixtures.
- The scaffold: `app/db/base.py` (`Base`, `NAMING_CONVENTION`), `alembic/env.py`.

## Inputs and outputs
- **In:** DB design v2 (`Columns.tsv`, `Constraints.tsv`, `Indexes.tsv`, `Enums.tsv`, `Relationships.tsv`) for the tables below, plus README §4.
- **Out:**
  - `app/models/enums.py`: every enum as a `StrEnum`, values in DB design order. B02b adds its enums to the same file.
  - `app/models/{auth,audit,intake,jobs,admin,rates,extraction}.py`, and `app/models/__init__.py`, which imports every module.
  - `app/models/mixins.py`: `UuidPk`, `Timestamps`, `CreatedBy`.
  - `alembic/env.py` imports `app.models`.
  - `alembic/versions/0001_schema_core.py`.

## Rules
1. **Columns come from DB design v2**, table by table, with the changes in rule 9. Types, lengths, nullability, defaults, checks and `ON DELETE` actions are copied as written. Do not retype the design into this file: the TSVs are the column-level source.
2. **Names.** `Base.metadata` already applies `NAMING_CONVENTION`.
   - Checks get their short name (`CheckConstraint(..., name="score_range")` becomes `ck_audit_entry_score_range`).
   - Single-column FKs, PKs and simple indexes take the generated name. It matches the design's names.
   - Multi-column unique constraints, expression indexes and partial indexes get the design's full name with `name=`, because the convention only uses the first column.
   - No name is longer than 63 characters (checked: none in the design is).
3. **Primary keys:** `id uuid NOT NULL DEFAULT uuidv7()` (PostgreSQL 18). This replaces the design's `gen_random_uuid()` (README §3 Data). Exception: `setting` keeps its natural key `(setting_key, version_no)`.
4. **Timestamps:** `created_at` and `updated_at` are `timestamptz NOT NULL DEFAULT now()` on every table. `updated_at` uses an ORM `onupdate=func.now()`, which also covers Core `update()`. There is no trigger for it. Raw SQL updates must set it.
5. **Who:** `created_by` and `updated_by` are `uuid NULL` FKs to `app_user.id`, `ON DELETE RESTRICT`, where the design has them. Null only when the system wrote the row.
6. **Optimistic locking:** `lock_version integer NOT NULL DEFAULT 0`, mapped with `__mapper_args__ = {"version_id_col": ...}`. Every ORM update then adds `WHERE lock_version = :old` and raises `StaleDataError` on a lost race. Services compare the client's `baseVersion` first and raise `VersionConflict` (B03). In B02a it covers `app_user`, `location_exception`, `land_use_alias`, `setting` (added) and `rfp`, `rate_table_version` (already in the design).
7. **Soft delete:**
   - `app_user`: `status = 'deleted'` plus `deleted_at`, with `ck_app_user_deleted_consistent`.
   - `location_exception`, `land_use_alias`: `status = 'retired'` plus `valid_to`. An edit closes the old row and inserts a new version.
   - Nothing in these tables is hard-deleted. FKs are `RESTRICT`, as in `Relationships.tsv`.
8. **Enums** are native PostgreSQL types (`sa.Enum(StrEnumClass, name="…", values_callable=…)`), created explicitly in the migration. A value is added later with `ALTER TYPE … ADD VALUE` in the owning session's migration.
9. **W §19.1 changes in this migration** (README §4):

| Table or type | Change | Source |
|---|---|---|
| `source_document` | `folder_path varchar(500) NULL` (path inside the ZIP; null for a direct upload) | CR-01, FR-ZP-02 |
| `source_document` | `format document_format NOT NULL`; enum `document_format`: `pdf`, `scanned_pdf`, `docx`, `xlsx`, `zip`, `other`. Set from the first bytes at upload; B07 changes `pdf` to `scanned_pdf` | README §4.3 |
| `source_document` | `sha256_duplicate_of_id uuid NULL` FK to `source_document.id` `RESTRICT`; check `ck_source_document_not_self_duplicate`: `sha256_duplicate_of_id IS DISTINCT FROM id` | W §4 step 4 |
| `source_document` | `read_state document_read_state NOT NULL DEFAULT 'not_checked'`; enum `document_read_state`: `not_checked`, `read`, `not_read` | W §4 step 5 |
| `source_document` | `not_read_reason not_read_reason NULL`; enum values `unsupported_type`, `password_protected`, `corrupt`, `hidden_sheet`, `no_table`, `protected_workbook`, `low_confidence_page`, `duplicate` | FR-ZP-04, FR-XL-04; FRD 1.1 FR-WS-02 (a DWG is `unsupported_type`, no `dwg` value) |
| `source_document` | checks `ck_source_document_reason_iff_not_read`: `(read_state = 'not_read') = (not_read_reason IS NOT NULL)`; `ck_source_document_duplicate_has_original`: `not_read_reason IS DISTINCT FROM 'duplicate' OR sha256_duplicate_of_id IS NOT NULL` | README §4.3 |
| `document_status` | `uploaded` is already the first value and the default in v2: no change | README §4.3 |
| `study_level_band` | `upper_inclusive` becomes `upper_exclusive boolean NOT NULL DEFAULT true`; `lower_inclusive` stays (`DEFAULT true`); check `ck_study_level_band_half_open`: `lower_inclusive AND upper_exclusive`. `ck_study_level_band_bounds_order` stays | FR-LV-01, README §4.5 |
| `rfp_status` | replaced by the eight FRD 1.1 values, in this order: `uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed`. None of the design's values (`extracting`, `extraction_failed`, `needs_input`, `awaiting_review`, `ready_for_approval`, `generation_failed`, `drafted`) is created. `rfp.status` default becomes `'uploaded'` | FRD 1.1 data model, BQ1, FQ8 |
| `rfp` | `remind_on` is not created, and neither is its index `ix_rfp_remind_on` | FRD 1.1 E12, BQ6 |
| `rfp` | `ix_rfp_rate_table_version_id` keeps its columns; its partial condition becomes `status NOT IN ('approved','closed')` (was `'drafted'`) | FQ8 |
| `auth_session` | `keep_signed_in boolean NOT NULL DEFAULT false` is already in v2: no change | FQ15 |
| `background_job` | `request_id varchar(64) NULL`; `stage_checkpoint jsonb NULL` (last saved stage and its result keys). `uq_background_job_idempotency_key` stays global: keys start with the kind, so they are unique per kind. B06b adds `job_kind` value `intake` and the one-active-run index `uq_background_job_rfp_id_active_run` in its own migration | README §4.8, B06b |
| `job_kind` | adds `recalculation` (B06b recalculation run, B13b) | B06b |
| `rfp` | `processing_run_no integer NOT NULL DEFAULT 0`, check `ck_rfp_processing_run_non_negative`: `processing_run_no >= 0` | README §4.8 |
| `app_user`, `location_exception`, `land_use_alias`, `setting` | `lock_version integer NOT NULL DEFAULT 0` | README §4.8 |
| `app_user` | `ix_app_user_email_lower` becomes partial: `UNIQUE (lower(email)) WHERE status <> 'deleted'`, so a hidden account does not block its email (reported) | W §16.8 |
| `app_user` | `ix_app_user_full_name_lower` on `(lower(full_name))` `WHERE status <> 'deleted'`, the sort of `GET /users` (B03) | README §3 API |
| `rate_table_version` | `ck_rate_table_version_published_fields` becomes `CHECK (status NOT IN ('published','superseded') OR (published_at IS NOT NULL AND (published_by IS NOT NULL OR source = 'seed')))`: the seed load (B04) runs before any account exists | B04 |
| `land_use_alias` | `kind alias_kind NOT NULL DEFAULT 'wording'`; enum `alias_kind`: `wording`, `exclusion` | B19 |
| `land_use_alias` | `rate_class_id` becomes `NULL`; check `ck_land_use_alias_class_for_wording`: `kind <> 'wording' OR rate_class_id IS NOT NULL` | B19 |
| `land_use_alias` | index `ix_land_use_alias_manual_id_kind` on `(manual_id, kind)` | B19 |
| `emirate_onboarding` | `workbook_file_id uuid NULL` and `levels_file_id uuid NULL`, FKs to `stored_file.id`; `rate_import_id uuid NULL`, FK to `rate_import.id`; all `RESTRICT` | B19 |

10. **Foreign keys B02b closes.** These columns are created here without their FK, because the parent tables do not exist yet. Their indexes are created here.

| Column | Parent (B02b) | FK name |
|---|---|---|
| `rfp (jurisdiction_rule_id, jurisdiction_rule_version)` | `rule_version (rule_id, version_no)` | `fk_rfp_jurisdiction_rule_id_rule_version` |
| `audit_entry (rule_id, rule_version)` | `rule_version (rule_id, version_no)` | `fk_audit_entry_rule_id_rule_version` |
| `audit_entry.field_value_id` | `field_value.id` | `fk_audit_entry_field_value_id_field_value` |

   The pair checks `ck_rfp_rule_pair` and `ck_audit_entry_rule_pair` are created here.
11. **Immutable audit.** Function `tq_block_change()` raises an exception. Trigger `audit_entry_no_change` runs `BEFORE UPDATE OR DELETE ON audit_entry FOR EACH ROW`. B02b reuses the function for `rfp_snapshot`. The design suggests monthly partitions. Not done: about 150,000 rows a year (300 per RFP, 500 RFPs) do not need them. shortcut: plain table, partition by month if it passes about 10 million rows.
12. **Extensions:** `CREATE EXTENSION IF NOT EXISTS pg_trgm` first. It is needed by the `gin_trgm_ops` indexes on `coefficient.class_name`, `development.name_normalized`, `land_use_alias.wording_normalized` and `location_exception.match_value_normalized`.

### Tables and types by domain

| Domain, module | Tables | Enum types | Notable constraints |
|---|---|---|---|
| Auth, `auth.py` | `app_user`, `auth_session`, `sign_in_attempt` | `user_status`, `session_revoke_reason`, `sign_in_failure_reason` | partial unique lower email; `uq_auth_session_token_hash`; `ck_auth_session_expiry_order`, `ck_auth_session_revoked_consistent`; `ck_sign_in_attempt_reason_iff_failed` |
| Audit, `audit.py` | `audit_entry` | `audit_action`, `value_driver`, `precedence_level` | `ck_audit_entry_rule_pair`, `ck_audit_entry_score_range`; no-change trigger |
| Intake, `intake.py` | `stored_file`, `development`, `rfp`, `source_document`, `document_page` | `storage_backend`, `rfp_status`, `prior_tis_source`, `jurisdiction_decided_by`, `study_type`, `grouping_choice`, `document_kind`, `document_status`, `extraction_method`, `document_format`, `document_read_state`, `not_read_reason` | `uq_rfp_reference`; `ck_rfp_closed_consistent`; `uq_stored_file_storage_key`; `uq_document_page_source_document_id_page_no`; rule 9 checks |
| Jobs, `jobs.py` | `background_job` | `job_kind`, `job_status` | `ck_background_job_attempt_range`; `uq_background_job_idempotency_key` |
| Admin, `admin.py` | `emirate`, `manual`, `manual_parking_type`, `study_level_scheme`, `study_level_scheme_version`, `study_level_band`, `location_exception`, `land_use_alias`, `emirate_onboarding`, `setting`, `health_check_result` | `emirate_code`, `manual_status`, `config_version_status`, `record_status`, `location_exception_kind`, `location_match_type`, `onboarding_status`, `alias_kind`, `setting_key`, `health_component`, `health_status`, `rate_zone` | one published scheme version; `ck_location_exception_target_matches_kind`; one current setting per key (`ix_setting_setting_key`); `ck_emirate_live_needs_manual` |
| Rates, `rates.py` | `rate_variable`, `rate_class`, `rate_table_version`, `coefficient`, `coefficient_rate`, `coefficient_parking_rate`, `rate_import`, `rate_import_change` | `rate_table_status`, `rate_table_source`, `day_type`, `peak_period`, `import_purpose`, `import_status`, `import_change_type`, `import_decision` | one draft and one published version per manual (partial uniques); `ck_rate_class_class_code_format`; In and Out shares between 0 and 1; `ck_coefficient_override_needs_reason` |
| Extraction, `extraction.py` | `llm_call` | `llm_purpose`, `deployment_mode`, `llm_status` | none beyond FKs |

`rate_zone`, `day_type`, `peak_period`, `job_status`, `record_status`, `value_driver` and `precedence_level` are also used by B02b tables. They are created here, once.

## Data
- **Writes:** schema only. About 30 tables, 43 enum types (39 from the design plus 4 new), and about 65 indexes besides the primary keys.
- **Index policy:**
  - Create every index `Indexes.tsv` lists for these tables, with the rule 9 changes.
  - Do not index every FK: rows are never hard-deleted, so `RESTRICT` checks on parents are rare.
  - A session that adds a list filter or sort adds its index in its own migration and names it in its Data section.
- **Downgrade of `0001_schema_core`:** drop the trigger and `tq_block_change()`, drop the tables in reverse dependency order, drop the enum types, then `DROP EXTENSION IF EXISTS pg_trgm`. Alembic's generated drops are reviewed by hand, since autogenerate does not drop enum types.
- **Seed data:** none. B04 seeds emirates, manuals, rates, study levels, settings defaults and the CBD list.

## API
None. Other sessions import the models from `app.models.<domain>` and the enums from `app.models.enums`.

## Background jobs
None.

## Errors
None. Database errors from these constraints are turned into `AppError`s by the owning services.

## Security and audit
- `app_user.password_hash` and `auth_session.token_hash` hold hashes only. No model `__repr__` prints them; a unit test checks it.
- `audit_entry` cannot be changed or deleted, even by the app's database user (trigger).
- No data rows. Nothing personal in the migration.

## Scale and performance
Volumes from `Table_Index.tsv`: tens of users, about 500 RFPs a year, about 80 pages per RFP, about 200 `llm_call` and about 300 `audit_entry` rows per RFP, about 2,000 `coefficient_rate` rows per rate version. Every planned query has its index in the design list.

## Observability
None at run time. The migration logs nothing beyond Alembic's own lines.

## Tests
- **Unit**
  - The tables in `Base.metadata` equal the 30 README §4 names for B02a.
  - Every enum in `app/models/enums.py` matches `Enums.tsv` order, plus the rule 9 values. `rfp_status` has exactly the eight FRD 1.1 values and `not_read_reason` has no `dwg`.
  - `rfp` has no `remind_on` column.
  - The naming convention gives `ck_audit_entry_score_range` and `fk_auth_session_user_id_app_user`.
  - No model repr contains `password_hash` or `token_hash`.
- **Integration** (`empty_database`, B01)
  - `upgrade head`, then `downgrade base`, then `upgrade head` all pass on an empty database, and no enum type or table is left after the downgrade.
  - `alembic check` reports no difference.
  - `id` defaults are UUID version 7.
  - Two accounts `A@example.test` and `a@example.test` fail; after the first is `deleted`, the second succeeds.
  - `UPDATE` and `DELETE` on `audit_entry` raise.
  - A band with `upper_exclusive = false` is refused.
  - A `published` rate version with `published_by` null is refused unless `source = 'seed'`.
  - A `land_use_alias` of kind `wording` without `rate_class_id` is refused; kind `exclusion` without it is accepted.
  - A new `rfp` row gets status `uploaded`.
  - `source_document` with `read_state = 'not_read'` and no reason is refused; `duplicate` without `sha256_duplicate_of_id` is refused.
  - A second `background_job` with the same `idempotency_key` fails.
  - A stale `lock_version` update on `app_user` raises `StaleDataError`.
- **Acceptance:** none. The AC IDs are tested by the owning sessions.
- **Fixtures:** none. Rows in tests are built inline with invented values (`engineer@example.test`, RFP `RFP-0000-001`).

## Out of scope
- B02b tables, their enums, the pgvector extension, and the three FKs in rule 10.
- Seed data (B04). All logic and APIs (owners in README §4).
- Procrastinate's tables (B06b).

## As built (G1, 17 December 2026)
- Migration `alembic/versions/0001_schema_core.py` holds a frozen copy of the enum values; a unit test checks it equals `app/models/enums.py`.
- The `emirate_onboarding.rate_import_id` FK closes a cycle with `rate_import.emirate_onboarding_id`, so it is added after both tables (`use_alter`).
- SQLAlchemy sets `lock_version` to 1 on an ORM insert; the column default 0 applies to raw SQL inserts only.
- Checked against the database: every design constraint and index exists except the three rule 10 FKs (B02b) and `ix_rfp_remind_on`; the extras are the rule 9 additions.

## Done
- [ ] README §7 checklist
- [ ] Every README §4 change for B02a is applied, and listed in the PR description
- [ ] Upgrade, downgrade, upgrade passes on an empty database in CI
- [ ] `alembic check` is clean
