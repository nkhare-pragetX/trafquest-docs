# B16 Rules store, conflicts and history

**Branch:** `feature/be-b16-rules-store` · **Depends on:** B02b, B03 · **Status:** see [README](README.md) §2

## Goal
Keep the taught rules: save a confirmed rule as an append-only version after the invariant and conflict checks, manage it in Admin (edit, retire, restore, decide conflicts) and show its history and the RFPs where each version was applied. Give the pipeline the active rules for a stage and scope: exact rules run in code, soft rules go into prompts. Give B19 the conflict check for dictionary and location saves.

## FRD IDs and workflow sections
- FRD A2: FR-RU-01 to FR-RU-08, AC-RU-01 to AC-RU-08.
- FRD E13, store side: FR-CL-06 (the read service), FR-CL-08, FR-CL-09, FR-CL-10 (the ordered rule data; B12a/B12b apply the precedence), FR-CL-11; AC-CL-08, AC-CL-09, AC-CL-11. FRD "Rule Store: Read and Write Flow" steps 1 to 7.
- W §12 (all), §16 (three Admin rules), §16.6.
- README §5: FQ13 (applications returned as RFP links), FQ14 (no sections).

## Depends on
| Session | What this session uses |
|---|---|
| B02b | `rule_type`, `rule`, `rule_version`, `rule_conflict`, `rule_event` and their enums and indexes; `field_value.set_by_rule_*` |
| B02a | `rfp` (`manual_id`, `development_id`, `reference`), `manual`, `emirate`, `development`, `app_user` |
| B03 | Signed-in user, `audit.record(...)` |
| B04 | Published `rate_class` per manual (class codes in params), `emirate` codes |

Later sessions plug into three hooks in `app/services/rules/hooks.py`. Each defaults to a no-op, so B16 is built and tested before them:

| Hook | Filled by | Called when |
|---|---|---|
| `also_correct(db, *, rfp_id, stage, user, reason)` | B13b (recalculate from the step that owns the stage) | A rule is saved active with `alsoCorrectRfpId` |
| `chat_outcome(db, *, chat_message_id, outcome)` | B17b `teach.post_outcome` | A save or refusal confirmed from a chat preview |
| `conflict_outcome(db, *, raised_message_id, text)` → message ID | B17a `post_system_message` (into the thread of `raised_message_id`) | A conflict is decided |
| `rules_changed(db)` | B17a `search.enqueue_reference_index('rules')` | Any rule status changes |

## Inputs and outputs
- **In:** confirmed drafts from C03c (`POST /rules`, `PUT /rules/{id}`); retire, restore and decisions from S16, S17 and C05.
- **Out:** `rule`, `rule_version`, `rule_conflict`, `rule_event`, `audit_entry` rows; list, history and application payloads.
- **Services other sessions call** (`app/services/rules/`):
  - `exact_rules(db, *, stage, rfp) -> list[RuleRef]`: active exact rules for the RFP's scope. B12a (`step_1`, `step_2`), B12b (`step_3`, `step_4_5`), B13a (`step_7`). `RuleRef` is `{ rule_id, version_no, code, type_code, when_params, then_params, scope_kind }`. Callers store `rule_id` and `version_no` on every value they set.
  - `soft_rules(db, *, rfp) -> list[RuleRef]`: active soft rules (with `when_text`, `then_text`) for the extraction prompt data block (B10a).
  - `read_for_draft(db, *, stage, manual_id, development_id) -> { active_rules, open_conflicts }`: current versions only (B17b, FR-CL-06).
  - `validate_draft(db, draft)` → raises the 422 errors below; `check_invariants(draft)` → refusal message or `None`; `find_conflicts(db, *, stage, type_code, when_params, then_params, scope, exclude_rule_id=None) -> list[RuleSummary]` (B17b preview).
  - For B19 saves, thin wrappers over `find_conflicts` that return the active taught rules the save would clash with, as `[{ ruleId, ruleVersion, ruleText }]`. B19 turns a non-empty list into 409 `RULE_CONFLICT`:
    - `conflicts_for_location(db, keyword, emirate_id | zone)`: checks `location_to_emirate` rules (scope `all_rfps`, or the manual of that emirate) against the keyword and the emirate or rate zone it resolves to.
    - `conflicts_for_wording(db, manual_id, wording, rate_class_id)`: checks `wording_to_class` and `exclude_use` rules in scope `all_rfps` or that manual. `rate_class_id` is `None` for an exclusion entry, which clashes with a rule that maps the wording to a class.
  - `list_active(db, *, stage=None, manual_id=None)` (B17a `get_rules`).

