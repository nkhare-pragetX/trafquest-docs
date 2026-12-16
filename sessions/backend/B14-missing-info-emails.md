# B14 Missing information, email drafts, client reply

**Branch:** `feature/be-b14-missing-info-emails` · **Depends on:** B13a · **Status:** see [README](README.md) §2

## Goal
Turn the rule book's early stops into blocking "Missing" flags that the engineer resolves with Fix, and files that could not be read into "Document skipped" flags. Draft the clarification email (and the needs-input email the FRD keeps) from templates, keep the engineer's edits, and apply a pasted client reply as a change through the B13b service. Nothing is ever sent.

## FRD IDs and workflow sections
- FR-AM-01 to FR-AM-07 (AC-AM-01 to AC-AM-07)
- FR-QR-03, FR-QR-04 (the four stops; the no-reply choice), FR-JD-05, FR-JD-06 (emirate with no default manual)
- CR-01, CR-02 (files not read are listed with the reason, never skipped silently)
- W §8.4, §14.4, §14.5, §2 (decision 8: a missing value stays empty; decision 10: no emails)
- README §5: FQ9 (governs this session), FQ14, BQ2, BQ6, W12

## Depends on
| Session | Uses |
|---|---|
| B13a | Flag engine (builders plug in), payload, `fieldId`, keep rules |
| B13b, B06b | `review_change.apply` for Fix, reply and professional figure; `pipeline.start_recalculation` (B06b) |
| B12a, B12b | The stop signals: `review_item` kind `missing_input` with `reason`, `resumes_at_step`, `field_key`, line or development |
| B07, B08 | `source_document.read_state='not_read'` and `not_read_reason` |
| B06a | Storing a pasted reply as a `source_document` (`kind='pasted_reply'`) |
| B09 | `InferenceClient` for matching a reply to open items |
| B21a | `PATCH /rfps/{id}` `remindOn` (keep waiting, BQ6) and `POST /rfps/{id}/close` |

## Inputs and outputs
- **In:** stop signals, unread documents, assumed values, template versions, the engineer's edits and pasted replies.
- **Out:** missing, unread-file and assumption items in `review_item`; `email_draft` rows; the payload parts `assumption`, `needsInputEmail` and `result.provisional`; corrections through B13b.
- **Service functions other sessions call:** `fee_clause.required(rfp_id, revision_no) -> bool` (B15 approval, B22 proposal); `emails.refresh(rfp_id)` (called by `flags.rebuild`).

## Rules

**1. Missing information is a blocking flag** (FQ9, FR-QR-03, W §8.4)
1. Only these stops exist: `no_gfa_or_units`, `bua_without_parking`, `marina_without_berths`, `dubai_hotel_rooms_only`, `no_default_manual` (FR-QR-03, FR-JD-05). `missing_value` is any other required input B12b cannot fill and the rule book has no ratio for.
2. Each gap is one `review_item` (`kind='missing_input'`). In the payload it is `kind: 'missing'`, `blocking: true`, first in the order (B13a rule 4).
3. The affected development has no totals: `result.totals = null`, `result.governing = null`. The RFP status is `needs_input` (stage `flags_to_review`, FQ8). No partial or "provisional" total is calculated; `result.provisional` is always `null` (FQ9).
4. Texts (S06c): title "Missing: {item}"; detail "Not found in any of the documents. No totals are shown until you give a value with Fix." The design's second sentence ("This use is left out of the totals …") is used only if the product owner picks the provisional mode (FQ9). Value: kind `none`, `short` "not found in any document", `text` "None of the documents states {item}, and the rule book has no ratio to derive one. Give the value with Fix, or ask the client."
5. `no_default_manual`: title "Missing: manual for {emirate}"; detail "{emirate} has no default manual. Correct the emirate, use another manual with a reason, add the emirate in Admin, or close the RFP as not quotable." (W §14.4, FR-JD-06; ours).

**2. Fix resolves a missing item** through `POST /rfps/{id}/corrections` (B13b) with the item's `fixField` and a required note:

| How | Request | `review_item` result | Effect |
|---|---|---|---|
| Professional figure (default) | `basis` absent or `"professional_figure"` | `resolved`, `resolution='professional_figure'` | `driven_by='professional_figure'`; fee-basis clause required (FR-AM-05) |
| Engineer entry (figure read from a drawing, FR-WS-02) | `basis: "engineer_entry"` | `resolved`, `resolution='engineer_entry'` | `driven_by='engineer_override'`; no clause |
| Correct the emirate | `fieldId: rfp:emirate` | `resolved`, `resolution='emirate_corrected'` | recalculate from Step 1 |
| Use another manual | `fieldId: rfp:manual`, note = reason | `resolved`, `resolution='manual_forced'` | `rfp.manual_forced_reason`; Step 1 |
| Close as not quotable | B21a `POST /close` | `closed`, `resolution='closed_not_quotable'` | status `closed` |
| Add the emirate in Admin | B19 go-live marks the RFP with a `recalc` item; the recalculation from Step 1 then sets the missing item `cleared` | | Step 1 |

