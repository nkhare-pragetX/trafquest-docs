# B14 Missing information, email drafts, client reply

**Branch:** `feature/be-b14-missing-info-emails` · **Depends on:** B13a · **Status:** see [README](README.md) §2

## Goal
Turn missing information into blocking "Missing" flags that the engineer resolves with Fix, while the run completes with a provisional result, and skipped or corrupted documents into blocking "Document skipped" and "Document corrupted" flags. Draft one clarification email per revision from the template, naming every missing value and assumption, keep the engineer's edits, apply a pasted client reply as a change through the B13b service, and record the no-reply action. Nothing is ever sent.

## FRD IDs and workflow sections
- FR-AM-01 to FR-AM-07 (AC-AM-01 to AC-AM-07)
- FRD 1.1 FR-QR-03, AC-QR-03 (the four missing information cases are flags; the run completes, provisional result), FR-QR-04 (the no-reply choice), FRD 1.1 FR-JD-05, FR-JD-06 (no default manual flag texts)
- FRD 1.1 FR-AM-01 (one clarification email naming every missing value and assumption; no needs-input email, BQ22), FR-AM-06/07 (no-reply actions: Keep with reason and clause, Fix with a professional figure and no clause, Close; BQ6, BQ23)
- FRD 1.1 FR-IN-06 (AC-IN-06: skipped and corrupted documents are flags), CR-01, CR-02 (files not read are listed with the reason, never skipped silently)
- W §8.4, §14.4, §14.5, §2 (decision 8: a missing value stays empty; decision 10: no emails)
- README §5: FQ9 (governs this session, resolved by FRD 1.1), FQ14, BQ2, BQ6, BQ22, BQ23, W12

## Depends on
| Session | Uses |
|---|---|
| B13a | Flag engine (builders plug in), payload, `fieldId`, keep rules |
| B13b, B06b | `review_change.apply` for Fix, reply and professional figure; `pipeline.start_recalculation` (B06b) |
| B12a, B12b | The missing information signals: `review_item` kind `missing_input` with `reason`, `resumes_at_step`, `field_key`, line or development |
| B07, B08 | `source_document.read_state='not_read'` and `not_read_reason` |
| B06a, B06b | Adding a document on the development page after a calculation reads it and re-runs the calculation (BQ2) |
| B06a | Storing a pasted reply as a `source_document` (`kind='pasted_reply'`) |
| B09 | `InferenceClient` for matching a reply to open items |
| B21a | `POST /rfps/{id}/close` (Close as not quotable, reason required) |