## Rules
1. **Rule types** (seeded, table below). The registry `app/services/rules/types.py` holds, per type code, the `when_params` and `then_params` schema, the mode (`exact` or `soft`) and the clash test. Param keys are snake_case, as in W §12.1, and pass through the API unchanged. Stage labels are the C03c texts ("Step 1 · Jurisdiction and location" … "Step 7 · Flags"). Step 6 is not a `rule_stage` value and cannot be taught (FR-CL-05).
2. **Validate a draft** (every save, edit, restore and narrow; the trust boundary is here, not in the preview):
   1. `stage` is a `rule_stage` value; `type` is an enabled `rule_type` of that stage.
   2. `when` and `then` are 1 to 500 characters (`varchar(500)`).
   3. Params match the type schema. A `class_code` is in the published `rate_class` list of the scope manual (every published manual for `all_rfps`) and is not reserved or superseded. An `emirate_code` exists. A `document_kind` and a flag `reason` are enum values. Rules never add a class (W §18.4).
   4. Scope columns follow `ck_rule_version_scope_fields`. `development` scope and `alsoCorrectRfpId` need the RFP the rule is taught from.
3. **Invariants** (W §12.1, FR-CL-07, Rule Book "Internal capture is never applied", FRD E10, W §2 decision 3). Checked in code on the params and, as a backstop, on the When and Then text. Any hit gives 422 `INVARIANT_REFUSED` with the reason, and nothing is written (AC-CL-07):

| Invariant | Hit when | Message |
|---|---|---|
| `internal_capture` | Then reduces trips: internal capture, pass-by or a trip discount | "Refused. This would override a rule-book invariant (internal capture is never applied; the Peak Hour Generator never governs). Nothing was saved. Use /correct to change this RFP only." (C03c) |
| `phg_governs` | Then lets PHG, a weekend or a single period other than the highest weekday AM, LT or PM govern | Same text (C03c) |
| `rate_change` | Then sets a rate, a conversion factor or an In/Out share | "Refused. Rates come only from the published rate table; change them in Admin, Rates. Nothing was saved. Use /correct to change this RFP only." |
| `computed_value` | Then sets a trip number or a study level | "Refused. Trips and the study level are always calculated by the platform. Nothing was saved. Use /correct to change this RFP only." |

4. **Clash test** (FRD flow steps 1 to 3). A draft clashes with a rule when: the other rule's current version is `active`; same stage; the two scopes overlap; the type clash test says the When parts overlap; and the Then parts differ. Same Then is not a clash.
   - Scope overlap: `all_rfps` overlaps every scope. Two manuals overlap only if equal. A development overlaps the same development, and a manual used by any RFP of that development (`ix_rfp_development_id`).
   - When overlap per type: same normalised keyword (lower case, spaces collapsed) for `location_to_emirate`, `signal_to_development_type`, `preferred_quantity_source`, `ratio_for_missing_quantity`; for `wording_to_class` and `exclude_use` (compared with each other too) the `wording_any` lists share a term and no attribute has two different values. `raise_flag_when` and `reading_hint` never clash: flags add up, and hints are text.
   - Edits leave out the rule's own versions. One `rule_conflict` row per clashing active rule.
