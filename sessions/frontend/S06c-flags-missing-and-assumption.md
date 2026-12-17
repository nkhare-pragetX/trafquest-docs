# S06c Flags: missing information, skipped documents, assumption email

**Branch:** `feature/fe-s06c-flags-missing` · **Depends on:** S06b, C04 · **Status:** see [README](README.md) §2

## Goal
Missing information and documents that could not be read are raised as flags on the same page, with a provisional result until they are fixed. An assumption sent to the client gets a clarification email to copy, and the client's reply can be applied.

## Design
| Case | File | State |
|---|---|---|
| S06.14 | `project/Review-Missing.dc.html` | Case of S06: Missing information and skipped documents as flags |
| S06.6 | `project/Review-Flags.dc.html` | Case of S06: Flags and client assumption email (draft out of date) |

> **Q9 resolved by FRD 1.1** (E9, FR-QR-03, AC-QR-03; README §4): the run never stops and there is no Needs input screen or status. Each missing value is a blocking flag with Fix only; the affected use is left out of the totals and the result is provisional. This now matches the design (S06.14). The exception is an emirate with no default manual (Ajman, Umm Al Quwain, Fujairah; FRD 1.1 FR-JD-05) or no emirate found: a blocking flag and no trips or level for that development until it is resolved.

## Route
`/rfps/:rfpId/review` (same page).

## Build
1. **S06.14 Provisional result**: when `result.provisional` is true, show under the Result card (`role="status"`): "Provisional result: {what is left out} is left out until {missing value} is given. Fix the missing value and the totals and level recalculate." (design: "the beach club F and B is left out until its seat count is given"). Build "{what is left out}" from the labels in `result.leftOut`. The totals and level shown are those of the remaining lines.
2. **Missing and skipped flags** come first in the list (server order), using the S06a card:
   - "Missing: {item}" with detail "Not found in any of the documents. This use is left out of the totals until you give a value with Fix." Source line "No source: not found in any document"; C01 text like "None of the documents states {item}, and the rule book has no ratio to derive one. Give the count with Fix, or ask the client." Buttons Source and Fix only: **Keep is not shown** on a `missing` flag (there is no assumed value to keep). Fix gives the value as an engineer entry, or as a professional figure with a reason (S06b); the RFP recalculates from the owning step and the flag closes as Fixed.
   - "No default manual: {emirate}" (Ajman, Umm Al Quwain, Fujairah) or "Emirate of the plot not found" (no design; texts ours, FRD 1.1 E5, BQ16): blocking; no trips or level for that development. Detail "No trips are calculated for this development until you correct the emirate with Fix, onboard the emirate in Admin, or close the RFP as not quotable." Buttons Source and Fix only; the detail links "Close as not quotable" to the development page (S03). Onboarding the emirate (S11) recalculates the flagged RFPs.
   - "Document skipped: {file}" with a detail for the reason. Design (password protected): detail "Password protected. Add an unlocked copy on the development page, or Keep to continue without it."; source line "No source: skipped: password protected"; C01 text "The file is password protected, so it was not read. Attach an unlocked copy if it holds figures the RFP needs." A file of a type that is not accepted, for example inside a ZIP (no longer drawn, texts ours): "Not an accepted file type. Add a PDF, DOCX or XLSX copy on the development page, or Keep to continue without it." The reason text comes from the server.
   - "Document corrupted: {file} (in {zip})" with detail "The file could not be opened. Add a readable copy on the development page, or Keep to continue without it." Source line "No source: corrupted: could not be opened"; C01 text "This file in {zip} could not be opened. Attach a readable copy if it holds figures the RFP needs."
   - A page below the page confidence threshold is a flag naming the document and page (FRD 1.1 FR-IN-03; texts from the server). Its values are not used until the engineer resolves it.
   - Each skipped or corrupted document is a blocking flag. Keep means "continue without it" and is recorded with the user (FRD CR-01). Adding a readable copy happens on S03 ("Add document"; link "development page" in the detail goes to `/rfps/:rfpId?add=1`); it closes the flag and the calculation re-runs by itself (FRD 1.1 BQ2).
