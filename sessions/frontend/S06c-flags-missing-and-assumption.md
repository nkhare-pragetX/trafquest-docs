# S06c Flags: missing information, skipped documents, assumption email

**Branch:** `feature/fe-s06c-flags-missing` · **Depends on:** S06b, C04 · **Status:** see [README](README.md) §2

## Goal
Missing information and documents that could not be read are raised as flags on the same page, with a provisional result until they are fixed. An assumption sent to the client gets a clarification email to copy, and the client's reply can be applied.

## Design
| Case | File | State |
|---|---|---|
| S06.14 | `project/Review-Missing.dc.html` | Case of S06: Missing information and skipped documents as flags |
| S06.6 | `project/Review-Flags.dc.html` | Case of S06: Flags and client assumption email (draft out of date) |

> **Q9 open** (README §4): the FRD stops the run before any calculation for four missing-data cases and for an emirate with no default manual, and resolves them on a Needs input screen. The design has no Needs input screen: the run completes with a provisional result and the missing value is a flag (S06.14). Build the design; the backend decides which case it is in by what it returns.

## Route
`/rfps/:rfpId/review` (same page).

## Build
1. **S06.14 Provisional result**: when the server marks the result provisional, show under the Result card (`role="status"`): "Provisional result: {what is left out} is left out until {missing value} is given. Fix the missing value and the totals and level recalculate." (design: "the beach club F and B is left out until its seat count is given").
2. **Missing and skipped flags** come first in the list (server order), using the S06a card with Source / Fix / Keep:
   - "Missing: {item}" with detail "Not found in any of the documents. This use is left out of the totals until you give a value with Fix." Source line "No source: not found in any document"; C01 text like "None of the documents states {item}, and the rule book has no ratio to derive one. Give the count with Fix, or ask the client."
   - "Document skipped: {file}" with a detail for the reason. Design (password protected): detail "Password protected. Add an unlocked copy on the development page, or Keep to continue without it."; source line "No source: skipped: password protected"; C01 text "The file is password protected, so it was not read. Attach an unlocked copy if it holds figures the RFP needs." A DWG inside a ZIP (FRD CR-01; no longer drawn, texts ours): "Not an accepted file type. Add a PDF export on the development page, or Keep to continue without it." The reason text comes from the server.
   - "Document corrupted: {file} (in {zip})" with detail "The file could not be opened. Add a readable copy on the development page, or Keep to continue without it." Source line "No source: corrupted: could not be opened"; C01 text "This file in {zip} could not be opened. Attach a readable copy if it holds figures the RFP needs."
   - Keep on a skipped or corrupted document means "continue without it" and is recorded with the user (FRD CR-01). Adding a replacement happens on S03 ("Add document"; link "development page" in the detail goes to `/rfps/:rfpId?add=1`); the new document is read and only it is processed.
3. **S06.6 Assumption sent to the client** block, below the flags, when the server reports one:
   - Heading "Assumption sent to the client: {text}"; text "The calculation already ran on this assumption. The client is asked to confirm it."
   - C04 email draft: label "Clarification email, drafted from the clarification email template"; out-of-date banner (`role="status"`) "The assumptions changed after you edited this draft. Your edits are kept until you redraft." with "Redraft" (toast "Redrafted from the current assumptions."); "Subject"; "Body"; button "Copy email" (toast "Clarification email copied. Send it from your mail client."). **Copy only, no send.**
   - "Client reply (paste text)" textarea, placeholder "Paste the reply here".
   - "Apply reply as a change" → message "Reply applied as a quantity change. Recalculated from Step 6."
   - "No answer: keep assumption, add fee-basis clause" → message "Assumption kept. The fee-basis clause will be added to the proposal."
4. The chat on this page can open with the platform's clarifying question for the RFP and an unread badge (C03a; FRD E15). Answers go through the chat; this session only makes sure the page registers the RFP thread.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/review` | Adds `result.provisional: { text } \| null`, missing/skipped flags, `assumption: { id, text, email: { subject, body, outOfDate } } \| null` |
| POST | `/rfps/{id}/flags/{flagId}/keep` | For a skipped document, records "continue without it" |
| PUT | `/rfps/{id}/assumptions/{assumptionId}/email` | Save draft edits `{ subject, body, baseVersion }` |
| POST | `/rfps/{id}/assumptions/{assumptionId}/redraft` | New draft |
| POST | `/rfps/{id}/assumptions/{assumptionId}/reply` | `{ text, baseVersion }` → applied change |
| POST | `/rfps/{id}/assumptions/{assumptionId}/keep` | Keep the assumption and add the fee-basis clause |

**Backend contract (backend README §6):** Missing values are blocking flags with `kind: 'missing'`, and the provisional total is not calculated (FQ9): the missing-flag detail reads "No totals are shown until you give a value with Fix." The `assumption` block adds `items[]` (one email lists every assumption, BQ22). Redraft and keep send `baseVersion`; the email PUT returns `{ assumption, version }` and `version` is the next `baseVersion`. Backend: B14.

## Mock data
S06.14: one missing seat count for an invented food-and-beverage use, one skipped password-protected PDF, one corrupted PDF from the ZIP, and the provisional banner. S06.6: one assumed retail GFA (5 percent of tower GFA) with a draft marked out of date; invented subject and body in the shape of the design ("{RFP name} ({reference}): please confirm one assumed value").

## States
- Each action busy and error as S06a.
- Reply the server cannot apply: `Alert` with its message; text kept.
- Email draft edits saved after a 1 second pause.

## Validation
- Client reply: text required ("Paste the client reply first.").

## Accessibility
- The provisional banner is a status message placed right after the result.
- The out-of-date banner is a status; the action messages are announced.

## Tests
- S06.14: provisional banner; missing, skipped and corrupted flags first, with their details and source lines; Keep on a skipped document posts.
- S06.6: out-of-date banner and Redraft; Copy email (no Send); apply reply and keep assumption messages.

## Out of scope
Adding the replacement file (S03.1). The chat (C03).

## Done
- [ ] README §5 checklist