5. **Save** (`POST /rules`, FR-CL-08, FR-CL-09), in one transaction, after `SELECT … FOR UPDATE` on the clashing rules:
   - Code from `rule_code_seq`: `R-` plus at least three digits (`ck_rule_code_format`). Version 1 with `source_rfp_id` from the chat thread's RFP.
   - No clash: `rule.status = active`, `ever_active = true`, `rule_version.status = active`, `active_from = now()`, event `created`. It applies from the next RFP (Rule 8).
   - Clash: `rule.status = conflict_open`, version `conflict_open`, one `rule_conflict` (`open`, `raised_message_id` = the preview message's reply when the hook gives one), event `conflict_opened` per row. The active rule keeps matching (AC-CL-09). The route **commits, then** returns 409 `RULE_CONFLICT` with the conflict in `details`, so the save is kept.
   - With `chatMessageId`: the draft must equal that message's `card.draft` (B17b Rule 10), else 422 "Preview the rule again before confirming.". Then `chat_outcome` is called with `saved`, `conflict` or `refused`.
6. **Also correct this RFP now** (W §12.1 step 5, FR-CL-08): only for a rule saved `active` and only for an exact type. Set `rule_version.applies_to_source_rfp = true`, then call `also_correct` for the source RFP. B13b recalculates from the owning step, so B12a/B12b pick up the rule through Rule 8. With a clash, nothing on the RFP changes. A soft type with the box ticked gives 422.
7. **Edit, retire, restore** (FR-RU-03, FR-RU-04, FR-RU-06, W §16.6). Each needs `baseVersion` = `rule.lock_version` and writes the next `version_no` (max + 1), `supersedes_version`, `reason`, event and audit, and increments `lock_version`.
   - Edit (`PUT /rules/{id}`, also "Change in chat"): allowed on `active` and `conflict_open` rules. Runs Rules 2 to 5. A clashing edit of an active rule saves the new version as `conflict_open`; the rule stays `active` and `current_version` stays on the active version (AC-RU-03). An edit of a `conflict_open` rule resolves its open conflicts as `narrow_new` with note "Changed in chat as v{n}", then checks the new version again.
   - Retire: a new version copying the content, status `retired`; `rule.status = retired`; the previous version gets `active_to = now()`. Refused while the rule is the active side of an open conflict (decide it first).
   - Restore (`/restore` restores the last version before retirement; `/versions/{v}/restore` restores v, which must not be the latest): a new version with v's content and `restored_from_version = v`, after Rules 2 to 4. No clash: `active`. Clash: `conflict_open` as in Rule 5 (AC-RU-06: restoring v1 at v3 makes v4; v1 to v3 untouched).
   - Content columns of a version (stage, type, texts, params, scope, source) are never updated. Only `status` changes once, from `conflict_open` to `active` or `deleted`, and `active_from`/`active_to` record when it took effect.
8. **"From the next RFP"** (FR-CL-08, AC-CL-08). Each RFP pins the rule set it uses: `rfp.rules_as_of` is set to `now()` by the first `exact_rules` or `soft_rules` call for that RFP (B10a at extraction, normally). A version applies to an RFP when its scope matches (`all_rfps`, `rfp.manual_id`, `rfp.development_id`) and either `active_from <= rules_as_of` and (`active_to` is null or `> rules_as_of`), or it is the RFP's own also-correct rule (`source_rfp_id = rfp.id`, `applies_to_source_rfp`, `active_from` set). Recalculating an open RFP therefore never picks up a rule taught after it started. `conflict_open` versions are never returned (FRD flow step 6).
9. **Conflict decisions** (`POST /rules/conflicts/{conflictId}/decision`, FR-RU-02, FRD flow step 4). Only here; no chat route decides (FR-CL-11). The conflict must be `open`, else 409. Then, in one transaction:

| Action | Enum | Writes | Outcome text (C05, S16) |
|---|---|---|---|
| `keep` | `keep_existing` | New version `deleted`. A never-active new rule gets `rule.status = deleted`, `deleted_at`, `deleted_by`; an active rule keeps its active version. Events `conflict_resolved`, `deleted` | "Kept {old}. {new} was not saved." |
| `replace` | `replace_with_new` | Old rule: new version `retired`, `active_to` on its active version. New version `active`, `active_from = now()`, `ever_active`, `current_version` moves to it. Events `retired`, `conflict_resolved` | "{new} v{n} active from the next RFP; {old} retired." |
| `narrow` | `narrow_new` | Body `scope` must be one of `narrowOptions`. New rule writes v+1 with that scope, `active`. Events `edited` ("Narrowed so it no longer overlaps {old}"), `conflict_resolved` | "{new} v{n} active from the next RFP, narrowed so it no longer overlaps {old}." |
| `delete` | `delete_new` | As `keep`, but refused when `rule.ever_active` (`ck_rule_never_delete_active`, AC-RU-02) | "{new} deleted. {old} stays active. Recorded in Rule history." |

   - The new version becomes `active` only when its last open conflict row is resolved; `keep` and `delete` resolve all its rows.
   - `narrowOptions` (computed on `GET /rules/conflicts`): scopes inside the new rule's scope that do not overlap the active rule's scope: each other published manual (when the new scope is `all_rfps`) and the source RFP's development. An empty list means narrow is not possible; the frontend keeps "Change in chat".
   - The design's Narrow toast says v1; the FRD flow writes a new version (v2). The FRD wins (W §2 decision 6); the text comes from the server.
   - The outcome text goes to `conflict_outcome` when `raised_message_id` is set; the returned ID is stored in `outcome_message_id` (FRD flow step 4, AC-RU-02).
10. **Applications** (FR-RU-05, AC-RU-05, FQ13): a version was applied where `field_value.set_by_rule_id`/`set_by_rule_version` point at it (current or superseded values; `land_use_line` and `rfp.jurisdiction_rule_*` always have a matching `field_value`). "Used on" is the count of distinct `field_value.rfp_id` over all versions of the rule.
11. Precedence (FR-CL-10: RFP correction, taught rule, dictionary, baseline) is applied by B12a/B12b. Two active rules never clash, so the store returns at most one exact rule per When for a scope chain.

**Seed rule types** (types from the C03c design; `reading_hint` is the soft rule of W §12.2, added here):

| stage | code | label | affects | when_params → then_params | mode |
|---|---|---|---|---|---|
| step_1 | `location_to_emirate` | Location belongs to emirate | location | `{keyword}` → `{emirate_code}` | exact |
| step_2 | `signal_to_development_type` | Signal sets development type | grouping | `{signal}` → `{study_type}` (`regular_tis`, `master_plan`) | exact |
| step_3 | `wording_to_class` | Wording maps to class | wording_to_class | `{wording_any[], attributes{}}` → `{class_code}` | exact |
| step_3 | `exclude_use` | Exclude a use | class_special_case | `{wording_any[]}` → `{exclude: true}` | exact |
| step_4_5 | `preferred_quantity_source` | Preferred quantity source | quantity_source | `{field_key}` → `{document_kind}` | exact |
| step_4_5 | `ratio_for_missing_quantity` | Ratio for a missing quantity | quantity_source | `{field_key, class_code?}` → `{ratio}` (decimal string) | exact |
| step_4_5 | `reading_hint` | Reading hint for documents | quantity_source | none → none (texts only) | soft |
| step_7 | `raise_flag_when` | Raise a flag when | flagging | `{field_key, op, value}` → `{reason}` (`review_reason`) | exact |

Placeholders: the design's example for `wording_to_class` ('Land use reads "showroom"' / 'Class 116'); the others follow the same pattern.

## Data
- **Writes:** `rule` (`code`, `status`, `current_version`, `ever_active`, `lock_version`, `deleted_at`, `deleted_by`), `rule_version` (all columns), `rule_conflict` (`status`, `decision`, `decided_by`, `decided_at`, `raised_message_id`, `outcome_message_id`, `note`), `rule_event` (`rule_id`, `version_no`, `action`, `rule_conflict_id`, `rfp_id`, `note`), `rfp.rules_as_of`, `audit_entry`.
- **Reads:** `rule_type`, `manual`, `emirate`, `rate_class`, `development`, `rfp`, `field_value`, `app_user`; `chat_message.card` (B17b) when `chatMessageId` is sent.
- **Migration** `b16_rules_store`:

| Change | Type | Null | Default | Notes |
|---|---|---|---|---|
| sequence `rule_code_seq` | bigint | | start 1 | Rule codes |
| `rule_version.active_from` | timestamptz | yes | none | Set when the version takes effect |
| `rule_version.active_to` | timestamptz | yes | none | Set when retired or replaced; check `active_to IS NULL OR active_to >= active_from` |
| `rule_version.applies_to_source_rfp` | boolean | no | `false` | Also correct this RFP now |
| `rfp.rules_as_of` | timestamptz | yes | none | Rule pin (Rule 8) |
| index `ix_rule_event_created_at` | btree `created_at DESC` | | | S17 log with no filter |
| index `ix_rule_version_source_rfp_id` | btree, partial `WHERE applies_to_source_rfp` | | | Rule 8 own-RFP lookup |

  Downgrade: drop the two indexes, the four columns and the sequence. Seed: the eight `rule_type` rows above (`created_by` null), inserted by code; the downgrade deletes them by code when no `rule_version` uses them.
- **Indexes behind filters:** `status` → `ix_rule_status`; `affects` → `ix_rule_version_rule_type_id` (join to `rule_type`); `stage` → `ix_rule_version_stage_scope_kind`; `q` on code → `ix_rule_code` (text match on When/Then scans the current versions: shortcut: no trigram index, add `pg_trgm` GIN if rules pass 5,000); conflicts → `ix_rule_conflict_status_created_at`; events → `ix_rule_event_rule_id_created_at`, `ix_rule_event_action_created_at`, `ix_rule_event_created_by_created_at`, `ix_rule_event_rfp_id`, `ix_rule_event_created_at`; applications and "Used on" → `ix_field_value_set_by_rule_id_set_by_rule_version`; types → `ix_rule_type_stage`.

## API
All under `/api/v1`, signed-in session. A rule item is `{ id, code, text, when, then, whenParams, thenParams, stage, stageLabel, type, typeLabel, scope: { kind, manualId, developmentId, label }, status, version, lockVersion, taughtBy: { id, name, initials }, taughtAt, sourceRfp: { id, reference } | null, usedOn }`. `text` is "{when} → {then}"; scope labels "All RFPs", "{manual} manual only", "This development only".

| Method and path | Request | Response | Status |
|---|---|---|---|
| `GET /rules?status=&affects=&q=&page=&pageSize=` | `status`: `active`, `conflict_open`, `retired` (default `active`); `affects`: a `rule_affects` value (S12 `location`, S13 `wording_to_class`) | `{ items, total, page, pageSize, counts: { active, conflicts, retired } }` | 200 |
| `POST /rules` | `{ stage, type, when, then, whenParams, thenParams, scope, alsoCorrectRfpId?, chatMessageId?, reason? }` | 201 `{ id, code, version, status: 'active', message }` ("Saved as rule {code} v{n}. It applies from the next RFP.") | 201, 409 `RULE_CONFLICT`, 422 |
| `PUT /rules/{id}` (gap) | POST body plus `baseVersion` | 200, same shape | 200, 404, 409, 422 |
| `GET /rules/types?stage=` | | `[{ code, label, stage, affects, whenPlaceholder, thenPlaceholder, mode }]`, enabled only | 200 |
| `POST /rules/{id}/retire` | `{ baseVersion, reason? }` | `{ rule, message: "{code} retired as v{n}." }` | 200, 404, 409 |
| `POST /rules/{id}/restore` | `{ baseVersion, reason? }` | `{ rule, message: "{code} restored after the rule checks passed as v{n}." }` | 200, 404, 409, 422 |
| `GET /rules/conflicts?page=&pageSize=` | | `{ items: [{ id, title, createdAt, newRule: item + everActive, activeRule: item, canDelete, narrowOptions: [scope] }], total, page, pageSize }`, oldest first | 200 |
| `POST /rules/conflicts/{conflictId}/decision` | `{ action: 'keep' \| 'replace' \| 'narrow' \| 'delete', scope? (narrow), note? }` | `{ conflictId, decision, message, rules: [item] }` | 200, 404, 409, 422 |
| `GET /rules/events?ruleId=&stage=&action=&userId=&q=&page=&pageSize=` | `action`: a `rule_event_action` value; `q` matches rule code, user name or RFP reference | `{ items: [{ id, at, ruleId, code, version, stage, action, user: { id, name, initials }, rfp: { id, reference } \| null, note }], total, page, pageSize }`, newest first | 200 |
| `GET /rules/{id}/versions` | | `[{ v, stage, type, when, then, whenParams, thenParams, scope, status, isCurrent, reason, restoredFrom, by: { id, name, initials }, at }]` | 200, 404 |
| `POST /rules/{id}/versions/{v}/restore` | `{ baseVersion, reason? }` | `{ rule, message: "v{v} restored as v{n}. The rule checks passed; it applies from the next RFP." }` | 200, 404, 409, 422 |
| `GET /rules/{id}/versions/{v}/applications?page=&pageSize=` | | `{ items: [{ rfpId, rfpReference, valueId, fieldKey, fieldLabel, lineId, appliedAt }], total, page, pageSize }` | 200, 404 |

- 409 `RULE_CONFLICT` `details`: `[{ conflictId, rule: { id, code, version }, activeRule: { id, code, version, text, taughtBy, taughtAt, usedOn } }]`. The rule **is saved** as Conflict open.
- 409 `VERSION_CONFLICT` `details`: `[{ currentVersion, rule }]`. Conflict `title`: "{topic}: two rules give different {classes | emirates | development types | quantity sources | ratios}", the topic being the first When keyword.

| Frontend | Match |
|---|---|
| S16 | Matches, plus `counts`. Restore must send `{ baseVersion }`. Narrow sends `scope` from `narrowOptions` (hide Narrow when empty). Toast texts come from `message`; Narrow says v2 |
| S17 | Matches. Extra fields `code`, `user` object, `isCurrent`. Restore sends `{ baseVersion }`. Applications give `valueId` for the field link |
| C05 | Matches, plus `narrowOptions`, `canDelete`. 409 "already decided" is `VERSION_CONFLICT` |
| C03c | Adds `whenParams`, `thenParams` (from the preview card's `draft`) and `chatMessageId`. Response is a superset of `{ id, version }`. `PUT /rules/{id}` as proposed, plus the same fields |
| S12 | Matches (`affects=location`). Items carry `whenParams` and `thenParams` for the table columns |
| S13 | Sends `affects=wording_to_class` instead of `affects=wording`. Items carry `whenParams` and `thenParams` |

## Background jobs
None. Saves apply at once. `rules_changed` asks B17a to re-index the active rules (its job).

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `InvariantRefusedError` | 422 | `INVARIANT_REFUSED` | The Rule 3 message for the invariant hit; `details` `[{ invariant }]` |
| `RuleConflictError` | 409 | `RULE_CONFLICT` | "This rule conflicts with active rule {code}. It was saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." |
| `RuleInOpenConflictError` | 409 | `RULE_CONFLICT` | "Decide the open conflict between {new} and {code} first." |
| `RuleVersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed {code}. The newer version is shown." |
| `ConflictDecidedError` | 409 | `VERSION_CONFLICT` | "Someone else already decided this conflict." |
| `RuleDraftError` | 422 | `VALIDATION_ERROR` | "Fill When and Then first." · "Pick a rule type for this stage." · "Class {code} is not in the {manual} manual." · "Step 6 cannot be taught: it follows the rule book and the rate tables. Change rates in Admin, Rates." |
| `PreviewMismatchError` | 422 | `VALIDATION_ERROR` | "Preview the rule again before confirming." |
| `DeleteActiveRuleError` | 422 | `VALIDATION_ERROR` | "{code} was active before, so it cannot be deleted. Keep existing discards this version." |
| `NarrowScopeError` | 422 | `VALIDATION_ERROR` | "Pick a narrower scope that does not overlap {code}." |
| `RestoreLatestError` | 422 | `VALIDATION_ERROR` | "v{n} is already the latest version." |
| `EditRetiredError` | 422 | `VALIDATION_ERROR` | "Restore {code} before editing it." |
| `AlsoCorrectNotPossibleError` | 422 | `VALIDATION_ERROR` | "This rule type cannot correct this RFP now. Untick Also correct this RFP now." |
| shared `NotFoundError` | 404 | `NOT_FOUND` | "Rule not found." · "Conflict not found." |

## Security and audit
- Every route needs a session. Admin is open to every user (W §16, no roles).
- `alsoCorrectRfpId` and `source_rfp_id` must be the RFP of the chat thread in `chatMessageId` (when sent); the server never trusts an RFP ID alone for a write to that RFP. Applications return only the RFP reference and field, never values or document text.
- `audit_entry` (`entity_table = 'rule'` or `'rule_conflict'`) for: save (`create`), edit, narrow (`update`), retire, restore, activation (`status_change`), keep and delete (`delete`), each decision (`update` with the decision), with user, time and reason (AC-RU-08).
- Never logged: When and Then text, params, notes, reasons.

## Scale and performance
- Tens to low hundreds of rules, a few versions each; thousands of events a year. Applications grow with RFPs (one `field_value` row per rule-set value).
- `exact_rules` and `soft_rules`: one indexed query per stage per run (`ix_rule_version_stage_scope_kind` joined on `rule.current_version` and the other versions by primary key), under 20 ms. No cache: a save applies on the next RFP without a restart.
- Targets (p95): lists under 200 ms; save, edit and decision under 300 ms plus the `also_correct` hand-off.
- "Used on" for a list page: one grouped count over the page's rule IDs on `ix_field_value_set_by_rule_id_set_by_rule_version`.

## Observability
- Log events: `rule.saved` (`rule_id`, `code`, `version`, `stage`, `type_code`, `status`, `rfp_id`), `rule.refused` (`stage`, `type_code`, `invariant`), `rule.conflict_opened` (`conflict_id`, `rule_id`, `active_rule_id`), `rule.conflict_decided` (`conflict_id`, `decision`), `rule.retired`, `rule.restored` (`rule_id`, `version`, `restored_from`), `rule.pinned` (`rfp_id`).
- Metrics: `rules_saved_total{status}`, `rules_refused_total{invariant}`, `rule_conflicts_open` (gauge), `rule_conflict_decisions_total{decision}`, `rules_lookup_seconds{stage}`.
- The request ID from the middleware is on every log line and in `audit_entry`.

## Tests
- **Unit:** invariant detection on params and on text (internal capture, PHG, rate, level), with harmless texts that mention "rate" in a class name passing; scope overlap matrix; When overlap per type, including `wording_to_class` against `exclude_use`; title builder; `narrowOptions`; code format; outcome texts.
- **Integration (PostgreSQL, fake hooks):**
  - Save with no clash → v1 `active`, event `created`, audit row; with a clash → 409, but `rule`, `rule_version`, `rule_conflict` and `conflict_opened` are committed.
  - `chatMessageId` with a changed draft → 422.
  - Pin: RFP A pinned before a save does not get the rule, also after a recalculation; RFP B pinned after it does; `conflict_open` versions are never returned; the also-correct RFP gets its own rule and `also_correct` is called once.
  - Edit of an active rule that clashes → new version `conflict_open`, rule still `active` on the old version.
  - Each decision: versions, statuses, events, `outcome_message_id` from the fake hook; a second decision → 409; delete of an ever-active rule → 422.
  - Retire while the active side of an open conflict → 409. Stale `baseVersion` → 409 with the current version.
  - Content columns of existing versions are unchanged after every action (row compare).
  - Downgrade of the migration.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-RU-01 | `test_ac_ru_01_saved_rule_in_tab_and_search`: a saved rule is in `status=active` at once; each status lists only its rules; `q` matches code, text and stage label |
| AC-RU-02 | `test_ac_ru_02_decisions_close_conflict`: each action resolves the conflict, writes versions and `rule_event`, posts the outcome; delete refused when ever active |
| AC-RU-03 | `test_ac_ru_03_edit_makes_next_version`: edit gives vN+1; a clashing edit returns 409 and does not activate |
| AC-RU-04 | `test_ac_ru_04_retire_restore_add_versions`: each adds a version and an event |
| AC-RU-05 | `test_ac_ru_05_filters_and_applications`: stage, action, user and rule filters combine; applications list RFP and field per version |
| AC-RU-06 | `test_ac_ru_06_restore_v1_makes_v4`: v4 has v1 content; v1 to v3 unchanged |
| AC-RU-07 | `test_ac_ru_07_value_links_rule_version`: a value set by a rule returns `setByRule { ruleId, version }` that `GET /rules/{id}/versions` resolves |
| AC-RU-08 | `test_ac_ru_08_actions_audited`: every action has `audit_entry` with user, time and reason |
| AC-CL-08 | `test_ac_cl_08_store_active_v1_next_rfp`: v1 active, applies to an RFP pinned later, other open RFPs unchanged |
| AC-CL-09 | `test_ac_cl_09_store_conflict_open_old_rule_matches`: `exact_rules` still returns the active rule until a decision |
| AC-CL-11 | `test_ac_cl_11_store_decisions_only_in_rules`: no route other than the decision endpoint resolves a conflict; no rule becomes active without a save request |

- **Fixtures (built by code, invented):** manuals and a few published classes from the B04 test load; users "A. Colleague" and "B. Colleague"; rules `R-900` (conflict open) and `R-901` v3 (active) as in C05's mock; RFP "Example Harbour", plot "0000000", with values set by `R-901`.

## Out of scope
- The `/teach` preview, `rule_read` rows, chat replies and the three-times suggestion: B17b. Thread messages: B17a.
- Applying rules during a run and precedence: B10a, B12a, B12b, B13a. The recalculation behind Also correct: B13b.
- Dictionary and location screens and their saves: B19 (it calls `conflicts_for_location` and `conflicts_for_wording`).
- Archiving retired rules after a period (FRD A2 open question): not built.

## As built (G8, 21 December 2026)
- Modules (`app/services/rules/`):
  - `types.py`: the registry of the eight types: param schemas (strict, snake_case), mode, clash family, title noun, and the matchers the pipeline runs.
  - `invariants.py`: the four invariants, on the Then params at any depth, the When params at the top level, the Then text, and the When text for the two rule-book invariants. A harmless "rate" in a class name passes: the text check needs a number or a setter.
  - `store.py`: draft checks, `find_conflicts`, save, edit, retire, restore and the four decisions. `lookup.py`: the pin, `exact_rules`, `soft_rules`, `read_for_draft`, `list_active`, `conflicts_for_location`, `conflicts_for_wording`. `views.py`: the read payloads. `scopes.py`: overlap, labels, `narrowOptions`.
  - `app/services/rules/__init__.py` keeps the pipeline calls (`active_for`, `soft_rules_for`, `record_application`) and reads the store for the RFP in `Scope.rfp_id` (`rules.scope_of(rfp)` in B10a, B11, B12a, B12b). B11's `merge`/`preferred_source` maps to `step_4_5`/`preferred_quantity_source`. `record_application` counts and logs only: the application is the value's `set_by_rule_*` (rule 10).
- A fifth hook, `preview_of(db, *, chat_message_id) -> card.draft | None`, filled by B17b. Before B17b, a confirm with `chatMessageId` is refused ("Preview the rule again before confirming."). `chat_outcome` returns the reply message ID, which a conflict save stores in `raised_message_id`.
- `also_correct` is filled by B13b (`app/services/review/taught.py`): `start_recalculation` from the owning step (`step_1`, `step_2`, `step_3`, `step_4` for Steps 4 and 5, `flags` for Step 7), dispatched after the commit. A run already going on the RFP gives 409 `PIPELINE_RUNNING` and nothing is saved. `alsoCorrectRfpId` without `chatMessageId` is refused: the server never trusts an RFP ID alone.
- The version window uses `clock_timestamp()`, not `now()`, for `active_from`, `active_to` and `rules_as_of`, so a pin and a save in one transaction keep their order.
- A version stays `active` after it stops applying; `active_to` ends it. An edit, restore or replace that activates a new version closes the previous one's window.
- An edit, retire or restore discards a pending version that is still in conflict: its open conflicts close as `narrow_new` ("Changed in chat as v{n}") and the version becomes `deleted`.
- `keep` on a rule that was active before puts it back on its in-force version (or its last retired version); only a never-active rule becomes `deleted`.
- `replace` while the new version still has other open conflicts answers "{old} retired. {new} v{n} still conflicts with another active rule."; `narrow` into a scope that still meets another active rule opens new conflicts on v+1 ("… narrowed, but it still conflicts with another active rule.").
- Rule codes skip a code already taken (test fixtures insert `R-9xx`).
- `GET /rules` `counts.conflicts` is the number of open conflicts; `status=conflict_open` lists rules whose status is Conflict open (a pending edit of an active rule shows under Open conflicts only).
- 409 `VERSION_CONFLICT` `details` is `[{ currentVersion, rule }]`. Retire on a rule that is not active gives 422.

## Done
- [ ] README §7 checklist
- [ ] `rfp.rules_as_of` and the `rule_version` columns added to README §4; B10a, B12a, B12b, B13a call `exact_rules`/`soft_rules` only through this service
- [ ] Hooks filled by B13b, B17a and B17b, with fakes in this session's tests
- [ ] Every outcome text matches C03c, C05 and S16 word for word, except the Narrow version number (FRD)
- [ ] S16, S17, C05 and C03c API sections updated with the differences in the table above, in the same PR
