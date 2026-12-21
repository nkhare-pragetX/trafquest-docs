# B17b Chat commands and teach

**Branch:** `feature/be-b17b-chat-commands` · **Depends on:** B17a, B13b, B16 · **Status:** see [README](README.md) §2

## Goal
Run the chat commands on the server: `/help`, `/source`, `/correct` and `/teach` (with `/learn` as a second name). `/correct` changes one value on this RFP through the B13b corrections service. `/teach` reads the rules store, drafts a structured rule, restates it and warns about clashes, but never saves: the engineer confirms in the C03c rule builder and the save goes through `POST /rules` (B16).

## FRD IDs and workflow sections
- FRD E13: FR-CL-03 (server half: `/correct` and `/source` only inside an RFP), FR-CL-04, FR-CL-05 (server half), FR-CL-06, FR-CL-07, FR-CL-08 and FR-CL-09 (the chat reply; B16 writes the rule), FR-CL-11.
- AC-CL-04, AC-CL-05, AC-CL-06, AC-CL-07, AC-CL-08 (chat reply), AC-CL-09 (chat reply), AC-CL-11.
- W §11.3 (commands), §12.1 (sentence to rule), §12.3 (corrections, three-times suggestion), §18.2 (security). FRD 1.1 FR-CL-04: "confirmations reset" is now "the affected flags reopen and the RFP recalculates from the owning step" (B13b rule 1); Fix on a flag opens the chat with the flag context and `/correct` prefilled, and confirming closes the flag as Fixed.
- README §5: FQ14 (context `{ rfpId, screen, flagId? }`, no sections).

## Depends on
| Session | What this session uses |
|---|---|
| B17a | `chat_thread`, `chat_message` storage, the message shape `{ id, threadId, author, command, text, context, actions, sources, createdAt, status }`, the actions shape, `POST /chat/threads/{threadId}/messages`. B17a sends every text starting with `/` to `commands.dispatch(db, thread, user, text, context)` |
| B13b | `corrections.apply(db, *, rfp_id, field_id, value, note, base_version, flag_id=None, user, channel, chat_message_id)` → `{ review, nextFlagId }` |
| B13a | The value-source reader behind `GET /rfps/{id}/values/{valueId}` (C02 shape) |
| B16 | `rules.read_for_draft(db, *, stage, manual_id, development_id)` → `{ active_rules, open_conflicts }`; `rules.find_conflicts(...)`; `rules.check_invariants(draft)` → refusal message or `None`; `rule_type` rows with their when/then parameter keys; `POST /rules` and `PUT /rules/{id}`, which call `teach.post_outcome` here |
| B09 | `InferenceClient` with purpose `teach_drafting`, `llm_call` rows, the per-RFP cost limit (warning only) |
| B04 | `manual` and `rate_class` (published version) to check a drafted class code and emirate |
| B03 | Session user, `audit.record(...)` |

## Inputs and outputs
- **In:** a user message on an RFP or general thread: `text` starting with `/`, the `context`, and one optional structured part (`correct`, `teach` or `source`) sent by the C03b and C03c cards.
- **Out:** the user message and one agent reply in `chat_message` (`command` set), the reply's `card`, `rule_read` rows for each `/teach` draft, `llm_call` rows, and through B13b a correction with recalculation.
- **Service called by B16:** `teach.post_outcome(db, *, chat_message_id, outcome)` writes the saved, refused or conflict reply into the thread of the preview message.

## Rules
1. **Parsing.** A command is `^/(\w+)` at the start of the text. `/learn` is read as `/teach` (W §11.3 [Proposed]). Anything else after `/` is an unknown command: 422, nothing stored (C03b toast). Text not starting with `/` stays with B17a.
2. **Where commands work.** `/help` and `/teach` on every thread. `/correct` and `/source` only on an RFP thread (`chat_thread.kind = 'rfp'`) (FR-CL-03, W §11.3). The RFP is always `chat_thread.rfp_id`; `context.rfpId` must equal it or the request is refused. The server never takes an RFP from the payload.
3. **`/help`.** Reply text, built by the server from the commands allowed on the thread (C03b):
   - RFP thread: "Commands: /teach (teach the agent a rule); /correct (correct a value for this RFP only); /source (open the source of a value); /help (list commands). Without a command I only answer questions; I never change data."
   - General thread: "Commands: /teach (teach the agent a rule); /help (list commands). Without a command I only answer questions; I never change data."
   - `/learn` is accepted but not listed: the FRD and screens name `/teach`.