Professional figure is the default because a figure the client has not stated must protect the fee (W §14.4). This session adds the optional `basis` field to the B13b request schema. `how`: "{item} set to {value} as a professional figure. The fee-basis clause will be added to the proposal." or "{item} set to {value} from your entry."
When the last open missing item of a development is resolved, recalculation runs from that item's `resumes_at_step` (the lowest across the items resolved), and the status moves to `awaiting_review` (W §14.1).

**3. Keep waiting and close** (FR-AM-05, FR-AM-07): keep waiting sets `rfp.remind_on` through `PATCH /rfps/{id}` (B21a, BQ6); the status stays `needs_input`. Close needs a reason (B21a). Each is audited with the user.

**4. Files not read** (CR-01, CR-02, FQ10). The builder raises one `unread_file` flag per `source_document` with `read_state='not_read'` (subject `review_item.source_document_id`, B13a migration). Not blocking. Keep means "continue without it" and is audited (CR-01). `low_confidence_page` uses the same builder, one flag per document listing the pages.

| `not_read_reason` | Title | Detail | Value `none.short` / `none.text` |
|---|---|---|---|
| `password_protected`, `protected_workbook` | "Document skipped: {file}" | "Password protected. Add an unlocked copy on the development page, or Keep to continue without it." (S06c) | "skipped: password protected" / "The file is password protected, so it was not read. Attach an unlocked copy if it holds figures the RFP needs." (S06c) |
| `dwg`, `unsupported_type` | "Document skipped: {file}" | "Not an accepted file type. Add a PDF export on the development page, or Keep to continue without it." (S06c) | "skipped: not an accepted file type" / "This file type is not read. Attach a PDF export if it holds figures the RFP needs." (ours) |
| `corrupt` | "Document corrupted: {file} (in {zip})", or without "(in …)" when not from a ZIP | "The file could not be opened. Add a readable copy on the development page, or Keep to continue without it." (S06c) | "corrupted: could not be opened" / "This file in {zip} could not be opened. Attach a readable copy if it holds figures the RFP needs." (S06c) |
| `hidden_sheet` | "Hidden sheet not read: {file}, {sheet}" (ours) | "The workbook has a hidden sheet. Unhide it and add the file again, or Keep to continue without it." (ours) | "skipped: hidden sheet" |
| `no_table` | "No table found: {file}" (ours) | "The workbook was opened but holds no table to read. Keep to continue without it." (ours) | "no table found" |
| `low_confidence_page` | "Pages not read reliably: {file}" (ours) | "OCR confidence is below the threshold on pages {list}. Values from them are flagged one by one." (ours) | "low page confidence" |
| `duplicate` | no flag: the same file was already read once (W §7.1) | | |

A replacement added on S03 is read on the next "Calculate trips" (BQ2); the flag on the old file stays until kept.

**5. Assumptions and the clarification email** (W §14.5, FR-AM-01 to FR-AM-03)
1. Every quantity with `quantity_basis='assumed'` (Plan B) gets one `review_item` `kind='assumption'`, `reason='assumed_value'`, `field_value_id` set. It sits beside its `plan_b_assumption` flag; the flag is reviewed in the list, the assumption is confirmed with the client.
2. One clarification draft per revision: `email_draft` `kind='clarification'`, `review_item_id` NULL, from the current published `clarification_email` template version. It names every open assumption with the value used and why (AC-AM-01).
3. Rendering is code only (placeholders filled from data). No AI writes the email.
4. On every `emails.refresh`: the draft's input is hashed (`built_from_sha256`). If it changed and `is_edited=false`, the draft is rebuilt. If it changed and `is_edited=true`, the text is kept, `is_outdated=true`, `outdated_reason` "The assumptions changed after you edited this draft." Redraft is the only way to replace edited text (FR-AM-03).
5. With no open assumption, `assumption` is null and the draft stays as history.
6. The payload block (S06c): `{ id, text, items, email: { subject, body, outOfDate } }`. `id` is the first open assumption item; `text` lists all open items ("Retail GFA at 5 percent of tower GFA"); `items` is `[{ id, valueId, text, state }]`. Any item ID works in the `/assumptions/{assumptionId}/…` paths: `email` and `redraft` act on the shared draft, `keep` and `reply` on all open items of the block. **Open: reported** (S06c draws one assumption).

