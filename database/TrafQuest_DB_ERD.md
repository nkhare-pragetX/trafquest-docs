# TrafQuest TG — Database ERD (Mermaid)

Generated from the same schema definition as `TrafQuest_DB_Design_v2.xlsx` (67 tables). The workbook is the full reference: types with precision, nullability, defaults, checks and indexes.

**How to read it**

- `||--o{` one-to-many (required parent) · `|o--o{` one-to-many (optional parent) · `||--o|` one-to-one.
- The label on a line is the foreign-key column on the child table.
- `PK` primary key · `FK` foreign key · `UK` unique.
- Left out to keep the diagrams readable: `created_at`, `updated_at` (on every table) and `created_by` / `updated_by` → `app_user` (on most tables).
- In the domain diagrams, a table from another domain appears as an empty box.
- Types: length and precision are dropped (`numeric(12,6)` shows as `numeric`); `_array` means a Postgres array. Other type names are Postgres enums (see the Enums sheet).

> Mermaid renders at most 50,000 characters per diagram, and this whole file is larger. Do not paste the whole file into a Mermaid editor: paste one mermaid code block at a time, or open the matching file in `erd/` (one `.mmd` file per diagram).

## Contents

1. [Overview: all tables](#overview-all-tables)
2. [Auth](#auth)
3. [Intake](#intake)
4. [Extraction](#extraction)
5. [Calculation](#calculation)
6. [Rates](#rates)
7. [Rules](#rules)
8. [Chat](#chat)
9. [Output](#output)
10. [Admin](#admin)
11. [Audit](#audit)

## Overview: all tables

Relationships only, no columns. Links from app_user to the tables that record who did something are shown in each domain diagram, not here.

```mermaid
erDiagram
    app_user ||--o{ auth_session : "user_id"
    app_user |o--o{ sign_in_attempt : "user_id"
    auth_session |o--o{ sign_in_attempt : "auth_session_id"
    manual |o--o{ emirate : "default_manual_id"
    study_level_scheme |o--o{ emirate : "study_level_scheme_id"
    manual ||--o{ manual_parking_type : "manual_id"
    study_level_scheme ||--o{ study_level_scheme_version : "study_level_scheme_id"
    study_level_scheme_version ||--o{ study_level_band : "study_level_scheme_version_id"
    manual |o--o{ location_exception : "manual_id"
    emirate |o--o{ location_exception : "resolves_emirate_id"
    manual ||--o{ land_use_alias : "manual_id"
    rate_class ||--o{ land_use_alias : "rate_class_id"
    manual ||--o{ rate_class : "manual_id"
    manual ||--o{ rate_table_version : "manual_id"
    rate_table_version |o--o{ rate_table_version : "based_on_version_id"
    stored_file |o--o{ rate_table_version : "source_file_id"
    rate_table_version ||--o{ coefficient : "rate_table_version_id"
    rate_class ||--o{ coefficient : "rate_class_id"
    rate_variable |o--o{ coefficient : "rate_variable_id"
    rate_class |o--o{ coefficient : "superseded_by_rate_class_id"
    coefficient ||--o{ coefficient_rate : "rate_table_version_id, rate_class_id"
    manual_parking_type ||--o{ coefficient_parking_rate : "manual_parking_type_id"
    coefficient ||--o{ coefficient_parking_rate : "rate_table_version_id, rate_class_id"
    manual |o--o{ rate_import : "manual_id"
    emirate_onboarding |o--o{ rate_import : "emirate_onboarding_id"
    rate_table_version |o--o{ rate_import : "target_rate_table_version_id"
    stored_file ||--o{ rate_import : "stored_file_id"
    background_job |o--o{ rate_import : "background_job_id"
    rate_import ||--o{ rate_import_change : "rate_import_id"
    emirate ||--o{ emirate_onboarding : "emirate_id"
    manual |o--o{ emirate_onboarding : "same_method_as_manual_id"
    manual |o--o{ emirate_onboarding : "resulting_manual_id"
    development ||--o{ rfp : "development_id"
    rfp |o--o{ rfp : "revision_of_rfp_id"
    emirate |o--o{ rfp : "emirate_id"
    manual |o--o{ rfp : "manual_id"
    location_exception |o--o{ rfp : "jurisdiction_location_exception_id"
    rate_table_version |o--o{ rfp : "rate_table_version_id"
    rule_version |o--o{ rfp : "jurisdiction_rule_id, jurisdiction_rule_version"
    rfp ||--o{ rfp_plot : "rfp_id"
    rfp_development |o--o{ rfp_plot : "rfp_development_id"
    field_value |o--o{ rfp_plot : "field_value_id"
    rfp ||--o{ source_document : "rfp_id"
    stored_file ||--o{ source_document : "stored_file_id"
    stored_file |o--o{ source_document : "archive_file_id"
    source_document ||--o{ document_page : "source_document_id"
    rfp |o--o{ llm_call : "rfp_id"
    source_document |o--o{ llm_call : "source_document_id"
    rfp ||--o{ field_value : "rfp_id"
    rfp_development |o--o{ field_value : "rfp_development_id"
    land_use_line |o--o{ field_value : "land_use_line_id"
    field_value |o--o{ field_value : "superseded_by_id"
    land_use_alias |o--o{ field_value : "set_by_alias_id"
    llm_call |o--o{ field_value : "llm_call_id"
    field_value |o--o{ field_value : "lowest_input_field_value_id"
    rule_version |o--o{ field_value : "set_by_rule_id, set_by_rule_version"
    field_value ||--o{ field_value_source : "field_value_id"
    source_document ||--o{ field_value_source : "source_document_id"
    document_page |o--o{ field_value_source : "document_page_id"
    field_value ||--o{ field_value_input : "field_value_id"
    field_value ||--o{ field_value_input : "input_field_value_id"
    rfp ||--o{ rfp_development : "rfp_id"
    rfp ||--o{ development_signal : "rfp_id"
    field_value |o--o{ development_signal : "field_value_id"
    rfp_development ||--o{ calc_option : "rfp_development_id"
    field_value |o--o{ calc_option : "field_value_id"
    rfp_development ||--o{ land_use_line : "rfp_development_id"
    calc_option ||--o{ land_use_line : "calc_option_id"
    field_value |o--o{ land_use_line : "wording_field_value_id"
    rate_class |o--o{ land_use_line : "rate_class_id"
    field_value |o--o{ land_use_line : "class_field_value_id"
    land_use_alias |o--o{ land_use_line : "set_by_alias_id"
    field_value |o--o{ land_use_line : "quantity_field_value_id"
    rule_version |o--o{ land_use_line : "set_by_rule_id, set_by_rule_version"
    rfp ||--o{ client_tg_line : "rfp_id"
    land_use_line |o--o{ client_tg_line : "platform_land_use_line_id"
    field_value |o--o{ client_tg_line : "field_value_id"
    rfp ||--o{ rfp_snapshot : "rfp_id"
    rate_table_version ||--o{ rfp_snapshot : "rate_table_version_id"
    rfp ||--o{ calculation : "rfp_id"
    rfp_development ||--o{ calculation : "rfp_development_id"
    calc_option ||--o{ calculation : "calc_option_id"
    rfp_snapshot |o--o{ calculation : "snapshot_id"
    rate_table_version ||--o{ calculation : "rate_table_version_id"
    study_level_scheme_version ||--o{ calculation : "study_level_scheme_version_id"
    study_level_band |o--o{ calculation : "calculated_level_band_id"
    study_level_band |o--o{ calculation : "decided_level_band_id"
    field_value |o--o{ calculation : "swing_field_value_id"
    calculation ||--o{ calculation_line : "calculation_id"
    land_use_line ||--o{ calculation_line : "land_use_line_id"
    coefficient ||--o{ calculation_line : "rate_table_version_id, rate_class_id"
    calculation_line ||--o{ calculation_line_period : "calculation_line_id"
    calculation_line ||--o{ calculation_line_parking : "calculation_line_id"
    manual_parking_type ||--o{ calculation_line_parking : "manual_parking_type_id"
    calculation ||--o{ calculation_period_total : "calculation_id"
    calculation ||--o{ calculation_parking_total : "calculation_id"
    manual_parking_type ||--o{ calculation_parking_total : "manual_parking_type_id"
    rfp ||--o{ review_section_state : "rfp_id"
    rfp ||--o{ review_item : "rfp_id"
    rfp_development |o--o{ review_item : "rfp_development_id"
    land_use_line |o--o{ review_item : "land_use_line_id"
    field_value |o--o{ review_item : "field_value_id"
    calculation |o--o{ review_item : "calculation_id"
    rate_table_version |o--o{ review_item : "rate_table_version_id"
    field_value |o--o{ review_item : "resolved_field_value_id"
    rfp ||--o{ correction : "rfp_id"
    field_value |o--o{ correction : "previous_field_value_id"
    field_value |o--o{ correction : "new_field_value_id"
    rule |o--o{ correction : "resulting_rule_id"
    chat_message |o--o{ correction : "chat_message_id"
    chat_message |o--o{ correction : "question_message_id"
    rule_version ||--o{ rule : "id, current_version"
    rule ||--o{ rule_version : "rule_id"
    rule_type ||--o{ rule_version : "rule_type_id"
    manual |o--o{ rule_version : "scope_manual_id"
    development |o--o{ rule_version : "scope_development_id"
    rfp |o--o{ rule_version : "source_rfp_id"
    chat_message |o--o{ rule_conflict : "raised_message_id"
    chat_message |o--o{ rule_conflict : "outcome_message_id"
    rule_version ||--o{ rule_conflict : "new_rule_id, new_rule_version"
    rule_version ||--o{ rule_conflict : "active_rule_id, active_rule_version"
    rule ||--o{ rule_event : "rule_id"
    rule_conflict |o--o{ rule_event : "rule_conflict_id"
    rfp |o--o{ rule_event : "rfp_id"
    rule_version |o--o{ rule_event : "rule_id, version_no"
    chat_message ||--o{ rule_read : "chat_message_id"
    rule_conflict |o--o{ rule_read : "rule_conflict_id"
    rule_version ||--o{ rule_read : "rule_id, rule_version"
    rfp |o--o{ chat_thread : "rfp_id"
    chat_thread ||--o{ chat_message : "chat_thread_id"
    chat_message |o--o{ chat_message : "reply_to_message_id"
    llm_call |o--o{ chat_message : "llm_call_id"
    chat_thread ||--o{ chat_read_state : "chat_thread_id"
    chat_message |o--o{ chat_read_state : "last_read_message_id"
    output_template ||--o{ template_version : "output_template_id"
    stored_file |o--o{ template_version : "stored_file_id"
    rfp ||--o{ email_draft : "rfp_id"
    review_item |o--o{ email_draft : "review_item_id"
    template_version ||--o{ email_draft : "template_version_id"
    rfp ||--o{ proposal : "rfp_id"
    rfp_snapshot ||--o{ proposal : "snapshot_id"
    template_version ||--o{ proposal : "template_version_id"
    background_job |o--o{ proposal : "background_job_id"
    proposal ||--o{ proposal_edit : "proposal_id"
    llm_call |o--o{ proposal_edit : "llm_call_id"
    rfp ||--o{ generated_output : "rfp_id"
    rfp_snapshot ||--o{ generated_output : "snapshot_id"
    template_version ||--o{ generated_output : "template_version_id"
    proposal |o--o{ generated_output : "proposal_id"
    stored_file |o--o{ generated_output : "stored_file_id"
    background_job |o--o{ generated_output : "background_job_id"
    rfp ||--o{ output_approval : "rfp_id"
    rfp_snapshot ||--o{ output_approval : "snapshot_id"
    proposal ||--o{ output_approval : "proposal_id"
    background_job |o--o{ export_job : "background_job_id"
    stored_file |o--o{ export_job : "stored_file_id"
    export_job ||--o{ export_job_rfp : "export_job_id"
    rfp ||--o{ export_job_rfp : "rfp_id"
    rfp_snapshot |o--o{ export_job_rfp : "snapshot_id"
    rfp |o--o{ background_job : "rfp_id"
    rfp |o--o{ audit_entry : "rfp_id"
    land_use_alias |o--o{ audit_entry : "land_use_alias_id"
    field_value |o--o{ audit_entry : "field_value_id"
    source_document |o--o{ audit_entry : "source_document_id"
    rule_version |o--o{ audit_entry : "rule_id, rule_version"
    setting {
        uuid id PK
    }
    health_check_result {
        uuid id PK
    }
```

## Auth

| Table | Purpose |
|---|---|
| `app_user` | User accounts. No role column: every user has the same access. |
| `auth_session` | Token-based sign-in sessions; only a hash of the token is stored. |
| `sign_in_attempt` | Every sign-in attempt; feeds the rate limit and the security log. |

```mermaid
erDiagram
    app_user {
        uuid id PK
        varchar email
        varchar full_name
        varchar password_hash
        user_status status
        boolean must_change_password
        timestamptz password_changed_at
        timestamptz last_sign_in_at
        timestamptz deactivated_at
        timestamptz deleted_at
    }
    auth_session {
        uuid id PK
        uuid user_id FK
        char token_hash UK
        boolean keep_signed_in
        timestamptz last_seen_at
        timestamptz idle_expires_at
        timestamptz absolute_expires_at
        timestamptz revoked_at
        session_revoke_reason revoke_reason
        inet ip_address
        varchar user_agent
    }
    sign_in_attempt {
        uuid id PK
        varchar email_attempted
        uuid user_id FK
        boolean succeeded
        sign_in_failure_reason failure_reason
        inet ip_address
        uuid auth_session_id FK
    }
    app_user ||--o{ auth_session : "user_id"
    app_user |o--o{ sign_in_attempt : "user_id"
    auth_session |o--o{ sign_in_attempt : "auth_session_id"
```

## Intake

| Table | Purpose |
|---|---|
| `stored_file` | Any file in object or local storage: RFP documents, templates, workbooks, generated outputs, exports. |
| `development` | Development label used to group RFPs in the workspace; one development can span several RFPs over time. |
| `rfp` | The parent submission: identity, jurisdiction, study fields, status and the versions it used. |
| `rfp_plot` | Plot numbers of an RFP (FRD plot_numbers array, normalised), each with its source value. |
| `source_document` | Each uploaded document of an RFP, including late documents, files unpacked from a zip, and pasted client replies saved as text documents. |

```mermaid
erDiagram
    stored_file {
        uuid id PK
        storage_backend storage_backend
        varchar storage_key UK
        varchar original_filename
        varchar mime_type
        bigint byte_size
        char sha256
    }
    development {
        uuid id PK
        varchar name
        varchar name_normalized UK
    }
    rfp {
        uuid id PK
        varchar reference UK
        uuid development_id FK
        smallint revision_no
        uuid revision_of_rfp_id FK
        prior_tis_source prior_tis_source
        rfp_status status
        timestamptz status_changed_at
        integer lock_version
        varchar project_name
        varchar client_name
        varchar client_contact_name
        varchar analyst
        varchar authority_tis_no
        varchar liaison_engineer
        date study_date
        text location_text
        uuid emirate_id FK
        uuid manual_id FK
        varchar authority_name
        rate_zone rate_zone
        varchar sector_code
        jurisdiction_decided_by jurisdiction_decided_by
        uuid jurisdiction_location_exception_id FK
        uuid jurisdiction_rule_id FK
        integer jurisdiction_rule_version FK
        text manual_forced_reason
        study_type study_type
        grouping_choice grouping_choice
        uuid grouping_confirmed_by FK
        timestamptz grouping_confirmed_at
        smallint detected_development_count
        uuid rate_table_version_id FK
        timestamptz dictionary_as_of
        date remind_on
        numeric fee_amount
        char fee_currency
        text closed_reason
        uuid closed_by FK
        timestamptz closed_at
    }
    rfp_plot {
        uuid id PK
        uuid rfp_id FK
        uuid rfp_development_id FK
        varchar plot_number
        varchar sector_code
        uuid field_value_id FK
    }
    source_document {
        uuid id PK
        uuid rfp_id FK
        uuid stored_file_id FK
        uuid archive_file_id FK
        document_kind kind
        varchar display_name
        integer page_count
        boolean ocr_used
        boolean is_late
        varchar revision_label
        date document_date
        document_status status
        text rejection_reason
    }
    stored_file |o--o{ rate_table_version : "source_file_id"
    stored_file ||--o{ rate_import : "stored_file_id"
    development ||--o{ rfp : "development_id"
    rfp |o--o{ rfp : "revision_of_rfp_id"
    emirate |o--o{ rfp : "emirate_id"
    manual |o--o{ rfp : "manual_id"
    location_exception |o--o{ rfp : "jurisdiction_location_exception_id"
    app_user |o--o{ rfp : "grouping_confirmed_by"
    rate_table_version |o--o{ rfp : "rate_table_version_id"
    app_user |o--o{ rfp : "closed_by"
    rule_version |o--o{ rfp : "jurisdiction_rule_id, jurisdiction_rule_version"
    rfp ||--o{ rfp_plot : "rfp_id"
    rfp_development |o--o{ rfp_plot : "rfp_development_id"
    field_value |o--o{ rfp_plot : "field_value_id"
    rfp ||--o{ source_document : "rfp_id"
    stored_file ||--o{ source_document : "stored_file_id"
    stored_file |o--o{ source_document : "archive_file_id"
    source_document ||--o{ document_page : "source_document_id"
    rfp |o--o{ llm_call : "rfp_id"
    source_document |o--o{ llm_call : "source_document_id"
    rfp ||--o{ field_value : "rfp_id"
    source_document ||--o{ field_value_source : "source_document_id"
    rfp ||--o{ rfp_development : "rfp_id"
    rfp ||--o{ development_signal : "rfp_id"
    rfp ||--o{ client_tg_line : "rfp_id"
    rfp ||--o{ rfp_snapshot : "rfp_id"
    rfp ||--o{ calculation : "rfp_id"
    rfp ||--o{ review_section_state : "rfp_id"
    rfp ||--o{ review_item : "rfp_id"
    rfp ||--o{ correction : "rfp_id"
    development |o--o{ rule_version : "scope_development_id"
    rfp |o--o{ rule_version : "source_rfp_id"
    rfp |o--o{ rule_event : "rfp_id"
    rfp |o--o{ chat_thread : "rfp_id"
    stored_file |o--o{ template_version : "stored_file_id"
    rfp ||--o{ email_draft : "rfp_id"
    rfp ||--o{ proposal : "rfp_id"
    rfp ||--o{ generated_output : "rfp_id"
    stored_file |o--o{ generated_output : "stored_file_id"
    rfp ||--o{ output_approval : "rfp_id"
    stored_file |o--o{ export_job : "stored_file_id"
    rfp ||--o{ export_job_rfp : "rfp_id"
    rfp |o--o{ background_job : "rfp_id"
    rfp |o--o{ audit_entry : "rfp_id"
    source_document |o--o{ audit_entry : "source_document_id"
```

## Extraction

| Table | Purpose |
|---|---|
| `document_page` | One page of a document with its extraction method and page confidence (FRD page_confidence json, normalised). |
| `llm_call` | Every model call (extraction per document, merge, chat, teach drafting, proposal) with tokens and cost. |
| `field_value` | Every extracted, derived, assumed, corrected or rule-set value with its provenance and confidence (C02 value-source shape). A change inserts a new row; the old row is kept and marked not current. |
| `field_value_source` | Source span(s) of a value: one row for a stated value, one per document for a conflict, with which option the engineer chose. |
| `field_value_input` | Inputs of a derived value (C01 'Calculated from'). |

```mermaid
erDiagram
    document_page {
        uuid id PK
        uuid source_document_id FK
        integer page_no
        extraction_method extraction_method
        numeric ocr_confidence
        boolean needs_review
        text review_reason
        text text_content
        varchar image_storage_key
        numeric width_pt
        numeric height_pt
        jsonb blocks
    }
    llm_call {
        uuid id PK
        uuid rfp_id FK
        uuid source_document_id FK
        llm_purpose purpose
        deployment_mode deployment_mode
        varchar model_name
        varchar model_version
        varchar prompt_version
        smallint attempt
        llm_status status
        integer input_tokens
        integer output_tokens
        numeric cost_usd
        integer latency_ms
        varchar error_code
    }
    field_value {
        uuid id PK
        uuid rfp_id FK
        uuid rfp_development_id FK
        uuid land_use_line_id FK
        varchar field_key
        varchar label
        smallint review_section_no
        text value_text
        numeric value_numeric
        varchar value_unit
        value_kind value_kind
        source_precedence basis
        value_driver driven_by
        boolean is_current
        uuid superseded_by_id FK
        uuid set_by_rule_id FK
        integer set_by_rule_version FK
        uuid set_by_alias_id FK
        uuid set_by_user_id FK
        uuid llm_call_id FK
        text derivation_explanation
        uuid lowest_input_field_value_id FK
        varchar no_source_short
        text no_source_text
        smallint confidence_score
        smallint conf_ocr
        smallint conf_model
        smallint conf_grounding
        smallint conf_agreement
        confidence_cap confidence_cap
        text confidence_note
        confidence_band band_at_scoring
        varchar scorer_version
        boolean is_provisional
    }
    field_value_source {
        uuid id PK
        uuid field_value_id FK
        smallint option_index
        uuid source_document_id FK
        uuid document_page_id FK
        integer block_no
        integer page_no
        varchar section
        text quote
        text model_reading
        text value_text
        numeric value_numeric
        source_precedence precedence
        boolean is_chosen
        uuid chosen_by FK
        timestamptz chosen_at
        text choice_reason
    }
    field_value_input {
        uuid field_value_id PK, FK
        uuid input_field_value_id PK, FK
    }
    field_value |o--o{ rfp_plot : "field_value_id"
    source_document ||--o{ document_page : "source_document_id"
    rfp |o--o{ llm_call : "rfp_id"
    source_document |o--o{ llm_call : "source_document_id"
    rfp ||--o{ field_value : "rfp_id"
    rfp_development |o--o{ field_value : "rfp_development_id"
    land_use_line |o--o{ field_value : "land_use_line_id"
    field_value |o--o{ field_value : "superseded_by_id"
    land_use_alias |o--o{ field_value : "set_by_alias_id"
    app_user |o--o{ field_value : "set_by_user_id"
    llm_call |o--o{ field_value : "llm_call_id"
    field_value |o--o{ field_value : "lowest_input_field_value_id"
    rule_version |o--o{ field_value : "set_by_rule_id, set_by_rule_version"
    field_value ||--o{ field_value_source : "field_value_id"
    source_document ||--o{ field_value_source : "source_document_id"
    document_page |o--o{ field_value_source : "document_page_id"
    app_user |o--o{ field_value_source : "chosen_by"
    field_value ||--o{ field_value_input : "field_value_id"
    field_value ||--o{ field_value_input : "input_field_value_id"
    field_value |o--o{ development_signal : "field_value_id"
    field_value |o--o{ calc_option : "field_value_id"
    field_value |o--o{ land_use_line : "wording_field_value_id"
    field_value |o--o{ land_use_line : "class_field_value_id"
    field_value |o--o{ land_use_line : "quantity_field_value_id"
    field_value |o--o{ client_tg_line : "field_value_id"
    field_value |o--o{ calculation : "swing_field_value_id"
    field_value |o--o{ review_item : "field_value_id"
    field_value |o--o{ review_item : "resolved_field_value_id"
    field_value |o--o{ correction : "previous_field_value_id"
    field_value |o--o{ correction : "new_field_value_id"
    llm_call |o--o{ chat_message : "llm_call_id"
    llm_call |o--o{ proposal_edit : "llm_call_id"
    field_value |o--o{ audit_entry : "field_value_id"
```

## Calculation

| Table | Purpose |
|---|---|
| `rfp_development` | One development record under an RFP, owning its lines, calculation and level (E7). |
| `development_signal` | Signals behind the TIS-versus-master-plan and grouping proposal (S06 section 2 table). |
| `calc_option` | Layout or use-mix option inside a development; the highest governing option is used unless the client chose one. |
| `land_use_line` | One land-use line per use: wording, matched class, quantity and how each was set. |
| `client_tg_line` | Line of a client-made TG table found in the RFP, compared with the platform line. |
| `rfp_snapshot` | Frozen snapshot taken on proceed: final quantities with basis, calculation and versions used. Immutable. |
| `calculation` | Trip calculation of one development option: governing figure, study level, review-band flag and versions used. Locked on proceed. |
| `calculation_line` | One line of a calculation with every input copied: class, variable, units and factor, plus the exact coefficient row used. |
| `calculation_line_period` | Per line, day type and period: rate and shares used and the exact (unrounded) trips. |
| `calculation_line_parking` | Per line and parking type: parking requirement (units × factor × parking rate). |
| `calculation_period_total` | Per calculation, day type and period: exact sums and the ROUNDUP totals; marks the governing period. |
| `calculation_parking_total` | Per calculation and parking type: exact sum and ROUNDUP requirement. |
| `review_section_state` | Confirm state of each of the nine review sections per revision. |
| `review_item` | Anything raised on an RFP that the engineer must act on: a flag to acknowledge (Step 7), missing input that stops the calculation (S04), an assumption for the client to confirm (section 9), or a recalculation mark after reference data changed (FR-OP-08). v2: replaces flag, needs_input_gap, assumption and rfp_recalc_mark. |
| `correction` | An RFP-specific correction from the change dialog, /correct, a conflict pick, a reply, or an answer to a clarifying question in chat; first level of matching precedence. v2: also holds clarifications (was table clarification). |

```mermaid
erDiagram
    rfp_development {
        uuid id PK
        uuid rfp_id FK
        varchar label
        plot_scope plot_scope
        varchar studied_phase
        smallint sort_order
    }
    development_signal {
        uuid id PK
        uuid rfp_id FK
        varchar signal_key
        text found_text
        varchar points_to
        uuid field_value_id FK
        smallint sort_order
    }
    calc_option {
        uuid id PK
        uuid rfp_development_id FK
        varchar label
        boolean is_client_chosen
        uuid field_value_id FK
        smallint sort_order
    }
    land_use_line {
        uuid id PK
        uuid rfp_development_id FK
        uuid calc_option_id FK
        smallint line_no
        text rfp_wording
        uuid wording_field_value_id FK
        uuid rate_class_id FK
        uuid class_field_value_id FK
        class_matched_by matched_by
        uuid set_by_rule_id FK
        integer set_by_rule_version FK
        uuid set_by_alias_id FK
        boolean is_judgement_call
        numeric no_of_units
        varchar quantity_unit
        uuid quantity_field_value_id FK
        quantity_basis quantity_basis
        plan_b_ladder plan_b_ladder
        smallint ladder_rung
        boolean assumption_flag
        boolean is_existing
        varchar phase_label
        boolean is_excluded
        line_exclusion_reason exclusion_reason
    }
    client_tg_line {
        uuid id PK
        uuid rfp_id FK
        smallint line_no
        text client_line_text
        varchar client_class_code
        numeric client_quantity
        uuid platform_land_use_line_id FK
        client_tg_result result
        uuid field_value_id FK
    }
    rfp_snapshot {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        integer snapshot_no
        uuid rate_table_version_id FK
        jsonb payload
        char payload_sha256
    }
    calculation {
        uuid id PK
        uuid rfp_id FK
        uuid rfp_development_id FK
        uuid calc_option_id FK
        smallint revision_no
        calc_status status
        boolean is_governing_option
        uuid snapshot_id FK
        timestamptz locked_at
        uuid locked_by FK
        uuid rate_table_version_id FK
        uuid study_level_scheme_version_id FK
        uuid calculated_level_band_id FK
        uuid decided_level_band_id FK
        varchar study_level_label
        peak_period governing_period
        integer governing_trips
        level_decision level_decision
        text level_reason
        uuid level_decided_by FK
        timestamptz level_decided_at
        boolean in_review_band
        numeric review_band_pct_used
        integer review_band_setting_version
        numeric review_band_threshold
        text swing_input_text
        uuid swing_field_value_id FK
        numeric swing_delta
        firmness swing_firmness
        varchar engine_version
    }
    calculation_line {
        uuid id PK
        uuid calculation_id FK
        uuid land_use_line_id FK
        smallint line_no
        uuid rate_table_version_id FK
        uuid rate_class_id FK
        varchar class_code
        varchar class_name
        varchar variable_label
        varchar quantity_unit
        numeric no_of_units
        numeric variable_conversion_factor
        numeric units_x_factor
    }
    calculation_line_period {
        uuid calculation_line_id PK, FK
        day_type day_type PK
        peak_period period PK
        numeric units_x_factor
        numeric rate
        numeric in_share
        numeric out_share
        numeric total_trips
        numeric in_trips
        numeric out_trips
    }
    calculation_line_parking {
        uuid calculation_line_id PK, FK
        uuid manual_parking_type_id PK, FK
        numeric units_x_factor
        numeric parking_rate
        numeric requirement
    }
    calculation_period_total {
        uuid calculation_id PK, FK
        day_type day_type PK
        peak_period period PK
        numeric total_raw
        numeric in_raw
        numeric out_raw
        integer total_rounded
        integer in_rounded
        integer out_rounded
        boolean is_governing
    }
    calculation_parking_total {
        uuid calculation_id PK, FK
        uuid manual_parking_type_id PK, FK
        numeric requirement_raw
        integer requirement_rounded
    }
    review_section_state {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        smallint section_no
        section_confirm_state confirm_state
        uuid confirmed_by FK
        timestamptz confirmed_at
        timestamptz reset_at
        varchar reset_reason
    }
    review_item {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        review_item_kind kind
        review_reason reason
        uuid rfp_development_id FK
        uuid land_use_line_id FK
        uuid field_value_id FK
        uuid calculation_id FK
        uuid rate_table_version_id FK
        varchar field_key
        smallint section_no
        varchar title
        text detail
        text_array reasons
        smallint resumes_at_step
        review_item_status status
        gap_resolution resolution
        uuid resolved_field_value_id FK
        text resolution_note
        uuid resolved_by FK
        timestamptz resolved_at
    }
    correction {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        varchar field_key
        uuid previous_field_value_id FK
        uuid new_field_value_id FK
        text old_value_text
        text new_value_text
        text note
        correction_channel channel
        learn_choice learn_choice
        uuid resulting_rule_id FK
        smallint reset_from_step
        smallint recalculated_from_step
        uuid chat_message_id FK
        uuid question_message_id FK
        varchar condition_key
        text question
    }
    rfp_development |o--o{ rfp_plot : "rfp_development_id"
    rfp_development |o--o{ field_value : "rfp_development_id"
    land_use_line |o--o{ field_value : "land_use_line_id"
    rfp ||--o{ rfp_development : "rfp_id"
    rfp ||--o{ development_signal : "rfp_id"
    field_value |o--o{ development_signal : "field_value_id"
    rfp_development ||--o{ calc_option : "rfp_development_id"
    field_value |o--o{ calc_option : "field_value_id"
    rfp_development ||--o{ land_use_line : "rfp_development_id"
    calc_option ||--o{ land_use_line : "calc_option_id"
    field_value |o--o{ land_use_line : "wording_field_value_id"
    rate_class |o--o{ land_use_line : "rate_class_id"
    field_value |o--o{ land_use_line : "class_field_value_id"
    land_use_alias |o--o{ land_use_line : "set_by_alias_id"
    field_value |o--o{ land_use_line : "quantity_field_value_id"
    rule_version |o--o{ land_use_line : "set_by_rule_id, set_by_rule_version"
    rfp ||--o{ client_tg_line : "rfp_id"
    land_use_line |o--o{ client_tg_line : "platform_land_use_line_id"
    field_value |o--o{ client_tg_line : "field_value_id"
    rfp ||--o{ rfp_snapshot : "rfp_id"
    rate_table_version ||--o{ rfp_snapshot : "rate_table_version_id"
    rfp ||--o{ calculation : "rfp_id"
    rfp_development ||--o{ calculation : "rfp_development_id"
    calc_option ||--o{ calculation : "calc_option_id"
    rfp_snapshot |o--o{ calculation : "snapshot_id"
    app_user |o--o{ calculation : "locked_by"
    rate_table_version ||--o{ calculation : "rate_table_version_id"
    study_level_scheme_version ||--o{ calculation : "study_level_scheme_version_id"
    study_level_band |o--o{ calculation : "calculated_level_band_id"
    study_level_band |o--o{ calculation : "decided_level_band_id"
    app_user |o--o{ calculation : "level_decided_by"
    field_value |o--o{ calculation : "swing_field_value_id"
    calculation ||--o{ calculation_line : "calculation_id"
    land_use_line ||--o{ calculation_line : "land_use_line_id"
    coefficient ||--o{ calculation_line : "rate_table_version_id, rate_class_id"
    calculation_line ||--o{ calculation_line_period : "calculation_line_id"
    calculation_line ||--o{ calculation_line_parking : "calculation_line_id"
    manual_parking_type ||--o{ calculation_line_parking : "manual_parking_type_id"
    calculation ||--o{ calculation_period_total : "calculation_id"
    calculation ||--o{ calculation_parking_total : "calculation_id"
    manual_parking_type ||--o{ calculation_parking_total : "manual_parking_type_id"
    rfp ||--o{ review_section_state : "rfp_id"
    app_user |o--o{ review_section_state : "confirmed_by"
    rfp ||--o{ review_item : "rfp_id"
    rfp_development |o--o{ review_item : "rfp_development_id"
    land_use_line |o--o{ review_item : "land_use_line_id"
    field_value |o--o{ review_item : "field_value_id"
    calculation |o--o{ review_item : "calculation_id"
    rate_table_version |o--o{ review_item : "rate_table_version_id"
    field_value |o--o{ review_item : "resolved_field_value_id"
    app_user |o--o{ review_item : "resolved_by"
    rfp ||--o{ correction : "rfp_id"
    field_value |o--o{ correction : "previous_field_value_id"
    field_value |o--o{ correction : "new_field_value_id"
    rule |o--o{ correction : "resulting_rule_id"
    chat_message |o--o{ correction : "chat_message_id"
    chat_message |o--o{ correction : "question_message_id"
    review_item |o--o{ email_draft : "review_item_id"
    rfp_snapshot ||--o{ proposal : "snapshot_id"
    rfp_snapshot ||--o{ generated_output : "snapshot_id"
    rfp_snapshot ||--o{ output_approval : "snapshot_id"
    rfp_snapshot |o--o{ export_job_rfp : "snapshot_id"
```

## Rates

| Table | Purpose |
|---|---|
| `rate_variable` | Fixed list of variables (unit of expression) with their default conversion factor. |
| `rate_class` | Stable identity of a land-use class within a manual, across rate-table versions (115-A stays the same class when its rates change). |
| `rate_table_version` | Draft and published versions of one manual's rate table. |
| `coefficient` | One class row inside one rate-table version: group, category, name, variable and factor. Rates and parking are child rows. |
| `coefficient_rate` | Rate and In/Out shares for one class, day type and period (AM, LT, PM, PHG). |
| `coefficient_parking_rate` | Parking rate for one class and one parking type of its manual. |
| `rate_import` | One uploaded workbook being read: a seed load, a revised workbook for a manual, or an onboarding workbook. |
| `rate_import_change` | One difference between an imported workbook and the published version, to accept or reject. |

```mermaid
erDiagram
    rate_variable {
        uuid id PK
        varchar code UK
        varchar label UK
        varchar quantity_unit
        numeric default_conversion_factor
        smallint sort_order
    }
    rate_class {
        uuid id PK
        uuid manual_id FK
        varchar class_code
        smallint base_class_no
        varchar variant_suffix
    }
    rate_table_version {
        uuid id PK
        uuid manual_id FK
        integer version_no
        rate_table_status status
        rate_table_source source
        uuid based_on_version_id FK
        uuid source_file_id FK
        text change_note
        integer lock_version
        timestamptz published_at
        uuid published_by FK
        timestamptz discarded_at
    }
    coefficient {
        uuid rate_table_version_id PK, FK
        uuid rate_class_id PK, FK
        smallint group_no
        varchar group_name
        smallint category_no
        varchar category_name
        varchar class_name
        text class_description
        uuid rate_variable_id FK
        varchar variable_label_as_loaded
        varchar quantity_unit_as_loaded
        numeric variable_conversion_factor
        numeric default_conversion_factor
        text factor_override_reason
        rate_zone_array applies_to_zones
        smallint unit_bedrooms_min
        smallint unit_bedrooms_max
        boolean is_reserved
        uuid superseded_by_rate_class_id FK
        varchar source_sheet
        integer source_row
    }
    coefficient_rate {
        uuid rate_table_version_id PK, FK
        uuid rate_class_id PK, FK
        day_type day_type PK
        peak_period period PK
        numeric rate
        numeric in_share
        numeric out_share
    }
    coefficient_parking_rate {
        uuid rate_table_version_id PK, FK
        uuid rate_class_id PK, FK
        uuid manual_parking_type_id PK, FK
        numeric rate
    }
    rate_import {
        uuid id PK
        uuid manual_id FK
        uuid emirate_onboarding_id FK
        uuid target_rate_table_version_id FK
        uuid stored_file_id FK
        uuid background_job_id FK
        import_purpose purpose
        import_status status
        integer class_count
        integer rate_count
        integer error_count
        jsonb issues
    }
    rate_import_change {
        uuid id PK
        uuid rate_import_id FK
        import_change_type change_type
        varchar class_code
        varchar field_path
        text old_value
        text new_value
        import_decision decision
        uuid decided_by FK
        timestamptz decided_at
    }
    rate_class ||--o{ land_use_alias : "rate_class_id"
    manual ||--o{ rate_class : "manual_id"
    manual ||--o{ rate_table_version : "manual_id"
    rate_table_version |o--o{ rate_table_version : "based_on_version_id"
    stored_file |o--o{ rate_table_version : "source_file_id"
    app_user |o--o{ rate_table_version : "published_by"
    rate_table_version ||--o{ coefficient : "rate_table_version_id"
    rate_class ||--o{ coefficient : "rate_class_id"
    rate_variable |o--o{ coefficient : "rate_variable_id"
    rate_class |o--o{ coefficient : "superseded_by_rate_class_id"
    coefficient ||--o{ coefficient_rate : "rate_table_version_id, rate_class_id"
    manual_parking_type ||--o{ coefficient_parking_rate : "manual_parking_type_id"
    coefficient ||--o{ coefficient_parking_rate : "rate_table_version_id, rate_class_id"
    manual |o--o{ rate_import : "manual_id"
    emirate_onboarding |o--o{ rate_import : "emirate_onboarding_id"
    rate_table_version |o--o{ rate_import : "target_rate_table_version_id"
    stored_file ||--o{ rate_import : "stored_file_id"
    background_job |o--o{ rate_import : "background_job_id"
    rate_import ||--o{ rate_import_change : "rate_import_id"
    app_user |o--o{ rate_import_change : "decided_by"
    rate_table_version |o--o{ rfp : "rate_table_version_id"
    rate_class |o--o{ land_use_line : "rate_class_id"
    rate_table_version ||--o{ rfp_snapshot : "rate_table_version_id"
    rate_table_version ||--o{ calculation : "rate_table_version_id"
    coefficient ||--o{ calculation_line : "rate_table_version_id, rate_class_id"
    rate_table_version |o--o{ review_item : "rate_table_version_id"
```

## Rules

| Table | Purpose |
|---|---|
| `rule_type` | Rule types per stage with When/Then placeholders (rule builder pills). |
| `rule` | A standing rule taught in the chat (rules store). Points at its live version. |
| `rule_version` | Append-only versions of each rule: stage, type, When, Then, scope, status at that version. Natural key: rule + version. |
| `rule_conflict` | A clash between a newly taught rule and an active rule; decided only in Admin, Rules, Open conflicts. |
| `rule_event` | Rule history log: every create, edit, conflict, retire, restore and delete. |
| `rule_read` | What the chat read from the rules store before drafting a rule (active rules and open conflicts), logged against the message. |

```mermaid
erDiagram
    rule_type {
        uuid id PK
        rule_stage stage
        varchar code UK
        varchar label
        rule_affects affects
        varchar when_placeholder
        varchar then_placeholder
        boolean is_enabled
    }
    rule {
        uuid id PK, FK
        varchar code UK
        rule_status status
        integer current_version FK
        boolean ever_active
        integer lock_version
        timestamptz deleted_at
        uuid deleted_by FK
    }
    rule_version {
        uuid rule_id PK, FK
        integer version_no PK
        rule_stage stage
        uuid rule_type_id FK
        varchar when_text
        varchar then_text
        jsonb when_params
        jsonb then_params
        rule_scope_kind scope_kind
        uuid scope_manual_id FK
        uuid scope_development_id FK
        rule_status status
        uuid source_rfp_id FK
        integer supersedes_version
        integer restored_from_version
        text reason
    }
    rule_conflict {
        uuid id PK
        uuid new_rule_id FK
        integer new_rule_version FK
        uuid active_rule_id FK
        integer active_rule_version FK
        conflict_status status
        uuid raised_message_id FK
        conflict_decision decision
        uuid decided_by FK
        timestamptz decided_at
        uuid outcome_message_id FK
        text note
    }
    rule_event {
        uuid id PK
        uuid rule_id FK
        integer version_no FK
        rule_event_action action
        uuid rule_conflict_id FK
        uuid rfp_id FK
        text note
    }
    rule_read {
        uuid id PK
        uuid chat_message_id FK
        rule_read_kind read_kind
        uuid rule_id FK
        integer rule_version FK
        uuid rule_conflict_id FK
    }
    rule_version |o--o{ rfp : "jurisdiction_rule_id, jurisdiction_rule_version"
    rule_version |o--o{ field_value : "set_by_rule_id, set_by_rule_version"
    rule_version |o--o{ land_use_line : "set_by_rule_id, set_by_rule_version"
    rule |o--o{ correction : "resulting_rule_id"
    app_user |o--o{ rule : "deleted_by"
    rule_version ||--o{ rule : "id, current_version"
    rule ||--o{ rule_version : "rule_id"
    rule_type ||--o{ rule_version : "rule_type_id"
    manual |o--o{ rule_version : "scope_manual_id"
    development |o--o{ rule_version : "scope_development_id"
    rfp |o--o{ rule_version : "source_rfp_id"
    chat_message |o--o{ rule_conflict : "raised_message_id"
    app_user |o--o{ rule_conflict : "decided_by"
    chat_message |o--o{ rule_conflict : "outcome_message_id"
    rule_version ||--o{ rule_conflict : "new_rule_id, new_rule_version"
    rule_version ||--o{ rule_conflict : "active_rule_id, active_rule_version"
    rule ||--o{ rule_event : "rule_id"
    rule_conflict |o--o{ rule_event : "rule_conflict_id"
    rfp |o--o{ rule_event : "rfp_id"
    rule_version |o--o{ rule_event : "rule_id, version_no"
    chat_message ||--o{ rule_read : "chat_message_id"
    rule_conflict |o--o{ rule_read : "rule_conflict_id"
    rule_version ||--o{ rule_read : "rule_id, rule_version"
    rule_version |o--o{ audit_entry : "rule_id, rule_version"
```

## Chat

| Table | Purpose |
|---|---|
| `chat_thread` | One thread per RFP plus one general thread per user. |
| `chat_message` | Messages and slash commands in a thread, with the screen context and structured actions. |
| `chat_read_state` | Last message each user read in each thread (unread count). |

```mermaid
erDiagram
    chat_thread {
        uuid id PK
        chat_thread_kind kind
        uuid rfp_id FK
        uuid owner_user_id FK
    }
    chat_message {
        uuid id PK
        uuid chat_thread_id FK
        chat_author_kind author_kind
        uuid user_id FK
        chat_command command
        text body
        jsonb context
        jsonb actions
        uuid reply_to_message_id FK
        uuid llm_call_id FK
        message_status send_status
    }
    chat_read_state {
        uuid chat_thread_id PK, FK
        uuid user_id PK, FK
        uuid last_read_message_id FK
        timestamptz last_read_at
    }
    chat_message |o--o{ correction : "chat_message_id"
    chat_message |o--o{ correction : "question_message_id"
    chat_message |o--o{ rule_conflict : "raised_message_id"
    chat_message |o--o{ rule_conflict : "outcome_message_id"
    chat_message ||--o{ rule_read : "chat_message_id"
    rfp |o--o{ chat_thread : "rfp_id"
    app_user |o--o{ chat_thread : "owner_user_id"
    chat_thread ||--o{ chat_message : "chat_thread_id"
    app_user |o--o{ chat_message : "user_id"
    chat_message |o--o{ chat_message : "reply_to_message_id"
    llm_call |o--o{ chat_message : "llm_call_id"
    chat_thread ||--o{ chat_read_state : "chat_thread_id"
    app_user ||--o{ chat_read_state : "user_id"
    chat_message |o--o{ chat_read_state : "last_read_message_id"
```

## Output

| Table | Purpose |
|---|---|
| `output_template` | A template for the TG sheet, proposal or one of the emails. |
| `template_version` | A version of a template: uploaded file or email text, and its placeholder check. |
| `email_draft` | Needs-input, clarification and cover email drafts (drafts only: the platform never sends). Holds the current text and edit state. |
| `proposal` | The proposal generated on request from a template and the snapshot; sections hold the current text. |
| `proposal_edit` | Each Edit-with-AI change to a proposal section, with undo state (FRD ai_edits json, normalised). |
| `generated_output` | A generated file (TG sheet, proposal document, cover email) per attempt, with out-of-date state. |
| `output_approval` | Approval of a revision: snapshot, fee entered, clause inserted. Sets status Drafted. |
| `export_job` | An audit-log export from the workspace or the Output screen (single file or zip). |
| `export_job_rfp` | An RFP included in an export, with the label applied (FRD rfp_ids/label json, normalised). |

```mermaid
erDiagram
    output_template {
        uuid id PK
        varchar code UK
        template_kind kind
        varchar name
        record_status status
    }
    template_version {
        uuid id PK
        uuid output_template_id FK
        integer version_no
        template_version_status status
        uuid stored_file_id FK
        text subject_template
        text body_template
        placeholder_check_status placeholder_check
        jsonb placeholders
        timestamptz published_at
        uuid published_by FK
    }
    email_draft {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        email_kind kind
        uuid review_item_id FK
        uuid template_version_id FK
        text subject
        text body
        boolean is_edited
        boolean is_outdated
        text outdated_reason
        integer lock_version
    }
    proposal {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        uuid snapshot_id FK
        uuid template_version_id FK
        uuid background_job_id FK
        proposal_status status
        jsonb sections
        integer lock_version
        timestamptz generated_at
    }
    proposal_edit {
        uuid id PK
        uuid proposal_id FK
        integer edit_no
        varchar section_key
        varchar instruction
        text previous_text
        text new_text
        proposal_edit_status status
        varchar refusal_code
        uuid llm_call_id FK
        uuid undone_by FK
        timestamptz undone_at
    }
    generated_output {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        uuid snapshot_id FK
        output_kind kind
        uuid template_version_id FK
        uuid proposal_id FK
        uuid stored_file_id FK
        uuid background_job_id FK
        smallint attempt_no
        output_status status
        text out_of_date_reason
    }
    output_approval {
        uuid id PK
        uuid rfp_id FK
        smallint revision_no
        uuid snapshot_id FK
        uuid proposal_id FK
        numeric fee_amount
        char fee_currency
        boolean fee_basis_clause_inserted
    }
    export_job {
        uuid id PK
        export_kind kind
        export_origin origin
        uuid background_job_id FK
        uuid stored_file_id FK
        job_status status
    }
    export_job_rfp {
        uuid export_job_id PK, FK
        uuid rfp_id PK, FK
        export_label label
        uuid snapshot_id FK
    }
    output_template ||--o{ template_version : "output_template_id"
    stored_file |o--o{ template_version : "stored_file_id"
    app_user |o--o{ template_version : "published_by"
    rfp ||--o{ email_draft : "rfp_id"
    review_item |o--o{ email_draft : "review_item_id"
    template_version ||--o{ email_draft : "template_version_id"
    rfp ||--o{ proposal : "rfp_id"
    rfp_snapshot ||--o{ proposal : "snapshot_id"
    template_version ||--o{ proposal : "template_version_id"
    background_job |o--o{ proposal : "background_job_id"
    proposal ||--o{ proposal_edit : "proposal_id"
    llm_call |o--o{ proposal_edit : "llm_call_id"
    app_user |o--o{ proposal_edit : "undone_by"
    rfp ||--o{ generated_output : "rfp_id"
    rfp_snapshot ||--o{ generated_output : "snapshot_id"
    template_version ||--o{ generated_output : "template_version_id"
    proposal |o--o{ generated_output : "proposal_id"
    stored_file |o--o{ generated_output : "stored_file_id"
    background_job |o--o{ generated_output : "background_job_id"
    rfp ||--o{ output_approval : "rfp_id"
    rfp_snapshot ||--o{ output_approval : "snapshot_id"
    proposal ||--o{ output_approval : "proposal_id"
    background_job |o--o{ export_job : "background_job_id"
    stored_file |o--o{ export_job : "stored_file_id"
    export_job ||--o{ export_job_rfp : "export_job_id"
    rfp ||--o{ export_job_rfp : "rfp_id"
    rfp_snapshot |o--o{ export_job_rfp : "snapshot_id"
```

## Admin

| Table | Purpose |
|---|---|
| `emirate` | The seven emirates and how each routes to a manual, authority and study-level scheme. |
| `manual` | A trip-generation manual (Dubai RTA, Abu Dhabi ITC, or an onboarded one). |
| `manual_parking_type` | Parking-rate columns a manual defines (Dubai 1, Abu Dhabi 3); the class editor renders from these. |
| `study_level_scheme` | A named set of study-level bands (Dubai/Sharjah, Abu Dhabi, RAK). |
| `study_level_scheme_version` | Versions of a scheme's bands, so an RFP keeps the bands it was levelled with. |
| `study_level_band` | One study level and its trip range inside a scheme version. |
| `location_exception` | Location rules from Admin: plot areas that resolve to another emirate (Al Marjan → RAK) or to a rate zone (CBD sectors). Edits close the old row and insert a new version. |
| `land_use_alias` | Land-use dictionary: RFP wording → class, per manual. Edits close the old row and insert a new version so an RFP keeps the dictionary it used. |
| `emirate_onboarding` | An attempt to onboard an emirate from a workbook (or the change request when its method differs). |
| `setting` | Versioned settings (review band, Plan B ratios, confidence bands, OCR threshold, session limits). Natural key: key + version. |
| `health_check_result` | Result of a deployment health check (database, storage, inference). |
| `background_job` | Background work: extraction, output generation, proposal generation, workbook parsing, exports, health checks — with progress steps and retries. |

```mermaid
erDiagram
    emirate {
        uuid id PK
        emirate_code code UK
        varchar name
        uuid default_manual_id FK
        varchar authority_name
        uuid study_level_scheme_id FK
        rate_zone forced_rate_zone
        boolean is_live
        timestamptz went_live_at
    }
    manual {
        uuid id PK
        varchar code UK
        varchar name
        varchar authority_code
        varchar method_code
        boolean uses_rate_zones
        manual_status status
    }
    manual_parking_type {
        uuid id PK
        uuid manual_id FK
        varchar code
        varchar label
        smallint sort_order
    }
    study_level_scheme {
        uuid id PK
        varchar code UK
        varchar name
    }
    study_level_scheme_version {
        uuid id PK
        uuid study_level_scheme_id FK
        integer version_no
        config_version_status status
        timestamptz published_at
        text change_note
    }
    study_level_band {
        uuid id PK
        uuid study_level_scheme_version_id FK
        varchar level_code
        varchar label
        smallint sort_order
        numeric lower_bound
        numeric upper_bound
        boolean lower_inclusive
        boolean upper_inclusive
    }
    location_exception {
        uuid id PK
        uuid entry_key
        integer version_no
        varchar business_code
        location_exception_kind kind
        uuid manual_id FK
        location_match_type match_type
        varchar match_value
        varchar match_value_normalized
        uuid resolves_emirate_id FK
        rate_zone resolves_rate_zone
        boolean is_provisional
        text note
        record_status status
        timestamptz valid_from
        timestamptz valid_to
    }
    land_use_alias {
        uuid id PK
        uuid entry_key
        integer version_no
        varchar business_code
        uuid manual_id FK
        varchar wording
        varchar wording_normalized
        uuid rate_class_id FK
        text note
        record_status status
        timestamptz valid_from
        timestamptz valid_to
    }
    emirate_onboarding {
        uuid id PK
        uuid emirate_id FK
        varchar authority_name
        boolean method_matches
        uuid same_method_as_manual_id FK
        onboarding_status status
        text change_request_summary
        uuid resulting_manual_id FK
        timestamptz went_live_at
        uuid went_live_by FK
        integer released_rfp_count
    }
    setting {
        setting_key setting_key PK
        integer version_no PK
        jsonb value
        boolean is_current
        text change_note
    }
    health_check_result {
        uuid id PK
        health_component component
        health_status status
        integer latency_ms
        text detail
    }
    background_job {
        uuid id PK
        job_kind kind
        uuid rfp_id FK
        job_status status
        smallint attempt
        smallint max_attempts
        varchar current_step
        jsonb progress
        varchar error_code
        text error_message
        varchar idempotency_key UK
        timestamptz started_at
        timestamptz finished_at
        timestamptz cancel_requested_at
    }
    manual |o--o{ emirate : "default_manual_id"
    study_level_scheme |o--o{ emirate : "study_level_scheme_id"
    manual ||--o{ manual_parking_type : "manual_id"
    study_level_scheme ||--o{ study_level_scheme_version : "study_level_scheme_id"
    study_level_scheme_version ||--o{ study_level_band : "study_level_scheme_version_id"
    manual |o--o{ location_exception : "manual_id"
    emirate |o--o{ location_exception : "resolves_emirate_id"
    manual ||--o{ land_use_alias : "manual_id"
    rate_class ||--o{ land_use_alias : "rate_class_id"
    manual ||--o{ rate_class : "manual_id"
    manual ||--o{ rate_table_version : "manual_id"
    manual_parking_type ||--o{ coefficient_parking_rate : "manual_parking_type_id"
    manual |o--o{ rate_import : "manual_id"
    emirate_onboarding |o--o{ rate_import : "emirate_onboarding_id"
    background_job |o--o{ rate_import : "background_job_id"
    emirate ||--o{ emirate_onboarding : "emirate_id"
    manual |o--o{ emirate_onboarding : "same_method_as_manual_id"
    manual |o--o{ emirate_onboarding : "resulting_manual_id"
    app_user |o--o{ emirate_onboarding : "went_live_by"
    emirate |o--o{ rfp : "emirate_id"
    manual |o--o{ rfp : "manual_id"
    location_exception |o--o{ rfp : "jurisdiction_location_exception_id"
    land_use_alias |o--o{ field_value : "set_by_alias_id"
    land_use_alias |o--o{ land_use_line : "set_by_alias_id"
    study_level_scheme_version ||--o{ calculation : "study_level_scheme_version_id"
    study_level_band |o--o{ calculation : "calculated_level_band_id"
    study_level_band |o--o{ calculation : "decided_level_band_id"
    manual_parking_type ||--o{ calculation_line_parking : "manual_parking_type_id"
    manual_parking_type ||--o{ calculation_parking_total : "manual_parking_type_id"
    manual |o--o{ rule_version : "scope_manual_id"
    background_job |o--o{ proposal : "background_job_id"
    background_job |o--o{ generated_output : "background_job_id"
    background_job |o--o{ export_job : "background_job_id"
    rfp |o--o{ background_job : "rfp_id"
    land_use_alias |o--o{ audit_entry : "land_use_alias_id"
```

## Audit

| Table | Purpose |
|---|---|
| `audit_entry` | Immutable log of what drove each value and every user action and configuration change (who, what, source, rule version). v2: also RFP status changes (action status_change, field_key status) and proceed/approve gate checks (action gate_passed / gate_failed, field_key proceed/approve, reason = failing section and missing items). |

```mermaid
erDiagram
    audit_entry {
        uuid id PK
        uuid rfp_id FK
        varchar entity_table
        uuid entity_id
        varchar field_key
        audit_action action
        text old_value
        text new_value
        value_driver driven_by
        precedence_level decision_level
        uuid rule_id FK
        integer rule_version FK
        uuid land_use_alias_id FK
        uuid field_value_id FK
        uuid source_document_id FK
        integer page_no
        text source_ref
        smallint confidence_score
        text reason
        varchar request_id
        uuid user_id FK
    }
    rfp |o--o{ audit_entry : "rfp_id"
    land_use_alias |o--o{ audit_entry : "land_use_alias_id"
    field_value |o--o{ audit_entry : "field_value_id"
    source_document |o--o{ audit_entry : "source_document_id"
    app_user |o--o{ audit_entry : "user_id"
    rule_version |o--o{ audit_entry : "rule_id, rule_version"
```