3. **S06.6 Assumption sent to the client** block, below the flags, when the server reports one:
   - Heading "Assumption sent to the client: {text}"; text "The calculation already ran on this assumption. The client is asked to confirm it."
   - C04 email draft: label "Clarification email, drafted from the clarification email template"; out-of-date banner (`role="status"`) "The assumptions changed after you edited this draft. Your edits are kept until you redraft." with "Redraft" (toast "Redrafted from the current assumptions."); "Subject"; "Body"; button "Copy email" (toast "Clarification email copied. Send it from your mail client."). **Copy only, no send.** One email per RFP revision names every missing value and assumption.
   - "Client reply (paste text)" textarea, placeholder "Paste the reply here".
   - "Apply reply as a change" → message "Reply applied as a quantity change. Recalculated from Step 6." The matched flags close with the reply as the source.
   - **No reply** (FRD 1.1 FR-AM-06/07), three actions:
     - "No answer: keep assumption, add fee-basis clause" asks for "Reason (required)" (text ours), then → message "Assumption kept. The fee-basis clause will be added to the proposal."
     - Fix with a professional figure: the flag's Fix (S06b) with a reason; recorded as a professional figure, **no clause**.
     - Close as not quotable: a link to the development page (S03).
   - A flag left open keeps the RFP at Flags to review. There is no "keep waiting" and no reminder.
4. The chat on this page can open with the platform's clarifying question for the RFP and an unread badge (C03a; FRD E15). Answers go through the chat; this session only makes sure the page registers the RFP thread.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/review` | Adds `result.provisional` (boolean), `result.leftOut: [{ lineId, label, reason }]`, missing/skipped flags, `assumption: { id, text, email: { subject, body, outOfDate } } \| null` |
| POST | `/rfps/{id}/flags/{flagId}/keep` | For a skipped or corrupted document, records "continue without it" |
| PUT | `/rfps/{id}/assumptions/{assumptionId}/email` | Save draft edits `{ subject, body, baseVersion }` |
| POST | `/rfps/{id}/assumptions/{assumptionId}/redraft` | New draft |
| POST | `/rfps/{id}/assumptions/{assumptionId}/reply` | `{ text, baseVersion }` → applied change |
| POST | `/rfps/{id}/assumptions/{assumptionId}/keep` | `{ reason, baseVersion }`: keep the assumption and add the fee-basis clause |

**Backend contract (backend README §6):** Missing values are blocking flags with `kind: 'missing'` and a specific `reason` (`no_gfa_or_units`, `bua_without_parking`, `marina_without_berths`, `dubai_hotel_rooms_only`, `missing_value`). The run completes: the affected line is left out, `result.provisional` is true and `result.leftOut` lists it; with no open missing flag, `provisional` is false and `leftOut` is empty (FQ9, FRD 1.1). Skipped and corrupted documents are blocking flags with reasons `skipped_document` and `corrupted_document`. A `no_default_manual` flag means no totals for that development. The `assumption` block adds `items[]` (one email lists every assumption, BQ22). Redraft and keep send `baseVersion`; the email PUT returns `{ assumption, version }` and `version` is the next `baseVersion`. Backend: B14.

## Mock data
S06.14: one missing seat count for an invented food-and-beverage use (in `leftOut`), one skipped password-protected PDF, one corrupted PDF from the ZIP, and the provisional banner. A variant with an invented Ajman plot and a `no_default_manual` flag. S06.6: one assumed retail GFA (5 percent of tower GFA) with a draft marked out of date; invented subject and body in the shape of the design ("{RFP name} ({reference}): please confirm one assumed value").

## States
- Each action busy and error as S06a.
- Reply the server cannot apply: `Alert` with its message; text kept.
- Email draft edits saved after a 1 second pause.

## Validation
- Client reply: text required ("Paste the client reply first.").
- Keep assumption: reason required ("Give a reason to keep the assumption."; text ours).

## Accessibility
- The provisional banner is a status message placed right after the result.
- The out-of-date banner is a status; the action messages are announced.

## Tests
- S06.14: provisional banner built from `leftOut`; missing, skipped and corrupted flags first, with their details and source lines; a missing flag has no Keep; Keep on a skipped document posts.
- `no_default_manual`: no totals for that development; Fix only, and the Close as not quotable link goes to the development page.
- S06.6: out-of-date banner and Redraft; Copy email (no Send); apply reply; keep assumption needs a reason and shows its message; Close as not quotable link.

## Out of scope
Adding the replacement file (S03.1). The chat (C03).

## Built (G5)
- Mock variants for S06.14 and the Ajman plot are chosen in tests with `setReviewVariant('missing' | 'ajman')`; the default mock carries the S06.6 assumption block.
- "development page" and "close the RFP as not quotable" in a server flag detail render as links (to `/rfps/:rfpId?add=1` and `/rfps/:rfpId`).
- "Fix with a professional figure" opens the assumption flag's Fix; the correction sends `basis: "professional_figure"` (B13b optional field), with the chat note as the reason.
- A development with no totals shows "No trips calculated for this development." in the Result card (text ours).

## Done
- [ ] README §5 checklist
