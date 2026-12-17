# B22 Proposal: generate and edit with AI

**Branch:** `feature/be-b22-proposal` · **Depends on:** B09, B15, B20 · **Status:** see [README](README.md) §2

## Goal
Generate the proposal from a published proposal template and the frozen snapshot, as a job with visible steps and a Cancel that saves nothing. Let the engineer change the wording of one section at a time with Gemini, while every number and snapshot value stays locked behind a placeholder that code checks after each edit. Mark the proposal out of date when the RFP moves on.

## FRD IDs and workflow sections
- FRD E14: FR-OP-03, FR-OP-04, FR-OP-05, FR-OP-06 (filling side: unknown placeholders left empty; fee-basis clause), FR-OP-08 (proposal out of date, reopen), FR-OP-10 (fee never computed).
- AC-OP-03, AC-OP-04, AC-OP-05, AC-OP-06 (filling side), AC-OP-08 (proposal side), AC-OP-10.
- W §15.3, §15.5, §14.4 and §14.5 (when the fee-basis clause applies), §18.2 (text is data), §18.3 (cost).
- FRD 1.1 status flow: this session moves the RFP from `generate_proposal` to `approval_required` when the proposal is ready (FQ8 resolved). FRD 1.1 S08.7, AC-OP-04: no Generating screen; progress and Cancel are on Output (FQ11 resolved). FRD 1.1 FR-AM-06/07: the fee-basis clause only for a kept assumption.

## Depends on
| Session | What this session uses |
|---|---|
| B15 | `rfp_snapshot` (payload, `snapshot_no`), the TG sheet `generated_output` of the same snapshot, the S08a output fields (`PATCH /rfps/{id}/output/fields`), reopen (new `rfp.revision_no`), approval |
| B20 | `templates.published(db, 'proposal')`, `templates.version_file(db, template_id, version_no)`, `templates.fields()`, the placeholder mapping in `template_version.placeholders` |
| B09 | `InferenceClient` with purpose `proposal_edit`, `llm_call`, the per-RFP cost limit (warning only) |
| B06b | Job runner: `background_job` (kind `proposal_generation`), steps, progress, `cancel_requested_at`, retries |
| B06a | `Storage` for the template file and the built DOCX |
| B13a/B14 | `review_item` kinds `assumption` and `missing_input` as frozen in the snapshot (fee-basis clause) |
| B03 | Session user, `audit.record(...)` |

## Inputs and outputs
- **In:** a template choice; plain-language edit instructions; undo requests.
- **Out:** `proposal` (status, masked `sections`, base DOCX), `proposal_edit` rows, `llm_call` rows, audit entries; the final DOCX for B15 at approval.
- **Services other sessions call** (`app/services/proposal/`):
  - `proposal.current_state(db, rfp_id) -> { status, proposal_id, fee_basis_clause_inserted }` for the B15 output payload. It reads `out_of_date` (Rule 12). There is no stage mapping: this session writes `rfp.status` itself (Rules 4, 3).
  - `proposal.mark_out_of_date(db, *, rfp_id, reason)`: B15 reopen, B18 rate publish on an unapproved RFP.
  - `proposal.final_document(db, rfp_id) -> stored_file_id`: B15 calls it on approval and records the `generated_output` of kind `proposal_document`.

## Rules
**Generate** (W §15.3 steps 1 to 4, FR-OP-03, FR-OP-04)
1. `POST /rfps/{id}/output/proposal` needs `templateId` (Generate stays locked until a template is picked). The template must be an active `proposal` template with a published version (AC-OP-03); the version used is that published version, stored in `proposal.template_version_id`.
2. The RFP must have status `generate_proposal` or `approval_required` and a ready TG sheet for its latest snapshot; else 409 `WRONG_STATUS`. `baseVersion` = `rfp.lock_version`.
3. A running generation for the same RFP and revision is returned as is (README §3: a second start returns the running job). A new generation over a `ready` proposal ("Change template") sets the old one `out_of_date` with reason "Replaced by a new generation" and the RFP back to `generate_proposal` (no ready proposal). One live proposal per RFP and revision (`uq_proposal_rfp_id_revision_no_live`).
4. The job runs five steps; key, S08.7 label and work:

| Step | Label (S08.7) | Work |
|---|---|---|
| `read_results` | Reading the study results and the TG sheet | Load the snapshot payload and the TG sheet row of the same `snapshot_id` |
| `fill_placeholders` | Filling the template placeholders | Render the DOCX with docxtpl. **Every** placeholder value is written as a marker `⟦key⟧` (list items `⟦plots[0].governing_trips⟧`), never as the value. A placeholder whose mapping is null (B20) gets the marker `⟦field:name⟧` |
| `write_scope_fee` | Writing scope and basis of fee | The template's own `{% if %}` blocks choose scope by `study_level`, `study_type` (master plan parts) and one section per plot (`plots` loop). Code sets `fee_basis_clause` (Rule 5). No AI: the text comes from the template |
| `check_figures` | Checking fee and figures against the TG sheet | Every marker resolves to a snapshot value or a known field; trip, level and plot markers resolve from the same `snapshot_id` as the TG sheet. The fee has no input for now, so a `fee` marker resolves to blank and does not fail this step (BQ24); it is never calculated (AC-OP-10) |
| `build_document` | Building the document | Store the masked DOCX as `proposal.base_stored_file_id`; split it into `sections` (Rule 6); set `status = ready`, `generated_at`, and in the same transaction the RFP status `approval_required` (audited `status_change`) |

   Progress: `background_job.current_step` = step key; `progress = { percent, tasks: [{ key, label, state }] }` with `state` `done`, `working` or `waiting`; percent 0, 20, 40, 60, 80, 100.
5. **Fee-basis clause** (FR-OP-06, AC-OP-06, W §14.4, §14.5). Inserted when the snapshot's `feeClauseRequired` is true, that is when an `assumption` item was kept with Keep (status `kept_with_fee_clause`, FRD 1.1 FR-AM-06/07). A value fixed with a professional figure, a client reply or an engineer entry gets no clause. The clause goes into the `fee_basis_clause` placeholder; `proposal.fee_basis_clause_inserted = true`, which B15 copies to `output_approval`. A template without that placeholder fails `check_figures` when the clause is needed ("This template has no place for the fee-basis clause. Pick another template."). Clause text (ours; no TrafQuest wording is expected, and the engineer can edit it in the proposal, BQ25): "This fee is based on the assumed values listed in the basis of the study, which the client has not confirmed. If they change, the scope and fee may be revised."
6. **Sections.** The rendered DOCX is split at each Heading 1 paragraph. `sections` jsonb: `[{ key, title, blocks: [{ type: 'heading' | 'paragraph' | 'table', text?, rows? }], lastEditId }]`. `key` is the heading slug (with a number suffix if repeated). Stored masked; markers are filled only when read (Rule 8).
7. **Cancel** (AC-OP-04): sets `cancel_requested_at`. The worker checks before each step, deletes any file it wrote, sets the proposal `cancelled` with `sections = null` and the job `cancelled`. The RFP stays `generate_proposal`. Nothing is kept that the screens show. Cancel after `ready` gives 409.

**Edit with AI** (W §15.3 step 5, FR-OP-05, AC-OP-05)

8. **What the reader sees.** On read, markers are replaced by snapshot values; `⟦field:name⟧` by the S08a output field, or "[{label}]" while it is empty (S08b "[Client contact name]"). Unknown placeholders stay empty in the final document if never filled (AC-OP-06); approval requires the required ones (B15).
9. **One edit**, `POST …/edits` with `{ instruction, baseVersion }` (`proposal.lock_version`); instruction 1 to 1,000 characters (`proposal_edit.instruction`):
   1. The proposal must be `ready` and the RFP not `approved` or `closed`.
   2. One `proposal_edit` call: the instruction in a data block, the section keys and titles, and the paragraph blocks of every section **in masked form** (tables are never sent). No tools; JSON schema output `{ sectionKey, paragraphs: string[] }` or `{ refuse: true }`. Gemini never sees a value, so it cannot copy or change one, and no client name leaves the platform.
   3. Code checks the answer: `sectionKey` exists; the set of markers in the new paragraphs equals the set in the old ones (none lost, none invented); every number in the new text (digits, with `.` or `,` inside) also appears in the old text of that section. shortcut: spelled-out numbers are not detected; add a word list if the test set shows the model writing them.
   4. Pass: write `proposal_edit` (`applied`, `edit_no` next, `section_key`, `previous_text` and `new_text` as JSON of the paragraph lists, `llm_call_id`), replace the section's paragraph blocks, set `lastEditId`, increment `lock_version`. Reply "Done. I changed {section}. It is highlighted on the left; use Undo to revert it." (S08c).
   5. Fail, or `refuse`: write `proposal_edit` (`refused`, `refusal_code` `marker_missing`, `marker_added`, `number_added` or `model_refused`), commit, then return 422 `NUMBER_CHANGE_REFUSED` with the S08c text. The proposal is unchanged.
   6. No valid JSON after the B09 retries: 200 with reply "I could not make that change. Try again, or say which section to change." and no edit row.