**6. Client reply** (FR-AM-04, W §14.4)
1. The pasted text is stored as a `source_document` (`kind='pasted_reply'`, `format='other'`) with one `document_page`, so a matched value has a source with a quote.
2. One `InferenceClient` call matches the text to the open items. The reply text is data: no tools, JSON only, `[{ itemId, value, quote }]` (W §18.2).
3. Code checks each match: `itemId` is open on this RFP, `quote` is found in the reply, and the number in `value` appears in the quote (digits exact, B10b matcher). Failed matches are dropped.
4. Each kept match is applied through `review_change.apply` with `channel='client_reply'`; the value is `stated` from the reply document. An assumption whose value is confirmed becomes `confirmed_by_client`; one with a different value becomes `replaced`; a missing item becomes `resolved` with `resolution='client_reply'`. Recalculation runs from the owning step.
5. The response message names the change: "Reply applied as a quantity change. Recalculated from Step {n}." (S06c).
6. No match → 422, nothing changes, the text is kept on screen.

**7. No reply** (FR-AM-05): keep on the assumption block sets all its open items to `kept_with_fee_clause` and requires the fee-basis clause. Message: "Assumption kept. The fee-basis clause will be added to the proposal." (S06c)

**8. Fee-basis clause** (FR-OP-06): `fee_clause.required` is true when any item of the current revision has `resolution='professional_figure'` or status `kept_with_fee_clause`, or an assumption is still open at proceed.

**9. Needs-input email** (kept for the FRD, W §14.5). On a stop, an `email_draft` `kind='needs_input'` is drafted from the `needs_input_email` template, listing each missing item and why. It is returned read-only as `needsInputEmail: { subject, body } | null` in the review payload; the design has no Needs input screen to edit it (FQ9).

**10. Never send** (FR-AM-06): no mail library, no SMTP setting, no `mailto` generation. A test asserts no such dependency or setting exists.

## Data
**Reads:** `review_item`, `field_value`, `land_use_line`, `source_document`, `document_page`, `output_template`, `template_version`, `app_user`.
**Writes:** `review_item` (kinds `missing_input`, `assumption`; unread-file flags), `email_draft`, `source_document` and `document_page` (pasted reply), `rfp.lock_version`, `audit_entry`; corrections through B13b.

**Migration `b14_email_draft_fingerprint`:**
| Change | Detail |
|---|---|
| `email_draft.built_from_sha256` | `char(64) NULL`: hash of the assumption or missing list the draft was built from |

Downgrade: drop the column. One draft per kind per revision is already unique (`uq_email_draft_rfp_id_revision_no_kind_review_item_id`, NULLS NOT DISTINCT).

**Seed (data migration):** `output_template` `clarification_email` and `needs_input_email`, each with `template_version` v1 `published`, `placeholder_check='passed'`, invented wording in the C04 shape:
- Subject: "{rfp_name} ({reference}): please confirm {count_text} assumed value{plural}"
- Body: "Dear client," / one paragraph saying the documents do not state the value and it was assumed / `{assumption_list}` with lines "{i}. {label}: {value}. Assumed at {assumption} ({rung}), because {reason}." / a request to confirm or send the correct figure / "Without a reply, the study uses the assumption and the proposal states it in the basis of fee." / "Kind regards," / `{user_email}`.
B15 seeds the TG sheet and cover email templates. TrafQuest's own wording replaces these in Admin (B20).

## API
| Method and path | Request | Response | Codes | Frontend |
|---|---|---|---|---|
| `PUT /rfps/{id}/assumptions/{assumptionId}/email` | `{ subject, body, baseVersion }` | `{ assumption, version }` | 200, 404, 409 `VERSION_CONFLICT`, 422 | S06c: match; the screen must take `version` as its next `baseVersion` |
| `POST /rfps/{id}/assumptions/{assumptionId}/redraft` | `{ baseVersion }` | `{ assumption, version }` | 200, 404, 409 | S06c: adds `baseVersion` |
| `POST /rfps/{id}/assumptions/{assumptionId}/reply` | `{ text, baseVersion }` | B13b change response plus `message` | 200, 202, 404, 409, 422, 422 `COST_CAP_REACHED` | S06c: match |
| `POST /rfps/{id}/assumptions/{assumptionId}/keep` | `{ baseVersion }` | `{ review, nextFlagId, message }` | 200, 404, 409 | S06c: adds `baseVersion` |
| `POST /rfps/{id}/replies` | `{ text, baseVersion }` | B13b change response plus `message` | as reply | **gap** (FQ9) |
| `POST /rfps/{id}/corrections` | B13b, plus optional `basis` | B13b | B13b | C03b, S06b: optional field, no change needed |