4. **`/source`.**
   - With `source.valueId`: read the value through the B13a reader, scoped to the thread's RFP. Reply text "Source of {label}." and `card: { kind: 'source', value }` with `value` in the C02 shape. The frontend opens C01 for it.
   - Without `valueId`: reply "Pick a value to open its source." with `card: { kind: 'source_pick' }`. The C03b card fills its buttons from the screen.
5. **`/correct`** (FR-CL-04, AC-CL-04, W §12.3):
   - Without `correct`: reply "Pick the field, enter the new value and a note." with `card: { kind: 'correct_form', flagId }`. The fields come from the screen (C03b).
   - With `correct: { fieldId, value, note, baseVersion, flagId?, basis? }`: `note` and `value` are required. Call `corrections.apply` with `channel = 'chat_correct'` and `chat_message_id` = the user message. Same service, same recalculation and audit as the change dialog. Only `correction.channel` and `driven_by` (`chat_correction` instead of `engineer_override`) differ.
   - Reply text (C03b, S06b): "Corrected for this RFP only, with your note. The RFP recalculated from the owning step. To use this on future RFPs, type /teach." With `flagId`, prefix "Flag closed as Fixed. ".
   - `card: { kind: 'correction', field, newValue, review, nextFlagId }` (`review` is the S06a payload).
   - Nothing changes later RFPs (W §12.3).
6. **Three-times suggestion** (W §12.3 [Proposed]; not in the FRD). After each successful `/correct`:
   - Counts only class corrections: the B11 class field key on a land-use line.
   - Signature: (manual of the RFP, line wording lower-cased with spaces collapsed, new class code).
   - Counts `correction` rows with that signature where `learn_choice = 'correct_once'`, `channel` in (`review_dialog`, `chat_correct`), across **distinct RFPs, by any user**. A rule is shared by everyone (no roles, W §2), so whose corrections they were does not matter.
   - When there are 3 or more, and `rules.find_conflicts` finds no active or `conflict_open` rule with the same when and then, add to the reply: "You made this same correction on {n} RFPs. Teach it as a rule so future RFPs use it?" with one action `{ kind: 'command', label: 'Teach this as a rule', command: '/teach', prefill: { stage: 'step_3', type: <wording-to-class code>, when, then, scope: { kind: 'manual', manualId } } }`.
   - Other fields never suggest. Extend this only when a matching rule type exists.
7. **`/teach` opening.** No sentence and no `teach` part: reply (C03c) "Pick the stage and rule type in the rule builder, then fill When and Then. I will restate the rule for you to confirm." with `card: { kind: 'teach_open' }`. The screen picks the default stage (C03c).
8. **`/teach` with a sentence** (`/teach showroom on a main road is 116 in Dubai`) (W §12.1, FR-CL-06):
   1. Read first: `rules.read_for_draft` for each teachable stage (`step_1`, `step_2`, `step_3`, `step_4_5`, `step_7`). Scope is the RFP's manual and development, or every scope on the general thread. Current version only.
   2. Write one `rule_read` row per rule read (`read_kind = 'active_rule'`) and per open conflict (`'open_conflict'`, with `rule_conflict_id`), against the agent reply message (AC-CL-06).
   3. One `teach_drafting` call: the sentence, the enabled `rule_type` rows with their parameter keys, the rules read (text only) and the context. No tools, JSON schema output: `{ stage, typeCode, whenText, thenText, whenParams, thenParams, scope }`.
   4. Then the same checks and preview as step 9. If the output is not valid JSON or names an unknown type, reply "I could not turn that into a rule. Fill the rule builder instead." with `card: { kind: 'teach_open' }`.