10. **Undo** (`…/edits/{editId}/undo`): only the latest `applied` edit of its section, and only while the section still holds its `new_text`. Restores `previous_text`, sets the edit `undone` with `undone_by`, `undone_at`, increments `lock_version`. Message "{section} restored." (S08c).
11. **Suggestions**: fixed in code, the design's three: "Add payment terms to the fee", "Make the basis of fee shorter", "Mention a site visit in the scope". Only those whose section exists (fee, basis of fee, scope by key).
12. **Out of date** (FR-OP-08, W §15.5, AC-OP-08). A proposal is out of date when B15 reopens the RFP (new `revision_no`), when rates are published for an unapproved RFP (B18), or when its `snapshot_id` is not the latest snapshot of its revision. `mark_out_of_date` sets `status = out_of_date` and `out_of_date_reason`; `current_state` also checks the snapshot on every read, so a missed call still shows out of date. Edits on an out-of-date proposal give 409. The old proposal, its edits and its files are kept.
13. **Final document** (`final_document`): load the base DOCX, replace the body paragraphs of each edited section with the current paragraphs (first body paragraph's style), fill every marker (Rule 8), store the file. Tables and unedited sections are untouched.

## Data
- **Writes:** `proposal` (`rfp_id`, `revision_no`, `snapshot_id`, `template_version_id`, `background_job_id`, `status`, `sections`, `lock_version`, `generated_at`), `proposal_edit` (all columns), `background_job` (through B06b), `stored_file` (through B06a), `llm_call` (through B09), `audit_entry`.
- **Reads:** `rfp` (`status`, `revision_no`, `lock_version`), `rfp_snapshot` (`payload`), `generated_output` (TG sheet of the snapshot), `output_template`, `template_version` (`placeholders`, `stored_file_id`), the S08a output fields (B15).
- **Migration** `b22_proposal`:

| Change | Type | Null | Default | Notes |
|---|---|---|---|---|
| `proposal.base_stored_file_id` | uuid, FK `stored_file.id` `ON DELETE RESTRICT` | yes | none | Masked base DOCX; never downloaded |
| `proposal.fee_basis_clause_inserted` | boolean | no | `false` | Copied by B15 to `output_approval` |
| `proposal.out_of_date_reason` | text | yes | none | S08.4 banner text |
| `uq_proposal_rfp_id_revision_no_live` | unique, partial `WHERE status IN ('generating','ready')` on `(rfp_id, revision_no)` | | | One live proposal |

  Downgrade: drop the index, then the three columns.
- **Indexes used:** `ix_proposal_rfp_id_revision_no` (current proposal), `uq_proposal_edit_proposal_id_edit_no` (edit order and history), `ix_background_job_rfp_id_kind_created_at` (running job), `uq_background_job_idempotency_key`, `ix_generated_output_rfp_id_revision_no_kind` (TG sheet of the snapshot), `uq_rfp_snapshot_rfp_id_revision_no_snapshot_no` (latest snapshot).
- **Seed:** none.

## API
All under `/api/v1`, signed-in session. A `sections` item in responses is `{ key, title, edited, lastEditId, blocks }` with markers already filled. `blocks` is a list of `{ type: 'heading' | 'paragraph', text }` and `{ type: 'table', rows: string[][] }` (first row is the header): plain text only, which S08b renders as text (agreed with the frontend in G6).

| Method and path | Request | Response | Status |
|---|---|---|---|
| `POST /rfps/{id}/output/proposal` | `{ templateId, baseVersion }` | 202 `{ jobId, proposalId, statusUrl: "/api/v1/rfps/{id}/output/proposal" }` | 202, 404, 409 `WRONG_STATUS`/`VERSION_CONFLICT`, 422 |
| `GET /rfps/{id}/output/proposal` | | `{ status: 'none' \| 'generating' \| 'ready' \| 'failed' \| 'cancelled' \| 'out_of_date', proposalId, templateId, templateName, templateVersion, title, step, percent, tasks: [{ key, label, state }], sections?, lockVersion, unmappedPlaceholders: [{ name, label, filled }], feeBasisClauseInserted, outOfDateReason?, error?: { code, message } }` | 200, 404 |
| `POST /rfps/{id}/output/proposal/cancel` | none | `{ status: 'cancelled', message: "Generation cancelled. Nothing was saved." }` | 200, 404, 409 |
| `GET /rfps/{id}/output/proposal/edits` | | `{ messages: [{ id, author: 'user' \| 'trafquest', text, editId?, at }], suggestions: string[], edits: [{ id, editNo, sectionKey, sectionTitle, status, instruction, by: { id, name }, at, undoneAt }] }` | 200, 404 |
| `POST /rfps/{id}/output/proposal/edits` | `{ instruction, baseVersion }` | `{ reply, editId, changedSection: { key, title } \| null, sections, lockVersion }` | 200, 404, 409, 422 `NUMBER_CHANGE_REFUSED`/`VALIDATION_ERROR` |
| `POST /rfps/{id}/output/proposal/edits/{editId}/undo` | none | `{ message, sections, lockVersion }` | 200, 404, 409, 422 |

- `title`: "Proposal: Traffic Impact Study, {project}" (S08b). `messages` start with the fixed greeting "The proposal is ready. Tell me what to change: tone, length, wording, or a section. I will show the change on the left so you can keep or undo it." and are built from `proposal_edit` rows (instruction, then the reply for its status). No `chat_message` rows: this panel is not the C03 chat.
- 422 `NUMBER_CHANGE_REFUSED` `details`: `[{ editId, refusalCode }]`.
- No pagination: tens of edits per proposal at most.

| Frontend | Match |
|---|---|
| S08b | Matches `{ status, step, tasks, templateId, sections? }` and adds fields. Task `state` values are lowercase `done`, `working`, `waiting`; `POST` returns 202 `{ jobId, proposalId, statusUrl }`. Status `none` before the first generation |
| S08c | Matches. Edits send `baseVersion` = `proposal.lockVersion` from the GET (not `rfp.lock_version`). `GET …/edits` returns `{ messages, suggestions, edits }` |
| S08a | Reads `unmappedPlaceholders` through B15's output payload; approval refusals stay B15's |

## Background jobs
- **`proposal_generation`** (B06b runner). Trigger: `POST /rfps/{id}/output/proposal`. Idempotency key `proposal_generation:{proposalId}`.
- Steps and progress as in Rule 4. Each step saves its result before the next; a retry starts at the failed step (`stage_checkpoint` holds the base file key and the masked sections).
- Retries: `max_attempts = 3`, waits 10 s, 30 s, 90 s, for storage and database errors. A template that docxtpl cannot render, or a failed `check_figures`, fails at once with no retry.
- Failure: job `failed` with `error_code` (`TEMPLATE_RENDER_FAILED`, `FEE_CLAUSE_PLACE_MISSING`, `STORAGE_ERROR`), proposal `failed`, no file kept, and the RFP stays `generate_proposal`. There is no `generation_failed` status (FRD 1.1): Output shows the error with Retry, which generates again (S08b "Try again").
- Cancel: Rule 7.

## Errors
| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `TemplateRequiredError` | 422 | `VALIDATION_ERROR` | "Select a template to unlock Generate proposal." |
| `TemplateNotPublishedError` | 422 | `VALIDATION_ERROR` | "Pick a published proposal template." |
| `ProposalWrongStatusError` | 409 | `WRONG_STATUS` | "The proposal can be generated once the TG sheet is ready." · "The proposal is approved. Reopen the review to change it." · "The proposal has already been generated." (cancel) · "This proposal is out of date. Generate it again." |
| `NumberChangeRefusedError` | 422 | `NUMBER_CHANGE_REFUSED` | "I cannot change trip numbers or the study level here: they come from the approved TG sheet. Reopen the review to change them." (S08c) |
| `InstructionError` | 422 | `VALIDATION_ERROR` | "Write what to change, in up to 1,000 characters." |
| `UndoNotLatestError` | 422 | `VALIDATION_ERROR` | "Undo the later change to {section} first." |
| shared `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this proposal. The newer version is shown." |
| shared `NotFoundError` | 404 | `NOT_FOUND` | "Proposal not found." |

Job failure texts in `error.message`: "The proposal could not be built from this template. Try again, or pick another template." and the `FEE_CLAUSE_PLACE_MISSING` text in Rule 5.

## Security and audit
- Session required. The RFP comes from the path; the proposal, edits and files are always loaded through `rfp_id`, so one RFP's proposal never leaks to another.
- Prompt safety (W §18.2): the instruction is user data inside a data block; the model gets masked template prose only, no tools, and only schema-valid JSON is used. Code, not the model, decides whether an edit is kept.
- The masked base DOCX is never downloadable. Downloads after approval go through B15.
- `audit_entry` for: generation started (user, template version), ready or failed (system), cancelled (user), each edit applied or refused (user, section, refusal code), each undo (user). The fee never appears in B22 (AC-OP-10).
- Never logged: instructions, section text, marker values, model output.

## Scale and performance
- One proposal per revision, 5 to 15 sections, DOCX under 1 MB; a few edits per RFP. About 10 edits cost under $0.05 (W §18.3 budget).
- Targets: generation p95 under 30 s (S08b says "about a minute"); edit p95 under 10 s, bounded by the B09 timeout; undo and reads under 300 ms.
- Queries: current proposal by `ix_proposal_rfp_id_revision_no`; edits by `uq_proposal_edit_proposal_id_edit_no`; running job by `ix_background_job_rfp_id_kind_created_at`.

## Observability
- Log events: `proposal.generation.started` (`rfp_id`, `proposal_id`, `template_version_id`, `job_id`), `proposal.generation.step` (`step`, `duration_ms`), `proposal.generation.finished` (`outcome`, `fee_clause`), `proposal.edit` (`proposal_id`, `edit_id`, `status`, `refusal_code`, `section_key`, `llm_call_id`), `proposal.undo` (`edit_id`).
- Metrics: `proposal_generation_seconds`, `proposal_generations_total{outcome}`, `proposal_edits_total{status,refusal_code}`, `proposal_edit_seconds`.
- The request ID that started the job is stored in `background_job.request_id` and logged by the worker with the job ID.

## Tests
- **Unit:** marker rendering for flat and list fields; section split at Heading 1; marker set compare; number check (a new "500" refused, an unchanged "486" kept, a marker moved inside the section kept); fee-clause condition (a kept assumption gives the clause; a professional figure, a client reply or an engineer entry does not); marker fill with "[Client contact name]"; suggestion filter.
- **Integration (PostgreSQL, fake `InferenceClient`, fake `Storage`):**
  - Generation walks the five steps with the percent and task states, stores the base file and masked sections, sets the RFP `approval_required`, and the `ready` GET shows filled values.
  - Cancel before `build_document` → proposal `cancelled`, no file, no sections, RFP still `generate_proposal`.
  - A template with a broken tag → `failed`, `TEMPLATE_RENDER_FAILED`, no retry, RFP still `generate_proposal`.
  - An edit that drops a marker, adds a marker or adds a number → 422, a `refused` row committed, sections unchanged.
  - Undo restores the text; undo of an older edit of the same section → 422.
  - B15 reopen → `out_of_date`; a stale snapshot is reported out of date without the call.
  - `final_document` writes edited paragraphs and filled markers; tables unchanged.
  - Downgrade of the migration.
- **Acceptance:**

| AC | Test |
|---|---|
| AC-OP-03 | `test_ac_op_03_generate_needs_published_template`: no `templateId` → 422; a retired or non-proposal template → 422 |
| AC-OP-04 | `test_ac_op_04_progress_and_cancel`: tasks advance to 100 percent; cancel leaves nothing shown |
| AC-OP-05 | `test_ac_op_05_edit_undo_and_refusal`: an edit is marked `edited` with Undo; "change the AM trips to 500" is refused with the reopen pointer |
| AC-OP-06 | `test_ac_op_06_unmapped_left_empty_and_fee_clause`: an unmapped placeholder shows "[label]" and is empty in the final file; a kept assumption always gives the clause |
| AC-OP-08 | `test_ac_op_08_reopen_marks_proposal_out_of_date`: after reopen the old proposal is `out_of_date` and kept |
| AC-OP-10 | `test_ac_op_10_proposal_actions_audited_no_fee`: every action has an audit row with the user; no code path writes a fee |

- **Fixtures (built by code, invented):** a DOCX template with headings "1. Scope", "2. Fee", "3. Basis of fee", "4. Client contact", a `plots` loop, `{% if %}` scope blocks, `{{ fee_basis_clause }}` and an unmapped `{{ client_contact_name }}`; a snapshot for "Example Harbour", plot "0000000", with one kept assumption; recorded model answers (good edit, dropped marker, new number, refuse, invalid JSON).

## Out of scope
- Snapshot, TG sheet, cover email, output fields, approval, downloads and reopen: B15.
- Template upload, placeholder mapping and the fields list: B20.
- The C03 chat (B17a); hiding the chat button while this panel is open is frontend only.
- Free editing of the proposal by hand (not in the design). AI-written proposal text from scratch (W §15.3 builds from the template).

## Done
- [ ] README §7 checklist
- [ ] `docxtpl` pinned (B20 adds it first)
- [ ] `PROPOSAL_EDIT_TIMEOUT_SECONDS` and `PROPOSAL_MAX_INSTRUCTION_CHARS` in `config.py` and `.env.example`
- [ ] B15 calls `current_state`, `mark_out_of_date` and `final_document`; B18 calls `mark_out_of_date`
- [ ] Reply and refusal texts match S08b and S08c word for word
- [ ] S08b and S08c API sections updated with the differences in the table above, in the same PR