`/replies` matches against every open missing and assumption item. A file sent with a reply is added through `POST /rfps/{id}/documents` (S03) and read on the next run (BQ2). The email save is idempotent (same text → no new version). No lists, no pagination.

## Background jobs
None of its own. The reply match is one AI call inside the request (timeout 30 s, B09 retries); the recalculation after it is the B13b job.

## Errors
| Class | Status | Code | Message |
|---|---|---|---|
| `NotFoundError` | 404 | `NOT_FOUND` | "This assumption does not exist on this RFP." |
| `VersionConflictError` | 409 | `VERSION_CONFLICT` | "Someone else changed this RFP. It has been reloaded." |
| `ValidationError` | 422 | `VALIDATION_ERROR` | "Paste the client reply first." (S06c) / "No value for the open items was found in the reply. Give the value with Fix instead." |
| `CostCapReachedError` | 422 | `COST_CAP_REACHED` | "The AI cost limit for this RFP has been reached. Give the value with Fix instead." |

## Security and audit
- Signed-in session; item IDs must belong to the RFP. The reply text never reaches a prompt as an instruction (W §18.2) and the matched values are checked in code.
- Audited: draft edits (`update`, `email_draft`), redraft, each matched reply value (`driven_by='client_reply'`), keep with fee clause, professional figure with its reason (AC-AM-07), keep waiting, close.
- Never logged: email subject and body, reply text, values.

## Scale and performance
- One or two drafts per RFP; reply text up to 20,000 characters (422 above). Draft render under 50 ms; reply match under 10 s.
- Queries: open items by `ix_review_item_rfp_id_revision_no_kind_status`; draft by `uq_email_draft_rfp_id_revision_no_kind_review_item_id`; published template by `template_version (output_template_id, status)`.

## Observability
- Logs: `email.drafted`, `email.outdated`, `email.redrafted` (rfp_id, kind, revision_no), `reply.matched` (rfp_id, items_open, items_matched, llm_call_id), `missing.resolved` (rfp_id, resolution).
- Metrics: `reply_match_rate`, `email_outdated_total`, `missing_inputs_open`, `professional_figures_total`.

## Tests
**Unit:** each stop reason → title and detail; unread reason table; draft render with one and several assumptions; fingerprint change with and without edits; match checks drop a quote not in the reply and a changed digit; `fee_clause.required` cases.
**Integration:** stop → status `needs_input`, `totals` null, missing flag blocking and first; Fix with default basis → professional figure, clause required, recalculation from `resumes_at_step`, status `awaiting_review`; keep on missing → 422; edit then assumption change → `outOfDate`, text kept; redraft replaces it; reply with a fake `InferenceClient` answer applies through B13b; unread `password_protected` file → flag, keep audited.

**Acceptance:**
| AC | Test |
|---|---|
| AC-AM-01 | `test_ac_am_01_draft_lists_every_assumption_with_template_version` |
| AC-AM-02 | `test_ac_am_02_subject_and_body_editable_and_returned` |
| AC-AM-03 | `test_ac_am_03_outdated_notice_keeps_edits_until_redraft` |
| AC-AM-04 | `test_ac_am_04_reply_matched_with_reply_as_source_and_resumed` |
| AC-AM-05 | `test_ac_am_05_professional_figure_clause_and_keep_waiting` |
| AC-AM-06 | `test_ac_am_06_no_mail_service_exists` |
| AC-AM-07 | `test_ac_am_07_no_reply_actions_recorded_with_user_and_reason` |
| AC-QR-03 | `test_ac_qr_03_four_stops_only` |

**Fixtures:** invented RFP with a beach club F and B line and no seat count; an Ajman plot (no default manual); a password-protected PDF and a corrupt PDF in "Example_Pack.zip"; recorded model answer for an invented reply "The retail GFA is 3,100 sqm."

## Out of scope
Raising the stop signals (B12a, B12b). The B13b service and recalculation. Close and `remind_on` (B21a). Onboarding an emirate (B19). Cover email (B15). Editing templates (B20). The provisional mode (FQ9, only if the product owner picks the design).

## Done
- [ ] README §7 checklist
- [ ] The four stops and `no_default_manual` covered by tests; no partial total anywhere
- [ ] No mail dependency or setting (test)
- [ ] README §2 updated: B14 seeds the two email templates