9. **Builder preview** (`teach: { stage, type, when, then, scope, alsoCorrectRfpId?, ruleId?, baseVersion? }`, sent by "Preview rule in chat") (FR-CL-06, FR-CL-07):
   1. Check the input: `stage` is a teachable stage, not Step 6. `type` is an enabled `rule_type` of that stage. `when` and `then` are 1 to 500 characters. `scope.kind = 'development'` and `alsoCorrectRfpId` only on an RFP thread, and equal to that RFP's development and RFP.
   2. Read the rules and write `rule_read` as in step 8. Use only the chosen stage and the overlapping scope.
   3. Get `whenParams` and `thenParams` from the When and Then text with one `teach_drafting` call (fixed stage and type).
   4. Check the parameters in code. A class code must be in the published `rate_class` list of the scope manual, and not reserved or superseded. An emirate code must exist in `emirate`. The model never adds a class (W §18.4).
   5. `rules.check_invariants`: a refusal makes a refused preview.
   6. `rules.find_conflicts` against active rules of the same stage and overlapping scope, leaving out `ruleId` (an edit from S16 or "Change in chat").
   7. Reply text, from code: "{stage label} · {rule type label}: when {when}, then {then}. Scope: {scope label}." plus " It will also correct this RFP now." when `alsoCorrectRfpId` is set (C03c).
      - Overlap: add " This clashes with active rule {code} v{n}: when {when}, then {then}. If you confirm, it is saved as Conflict open and {code} stays in use." (FR-CL-07).
      - Refused: the text is the B16 refusal message instead. Design: "Refused. This would override a rule-book invariant (internal capture is never applied; the Peak Hour Generator never governs). Nothing was saved. Use /correct to change this RFP only." Add a `/correct` command action on an RFP thread.
   8. `card: { kind: 'teach_preview', draft: { stage, type, when, then, whenParams, thenParams, scope, alsoCorrectRfpId, ruleId, baseVersion }, overlaps: [rule summary], refused: { message } | null, canConfirm }`.
   9. Nothing is written to `rule`, `rule_version` or `rule_conflict` (AC-CL-11).
10. **Confirm.** C03c sends `POST /rules` (or `PUT /rules/{id}`) with `chatMessageId` = the preview message. B16 takes `whenParams`/`thenParams` from that message's `card.draft`. It refuses with 422 `VALIDATION_ERROR` "Preview the rule again before confirming." if stage, type, when, then, scope or `alsoCorrectRfpId` differ. Then it saves and calls `teach.post_outcome`.
11. **Outcome replies** (`teach.post_outcome`). The server first writes a user line "Confirm" (`command = 'teach'`), then the agent reply:
    - Saved (FR-CL-08): "Saved as rule {code} v{version}. It applies from the next RFP." When the RFP was also corrected, add " Also corrected on this RFP: flags from that step reopen and the RFP recalculates." Action `{ kind: 'link', label: 'Open in Rule history', href: '/admin/rules/history?rule={ruleId}' }` (C03c).
    - Conflict (FR-CL-09, C05 chat form): heading "This rule conflicts with an active rule", then `card: { kind: 'rule_conflict', conflictId, newRule, activeRule }`. `activeRule` carries "Taught by", the date and "applied on {n} RFPs" from the B16 summary. Text "Saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." Action `{ kind: 'link', label: 'Open conflicts in Rules', href: '/admin/rules?tab=conflicts&conflict={conflictId}' }`. No decision buttons. B16 sets `rule_conflict.raised_message_id` to this reply.
    - Refused at save (B16 `INVARIANT_REFUSED`, for example a check that changed after the preview): the refusal text as in step 9.
12. **Precedence** (FR-CL-10) is applied by B12a/B12b. Commands here never apply rules to values.