## Inputs and outputs
- **In:** missing information signals, skipped and corrupted documents, assumed values, template versions, the engineer's edits and pasted replies.
- **Out:** missing, document and assumption items in `review_item`; `email_draft` rows; the payload part `assumption` and the flag texts; corrections through B13b. (`result.provisional` and `result.leftOut` are B13a's.)
- **Service functions other sessions call:** `fee_clause.required(rfp_id, revision_no) -> bool` (B15 approval, B22 proposal); `emails.refresh(rfp_id)` (called by `flags.rebuild`).

## Rules

**1. Missing information is a blocking flag** (FRD 1.1 FR-QR-03, AC-QR-03, W §8.4)
1. The run never stops. Only these reasons exist: `no_gfa_or_units`, `bua_without_parking`, `marina_without_berths`, `dubai_hotel_rooms_only` (FRD 1.1 FR-QR-03), `no_default_manual` (FRD 1.1 FR-JD-05, also used for no emirate found, BQ16). `missing_value` is any other required input B12b cannot fill and the rule book has no ratio for.
2. Each gap is one `review_item` (`kind='missing_input'`). In the payload it is `kind: 'missing'`, `blocking: true`, `canKeep: false`, first in the order (B13a rules 4 and 7). Keep is not offered: there is no assumed value to keep.
3. The affected line is left out of the totals; the totals and the level of the remaining lines are shown and marked provisional (`result.provisional`, `result.leftOut`, B13a rule 5). The RFP status is `flags_to_review`. Exception: a `no_default_manual` development has no trips and no level until the flag is resolved.
4. Texts (S06c): title "Missing: {item}"; detail "Not found in any of the documents. This use is left out of the totals until you give a value with Fix." Value: kind `none`, `short` "not found in any document", `text` "None of the documents states {item}, and the rule book has no ratio to derive one. Give the value with Fix, or ask the client."
5. `no_default_manual`: title "No default manual: {emirate}", or "Emirate of the plot not found" when no emirate was found (BQ16); detail "No trips are calculated for this development until you correct the emirate with Fix, onboard the emirate in Admin, or close the RFP as not quotable." (S06c, FRD 1.1 FR-JD-06; ours).

**2. Fix resolves a missing item** through `POST /rfps/{id}/corrections` (B13b) with the item's `fixField` and a required note. The flag closes as Fixed and the RFP recalculates from the owning step:

| How | Request | `review_item` result | Effect |
|---|---|---|---|
| Engineer entry (default; for example a figure read from a drawing, FR-WS-02) | `basis` absent or `"engineer_entry"` | `resolved`, `resolution='engineer_entry'` | `driven_by='engineer_override'`; no clause |
| Professional figure (no reply from the client) | `basis: "professional_figure"`, note = reason | `resolved`, `resolution='professional_figure'` | `driven_by='professional_figure'`; recorded with the reason; **no clause** (FRD 1.1 FR-AM-06/07, BQ23) |
| Correct the emirate (`no_default_manual`) | `fieldId: rfp:emirate` | `resolved`, `resolution='emirate_corrected'` | recalculate from Step 1 |
| Close as not quotable | B21a `POST /close`, from the development page, reason required | `closed`, `resolution='closed_not_quotable'` | status `closed` |
| Onboard the emirate in Admin (`no_default_manual`) | B19 go-live recalculates every RFP flagged `no_default_manual` for that emirate from Step 1; the flag is then `cleared` | | Step 1 |

This session adds the optional `basis` field to the B13b request schema. `how`: "{item} set to {value} as a professional figure." or "{item} set to {value} from your entry."
Recalculation runs from the item's `resumes_at_step` (the lowest across the items resolved). When no `missing_input` item is left open, the result is no longer provisional. The status stays `flags_to_review`.

**3. No-reply actions** (FRD 1.1 FR-AM-06/07, AC-AM-07): Keep the assumption (rule 7: reason required, fee-basis clause added), Fix with a professional figure and a reason (rule 2: no clause), or Close as not quotable from the development page (B21a, reason required). Each is audited with the user and reason. A flag left open keeps the RFP at `flags_to_review`. There is no "keep waiting" and no reminder (BQ6).

**4. Skipped and corrupted documents** (FRD 1.1 FR-IN-06, CR-01, CR-02). The builder raises one flag per `source_document` with `read_state='not_read'` (subject `review_item.source_document_id`, B13a migration): reason `corrupted_document` when `not_read_reason = 'corrupt'`, else `skipped_document`. Duplicates raise no flag. Blocking: like every flag it keeps Proceed locked until resolved. It is resolved by adding a readable copy on the development page (the copy is read, the calculation re-runs, and the flag closes, B13a rule 5) or by Keep, which means "continue without it" and is audited with the user (CR-01). `low_confidence_page` uses the same builder, one flag per document naming the pages; its values are not used until the engineer resolves it (FRD 1.1 FR-IN-03).

| `not_read_reason` | Title | Detail | Value `none.short` / `none.text` |
|---|---|---|---|
| `password_protected`, `protected_workbook` | "Document skipped: {file}" | "Password protected. Add an unlocked copy on the development page, or Keep to continue without it." (S06c) | "skipped: password protected" / "The file is password protected, so it was not read. Attach an unlocked copy if it holds figures the RFP needs." (S06c) |
| `unsupported_type` | "Document skipped: {file}" | "Not an accepted file type. Add a PDF, DOCX or XLSX copy on the development page, or Keep to continue without it." (S06c, ours) | "skipped: not an accepted file type" / "This file type is not read. Attach a PDF, DOCX or XLSX copy if it holds figures the RFP needs." (ours) |
| `corrupt` | "Document corrupted: {file} (in {zip})", or without "(in …)" when not from a ZIP | "The file could not be opened. Add a readable copy on the development page, or Keep to continue without it." (S06c) | "corrupted: could not be opened" / "This file in {zip} could not be opened. Attach a readable copy if it holds figures the RFP needs." (S06c) |
| `hidden_sheet` | "Hidden sheet not read: {file}, {sheet}" (ours) | "The workbook has a hidden sheet. Unhide it and add the file again, or Keep to continue without it." (ours) | "skipped: hidden sheet" |
| `no_table` | "No table found: {file}" (ours) | "The workbook was opened but holds no table to read. Keep to continue without it." (ours) | "no table found" |
| `low_confidence_page` | "Pages not read reliably: {file}" (ours) | "OCR confidence is below the threshold on pages {list}. Values from them are flagged one by one." (ours) | "low page confidence" |
| `duplicate` | no flag: the same file was already read once (W §7.1) | | |

A readable copy added on S03 after a calculation is read and the calculation re-runs by itself (FRD 1.1 BQ2); the flag on the old file closes then.

**5. Assumptions and the clarification email** (W §14.5, FR-AM-01 to FR-AM-03)
1. Every quantity with `quantity_basis='assumed'` (Plan B) gets one `review_item` `kind='assumption'`, `reason='assumed_value'`, `field_value_id` set. It sits beside its `plan_b_assumption` flag; the flag is reviewed in the list, the assumption is confirmed with the client.
2. One clarification draft per revision: `email_draft` `kind='clarification'`, `review_item_id` NULL, from the current published `clarification_email` template version. It names every open missing value (what is missing and why it is needed) and every open assumption with the value used and why (FRD 1.1 FR-AM-01, AC-AM-01, BQ22). There is no other email kind here.
3. Rendering is code only (placeholders filled from data). No AI writes the email.
4. On every `emails.refresh`: the draft's input is hashed (`built_from_sha256`). If it changed and `is_edited=false`, the draft is rebuilt. If it changed and `is_edited=true`, the text is kept, `is_outdated=true`, `outdated_reason` "The assumptions changed after you edited this draft." Redraft is the only way to replace edited text (FR-AM-03).
5. With no open assumption and no open missing item, `assumption` is null and the draft stays as history.
6. The payload block (S06c): `{ id, text, items, email: { subject, body, outOfDate } }`. `id` is the first open assumption item, else the first open missing item; `text` lists all open items ("Retail GFA at 5 percent of tower GFA"); `items` is `[{ id, valueId, kind, text, state }]` with `kind` `assumption` or `missing`. Any item ID works in the `/assumptions/{assumptionId}/…` paths: `email` and `redraft` act on the shared draft, `reply` on all open items of the block, `keep` on its open assumption items only (a missing value cannot be kept). **Open: reported** (S06c draws one assumption).

**6. Client reply** (FR-AM-04, W §14.4)
1. The pasted text is stored as a `source_document` (`kind='pasted_reply'`, `format='other'`) with one `document_page`, so a matched value has a source with a quote.
2. One `InferenceClient` call matches the text to the open items. The reply text is data: no tools, JSON only, `[{ itemId, value, quote }]` (W §18.2).
3. Code checks each match: `itemId` is open on this RFP, `quote` is found in the reply, and the number in `value` appears in the quote (digits exact, B10b matcher). Failed matches are dropped.
4. Each kept match is applied through `review_change.apply` with `channel='client_reply'`; the value is `stated` from the reply document. An assumption whose value is confirmed becomes `confirmed_by_client`; one with a different value becomes `replaced`; a missing item becomes `resolved` with `resolution='client_reply'`. Recalculation runs from the owning step.
5. The response message names the change: "Reply applied as a quantity change. Recalculated from Step {n}." (S06c).
6. No match → 422, nothing changes, the text is kept on screen.

**7. Keep the assumption** (FRD 1.1 FR-AM-06/07): keep on the assumption block needs a `reason`, sets all its open assumption items to `kept_with_fee_clause` with the reason, and requires the fee-basis clause. With no open assumption item → 422. Message: "Assumption kept. The fee-basis clause will be added to the proposal." (S06c)

**8. Fee-basis clause** (FR-OP-06): `fee_clause.required` is true only when an assumption of the current revision was kept with Keep (status `kept_with_fee_clause`) (FRD 1.1 FR-AM-06, AC-AM-06). A professional figure given with Fix does not set it. An assumption still open at Proceed cannot happen: Proceed is refused while any flag is open (B13a rule 8).

**9. Never send** (FR-AM-06): no mail library, no SMTP setting, no `mailto` generation. A test asserts no such dependency or setting exists.

## Data
**Reads:** `review_item`, `field_value`, `land_use_line`, `source_document`, `document_page`, `output_template`, `template_version`, `app_user`.
**Writes:** `review_item` (kinds `missing_input`, `assumption`; `skipped_document` and `corrupted_document` flags; `status`, `resolution_note` with the keep reason), `email_draft`, `source_document` and `document_page` (pasted reply), `rfp.lock_version`, `audit_entry`; corrections through B13b.

**Migration `b14_email_draft_fingerprint`:**
| Change | Detail |
|---|---|
| `email_draft.built_from_sha256` | `char(64) NULL`: hash of the assumption or missing list the draft was built from |

Downgrade: drop the column. One draft per kind per revision is already unique (`uq_email_draft_rfp_id_revision_no_kind_review_item_id`, NULLS NOT DISTINCT).

**Seed (data migration):** `output_template` `clarification_email` with `template_version` v1 `published`, `placeholder_check='passed'`, invented wording in the C04 shape. No needs-input template (FRD 1.1 FR-AM-01):
- Subject: "{rfp_name} ({reference}): please confirm {count_text} value{plural}"
- Body: "Dear client," / one paragraph saying the documents do not state these values / `{missing_list}` with lines "{i}. {label}: not found in the documents. We need it because {reason}." / `{assumption_list}` with lines "{i}. {label}: {value}. Assumed at {assumption} ({rung}), because {reason}." / a request to confirm or send the correct figures / "Without a reply, the study uses the assumption and the proposal states it in the basis of fee." / "Kind regards," / `{user_email}`.
B15 seeds the TG sheet and cover email templates. TrafQuest's own wording replaces these in Admin (B20).

## API
| Method and path | Request | Response | Codes | Frontend |
|---|---|---|---|---|
| `PUT /rfps/{id}/assumptions/{assumptionId}/email` | `{ subject, body, baseVersion }` | `{ assumption, version }` | 200, 404, 409 `VERSION_CONFLICT`, 422 | S06c: match; the screen must take `version` as its next `baseVersion` |
| `POST /rfps/{id}/assumptions/{assumptionId}/redraft` | `{ baseVersion }` | `{ assumption, version }` | 200, 404, 409 | S06c: adds `baseVersion` |
| `POST /rfps/{id}/assumptions/{assumptionId}/reply` | `{ text, baseVersion }` | B13b change response plus `message` | 200, 202, 404, 409, 422 | S06c: match |
| `POST /rfps/{id}/assumptions/{assumptionId}/keep` | `{ reason, baseVersion }` | `{ review, nextFlagId, message }` | 200, 404, 409, 422 | S06c: match |
| `POST /rfps/{id}/replies` | `{ text, baseVersion }` | B13b change response plus `message` | as reply | **gap** (FQ9) |
| `POST /rfps/{id}/corrections` | B13b, plus optional `basis` | B13b | B13b | C03b, S06b: optional field, no change needed |

`/replies` matches against every open missing and assumption item. A file sent with a reply is added through `POST /rfps/{id}/documents` (S03); after a calculation it is read and the calculation re-runs by itself (BQ2). The email save is idempotent (same text → no new version). No lists, no pagination.

## Background jobs
None of its own. The reply match is one AI call inside the request (timeout 30 s, B09 retries); the recalculation after it is the B13b job.

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This assumption does not exist on this RFP." |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this RFP. It has been reloaded." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Paste the client reply first." (S06c) / "No value for the open items was found in the reply. Give the value with Fix instead." / "Give a reason to keep the assumption." (S06c) / "There is no assumption to keep. Give the missing values with Fix." (ours) |

## Security and audit
- Signed-in session; item IDs must belong to the RFP. The reply text never reaches a prompt as an instruction (W §18.2) and the matched values are checked in code.
- Audited: draft edits (`update`, `email_draft`), redraft, each matched reply value (`driven_by='client_reply'`), keep with fee clause and its reason, professional figure with its reason (AC-AM-07), close with its reason, keep on a skipped or corrupted document.
- Never logged: email subject and body, reply text, values.

## Scale and performance
- One or two drafts per RFP; reply text up to 20,000 characters (422 above). Draft render under 50 ms; reply match under 10 s.
- Queries: open items by `ix_review_item_rfp_id_revision_no_kind_status`; draft by `uq_email_draft_rfp_id_revision_no_kind_review_item_id`; published template by `template_version (output_template_id, status)`.

## Observability
- Logs: `email.drafted`, `email.outdated`, `email.redrafted` (rfp_id, kind, revision_no), `reply.matched` (rfp_id, items_open, items_matched, llm_call_id), `missing.resolved` (rfp_id, resolution).
- Metrics: `reply_match_rate`, `email_outdated_total`, `missing_inputs_open`, `professional_figures_total`.

## Tests
**Unit:** each missing reason → title and detail; document reason table (`corrupt` → `corrupted_document`, others → `skipped_document`, `duplicate` → no flag); draft render with one and several assumptions and with missing values; fingerprint change with and without edits; match checks drop a quote not in the reply and a changed digit; `fee_clause.required` cases (true only after Keep on an assumption; false after a professional figure, a client reply or an engineer entry).
**Integration:** missing seat count → run completes, status `flags_to_review`, line in `leftOut`, `provisional` true, missing flag blocking and first; Fix with default basis → engineer entry, flag Fixed, recalculation from `resumes_at_step`, `provisional` false; Fix with `professional_figure` → recorded with the reason, `fee_clause.required` false; keep on missing → 422; keep assumption without a reason → 422; Ajman → no totals for that development; edit then assumption change → `outOfDate`, text kept; redraft replaces it; reply with a fake `InferenceClient` answer applies through B13b; `password_protected` file → blocking `skipped_document` flag, keep audited with the user; corrupt file → `corrupted_document`; adding a readable copy closes the flag.

**Acceptance:**
| AC | Test |
|---|---|
| AC-AM-01 | `test_ac_am_01_draft_lists_every_assumption_with_template_version` |
| AC-AM-02 | `test_ac_am_02_subject_and_body_editable_and_returned` |
| AC-AM-03 | `test_ac_am_03_outdated_notice_keeps_edits_until_redraft` |
| AC-AM-04 | `test_ac_am_04_reply_matched_with_reply_as_source_and_recalculated` |
| AC-AM-05 | `test_ac_am_05_keep_gives_clause_professional_figure_recorded_open_flag_keeps_status` |
| AC-AM-06 | `test_ac_am_06_no_mail_service_exists` |
| AC-AM-07 | `test_ac_am_07_no_reply_actions_recorded_with_user_and_reason` |
| AC-QR-03 | `test_ac_qr_03_four_missing_flags_run_completes_provisional` |

**Fixtures:** invented RFP with a beach club F and B line and no seat count; an Ajman plot (no default manual); a password-protected PDF and a corrupt PDF in "Example_Pack.zip"; recorded model answer for an invented reply "The retail GFA is 3,100 sqm."

## Out of scope
Raising the missing information signals (B12a, B12b). The provisional mark and `leftOut` in the payload (B13a). The B13b service and recalculation. Close (B21a). Onboarding an emirate and recalculating its flagged RFPs (B19). Reading an added document and re-running (B06a, B06b). Cover email (B15). Editing templates (B20).

## As built (G7, 21 December 2026)
- Modules:
  - `app/services/review/assumptions.py`: assumption items, the missing wording, the payload block, Keep and `fee_clause_required(db, rfp_id, revision_no)`.
  - `app/services/review/emails.py`: render, refresh, save and redraft.
  - `app/services/review/reply.py`: the prompt `reply@1`, the match checks and the apply step.
  - `app/services/review/clarification.py`: registers the B13a hooks (after rebuild, flag value, assumption block). The API routes and the worker's stage list import it.
- After every rebuild, `assumptions.sync`:
  - gives each assumed, included quantity one `assumption` item (`assumed_value`);
  - moves a live item, open or kept, to the line's new value when a recalculation assumes the line again;
  - marks an item `replaced` when its line is no longer assumed.
  The missing flags get "Missing: {line} {measure}" and the S06c detail. `no_default_manual` keeps its own wording.
- The assumption block lists the open items only: assumptions first, then missing values, in line order. Items have `state: "open"`. `valueId` is the assumed value, or the item ID for a missing value.
- The email is rendered by code from the published template (migration 0015, invented wording):
  - Numbering runs across both lists: missing values first, then assumptions. Each line comes from the line wording, the Plan B explanation and the ladder rung.
  - `{rfp_name}` is the project name, else the development name. `{user_email}` is the RFP creator's email on refresh, and the engineer's on redraft.
  - The fingerprint is a SHA-256 of the open items (kind, ID, label, value, how assumed, rung).
- The email PUT is idempotent: the same subject and body add no version. Empty fields → 422 naming `subject` or `body`. Its audit entry holds no text.
- Reply:
  - The model sees only the open line quantities, assumed or missing. `no_default_manual` cannot be answered by a reply.
  - No lock is held during the AI call. The B13b service checks the version again when it applies the values.
  - All matches go through the new `review_change.apply_all`: one version check, one recalculation from the earliest step. A reply that only replaces an assumed quantity therefore runs from Step 6, not Step 4.
  - The value's source is the `pasted_reply` document, page 1, with the quote (`client_stated`, chosen). Then the assumption is `confirmed_by_client` (same number) or `replaced`.
- Every closed missing item logs `missing.resolved`. A professional figure adds to `professional_figures_total`.
- `result.provisional` is true when any development leaves a line out, not only the governing one (found by AC-QR-03 on five plots).
- The 4 to 7 document texts were built in B13a (`texts.DOCUMENT_TEXTS`). B14 adds their C02 `none` value (`short`, `text`).
- Docs differ: rule 2 says a default Fix sets `driven_by='engineer_override'`, while B13b rule 1 says `chat_correction` for Fix. The B13b behaviour is kept; please confirm.
- Tests: `tests/unit/test_missing_info_unit.py`, `tests/integration/test_missing_info.py`, `tests/acceptance/test_ac_missing_info.py`, and the fixture `build_reply_rfp` (an office assumed from a 20,000 sqm permissible GFA and a marina with no berths). The B13a Example Tower supplies the skipped and corrupted documents.

## Done
- [x] README §7 checklist
- [x] The four missing cases and `no_default_manual` covered by tests; the run completes and the result is provisional
- [x] No mail dependency or setting (test)
- [x] README §2 updated: B14 seeds the clarification email template (no needs-input template)