## Data
- **Reads:** `chat_thread`, `chat_message`, `rule`, `rule_version`, `rule_type`, `rule_conflict` (through B16), `correction`, `field_value`, `land_use_line`, `rfp`, `manual`, `rate_class`, `emirate`.
- **Writes:**
  - `chat_message`: `command` (`help`, `source`, `correct`, `teach`), `body`, `context`, `actions`, `card`, `reply_to_message_id`, `llm_call_id`, `author_kind` `user` or `agent`.
  - `rule_read`: `chat_message_id`, `read_kind`, `rule_id`, `rule_version`, `rule_conflict_id`.
  - `llm_call` (through B09). `correction` (through B13b).
- **Migration** `b17b_chat_card_and_correction_signature`:
  - `chat_message.card jsonb NULL` (no default). Holds the command card; B16 reads `card.draft` on confirm. B17a reads it for the message list.
  - Index `ix_correction_field_key_new_value_text` on `correction (field_key, new_value_text)`, partial `WHERE learn_choice = 'correct_once'`. It serves the three-times count.
  - Downgrade: drop the index, then drop the column.
- **Seed:** none. B16 seeds `rule_type`.

## API
`POST /chat/threads/{threadId}/messages` (B17a owns the route; this session owns the command branch).

- **Request:** `{ text, context: { rfpId?, screen, flagId? }, correct?, teach?, source? }`. At most one structured part, and it must match the command in `text`.
  - `correct`: `{ fieldId, value, note, baseVersion, flagId?, basis? }` (`basis` passed to B13b: `engineer_entry` default or `professional_figure`)
  - `teach`: `{ stage, type, when, then, scope: { kind: 'all_rfps' | 'manual' | 'development', manualId?, developmentId? }, alsoCorrectRfpId?, ruleId?, baseVersion? }`
  - `source`: `{ valueId }`
- **Response 201:** the agent reply message in the B17a shape, plus `card` (shapes in Rules 4–9).
- **Status codes:** 201; 404 `NOT_FOUND` (thread not visible to the user, value or field not on this RFP); 409 `VERSION_CONFLICT` (with the current `lock_version` in `details`); 409 `WRONG_STATUS` (from B13b); 422 `VALIDATION_ERROR`.
- **Pagination:** none.
- **Frontend:**

| Session | Matches? | Difference |
|---|---|---|
| C03a | Yes | `card` is added to the message. Render it by `kind` |
| C03b | No | `/help` is posted and the server reply is shown (not a local reply). "Apply to this RFP" posts `{ text: '/correct', context, correct: {...} }` to the chat endpoint instead of `POST /rfps/{id}/corrections`. The response `card.review` and `card.nextFlagId` replace `{ review, nextFlagId }`. A `/source` button posts `{ text: '/source', source: { valueId } }`, then opens C01 |
| C03c | No | "Preview rule in chat" posts `{ text: '/teach', context, teach: {...} }` and shows the returned `teach_preview` card (`canConfirm`, `overlaps`, `refused`). Confirm sends `chatMessageId` with `POST /rules` / `PUT /rules/{id}`, then refetches the thread. The server writes the "Confirm" line and the outcome message, so the outcome texts are not built in the browser |
| S06b | Follows C03b | Same `correct` body |

## Background jobs
None. `/teach` drafting is one synchronous model call inside the request. Recalculation after `/correct` belongs to B13b.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `UnknownCommandError` | 422 | `VALIDATION_ERROR` | Unknown command. Type / to see the list. |
| `CommandNeedsRfpError` | 422 | `VALIDATION_ERROR` | /correct and /source work only inside an RFP. |
| `CorrectionInputError` | 422 | `VALIDATION_ERROR` | Enter the new value and a note. |
| `TeachInputError` | 422 | `VALIDATION_ERROR` | Fill When and Then first. |
| `StepSixNotTeachableError` | 422 | `VALIDATION_ERROR` | Step 6 cannot be taught: it follows the rule book and the rate tables. Change rates in Admin, Rates. |
| `RuleTypeError` | 422 | `VALIDATION_ERROR` | Pick a rule type for this stage. |
| `UnknownClassError` | 422 | `VALIDATION_ERROR` | Class {code} is not in the {manual} manual. |
| `ContextMismatchError` | 422 | `VALIDATION_ERROR` | This chat belongs to another RFP. Reload the page. |
| (B13b) `VersionConflictError` | 409 | `VERSION_CONFLICT` | Someone else changed this RFP. It has been reloaded; check the value and apply again. |
| (B13b) | 409 | `WRONG_STATUS` | B13b's message |
| `NotFoundError` | 404 | `NOT_FOUND` | Not found. |

A model failure during drafting is not an error. The reply says so (Rule 8).

## Security and audit
- Signed-in session (B03). A general thread is visible only to its owner. An RFP thread is visible to every user (no roles) but is bound to its RFP: `correct`, `source` and `alsoCorrectRfpId` act only on `chat_thread.rfp_id`.
- The sentence and the stored rule texts are user data. The drafting prompt keeps them in a data block. The call has no tools, and only JSON that passes the schema is used. Code checks every class and emirate code.
- Audit: `/correct` writes the same `audit_entry` rows as the change dialog, through B13b. A preview writes no rule and no audit row: `rule_read` and `chat_message.command` are its record (index `ix_chat_message_command`). Rule saves are audited by B16.
- Never logged: message text, the sentence, When/Then text, values, notes, prompts or model output.

## Scale and performance
- Volumes: about 10 chat questions per RFP (W §18.3), a few commands each. Tens to low hundreds of active rules. Thousands of corrections a year.
- Targets: `/help`, `/source` and `/correct` within 500 ms plus the B13b recalculation time. `/teach` previews p95 under 8 s, bounded by the B09 timeout.
- Queries:
  - Rules read: `ix_rule_version_stage_scope_kind`, `ix_rule_version_scope_manual_id`, `ix_rule_conflict_status_created_at`.
  - Three-times count: `ix_correction_field_key_new_value_text`, then a join to `field_value` and `land_use_line` by primary key.
  - Read log: `ix_rule_read_chat_message_id`.

## Observability
- Log events:
  - `chat.command`: `command`, `thread_kind`, `rfp_id`, `outcome`, `duration_ms`
  - `chat.teach.previewed`: `stage`, `rule_type_code`, `rules_read`, `overlaps`, `refused`, `llm_call_id`
  - `chat.correct.applied`: `rfp_id`, `field_key`, `flag_id`
  - `chat.teach.suggested`: `rfp_id`, `count`
- Metrics: `chat_commands_total{command,outcome}`, `chat_teach_preview_seconds`, `chat_teach_refused_total`, `chat_teach_overlap_total`, `chat_correction_suggestions_total`.
- The request ID from the middleware is on every log line and on `llm_call`.

## Tests
- **Unit:**
  - Parser: `/help`, `/learn x` → teach with the sentence, `/xyz` → unknown, `/ 5` → not a command.
  - `/help` text for an RFP thread and for the general thread.
  - Restatement text with the overlap and "also correct" sentences.
  - Signature normalisation (case, spaces).
  - Structured-part mismatch (`teach` sent with `/correct`) → 422.
- **Integration (PostgreSQL, fake `InferenceClient`):**
  - `/correct` with `flagId` calls B13b with `channel = 'chat_correct'` and returns "Flag closed as Fixed. …" with `review` and `nextFlagId`.
  - `/correct` on the general thread → 422. A stale `baseVersion` → 409 with the current version.
  - `/source` with a value from another RFP → 404.
  - A `/teach` preview writes `rule_read` rows (active rules and open conflicts) and no `rule` row.
  - A drafted class not in the manual → 422.
  - The three-times suggestion appears on the third distinct RFP and not on the second, and not when an active rule already covers it.
  - `teach.post_outcome` writes the "Confirm" line and the saved, conflict and refused replies with their actions.
  - Downgrade of the migration.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-CL-04 | `test_ac_cl_04_correct_same_as_dialog`: the same change by `/correct` and by the dialog gives equal recalculation steps and audit rows, apart from `channel` and `driven_by` |
| AC-CL-05 | `test_ac_cl_05_step6_not_teachable`: a `step_6` preview → 422 with the reason |
| AC-CL-06 | `test_ac_cl_06_read_before_restate`: `rule_read` rows exist for the preview message, and the restatement names the overlapping rule |
| AC-CL-07 | `test_ac_cl_07_internal_capture_refused`: the preview is refused with the reason and a `/correct` action, and no rule rows are written; a clashing draft lists the overlap |
| AC-CL-08 | `test_ac_cl_08_saved_reply`: after a B16 save, the thread has "Saved as rule {code} v1. …" and the Rule history link |
| AC-CL-09 | `test_ac_cl_09_conflict_reply`: the reply names both rules and links `/admin/rules?tab=conflicts&conflict={id}`, with no decision actions |
| AC-CL-11 | `test_ac_cl_11_no_rule_without_confirm`: `/teach` and previews never create `rule` or `rule_conflict` rows |

- **Fixtures (built by code):** an invented RFP "Example Harbour", plot "0000000", with two lines; recorded `teach_drafting` answers (valid, invalid JSON, an internal-capture rule, an unknown class); three invented RFPs with the same class correction; active rule `R-901` and conflict-open rule `R-900`.

## Out of scope
- Plain answers, threads, read state, search, clarifying questions and the message list: B17a.
- Rule save, invariants, conflict detection, decisions, history and `PUT /rules/{id}`: B16.
- The corrections service, recalculation and flag closing: B13b. The value-source shape: B13a.
- Applying rules during a run, and precedence: B10a, B12a, B12b.
- Setting `correction.resulting_rule_id` after a suggestion is taught: not built.

## As built (G8, 21 December 2026; built together with B17a in one commit)
- `app/services/chat/commands.py` (parsing, `dispatch`, `/help`, `/source`, `/correct`, the three-times `suggest`), `app/services/chat/teach.py` (`preview`, `post_outcome`, `preview_of`). A refused command is rolled back to a savepoint, so nothing is stored.
- Migration `0018` (`b17b_chat_card_and_correction_signature`): `chat_message.card`, partial `ix_correction_field_key_new_value_text`.
- B16 changes in this PR: `hooks.Outcome.user_id` (the "Confirm" line needs its author), `store.check_head`, `errors.UnknownClassError`, `committed` also dispatches index jobs.
- Deviations (reported):
  - The three-times count is B13b's (`pattern_key`, distinct RFPs, once per RFP, all channels); B17b registers the handler. It skips non-class fields and an active or conflict-open `wording_to_class` rule with the same wording and class. Outside `/correct` (the review dialog) the suggestion is posted in the RFP thread as an agent message.
  - `/correct` commits the correction before the reply (B13b dispatches the recalculation after the commit), then waits inline like `POST /corrections`; the reply is written in a second transaction.
  - AC-CL-04: B13b already records a line value changed by `POST /corrections` with channel `chat_correct` and `driven_by = chat_correction` (`change._channel_of`), so the dialog and `/correct` do not differ by channel as this file says. Not changed here (B13b's code); the test asserts the chat side only.
  - Conflict reply: the heading "This rule conflicts with an active rule" is `card.title`; the text is B16's outcome message.
  - The drafted scope kind is bound by code to the thread's RFP (manual or development); the model gives no IDs.
- Tests: `tests/unit/test_chat_unit.py`, `tests/integration/test_chat_commands.py`, `tests/acceptance/test_ac_chat.py` (B17b ACs). The C03b and C03c API sections already carried these shapes, so they were not changed.

## Done
- [ ] README §7 checklist
- [ ] `/learn` works the same as `/teach`
- [ ] Every reply text above matches C03b, C03c and C05 word for word
- [ ] Commands on another user's general thread or another RFP get 404 or 422, and nothing is written
- [ ] C03b and C03c API sections updated with the shapes in the API table, in the same PR
