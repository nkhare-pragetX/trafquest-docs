# S06b Flags: Fix in the chat

**Branch:** `feature/fe-s06b-flags-fix` · **Depends on:** S06a, C03b, C03c · **Status:** see [README](README.md) §2

## Goal
"Fix" on a flag opens the chat with the flag, RFP and development as context and `/correct` ready on the right field. Applying the correction closes the flag as Fixed and recalculates. The engineer can teach a rule instead.

## Design
| Case | File | State |
|---|---|---|
| S06.4 | `project/Review-FixChat.dc.html` | Case of S06: Fix opens the chat with the flag context |
| S06.5 | `project/Review-FixDone.dc.html` | Case of S06: Flag closed as Fixed from the chat |

S00 also maps "Correct once, or teach a rule (opens the chat rule builder)" to S06.4 and S06.12 (teach mode is C03c, checked in S06d).

## Route
`/rfps/:rfpId/review` (same page). The chat state is not in the URL.

## Build
In `src/features/review/` (uses C03a/C03b APIs, no second chat):
1. **Fix** (S06.4) on a flag card:
   - Opens the chat (marks it seen) and sets the chat context line to "{RFP name} ({reference}) · development {development}, plot {plot} · fixing: {flag title}".
   - Posts the agent message "Fixing flag {i} of {n}: {flag title}. {flag detail} {reference} {RFP name}, development {development}, plot {plot}, {emirate}. I opened /correct on {field}: enter the new value and a note. Type /teach instead to make it a rule for future RFPs, or /source to see the evidence."
   - Opens the C03b `/correct` card with `{field}` preselected. The field for each flag comes from the server (`fixField`). Design examples: review band → "Study level"; assumed quantity → "Podium retail GFA"; conflicting quantity → "Medical centre GFA"; judgement-call class → "Podium retail class"; superseded client class → "Client TG class (apartments)".
2. **Apply to this RFP** in that card (C03b validation: new value and "Note (required)"; the note is the audited reason):
   - The flag closes as **Fixed** with how it was fixed, for example "Fixed: Podium retail GFA corrected to 3,100 sqm in the chat." (S06.5).
   - Chat reply: "Flag closed as Fixed. Corrected for this RFP only, with your note. The RFP recalculated from the owning step. To use this on future RFPs, type /teach."
   - Toast: "Fixed. Totals recalculated, {level text}." plus " Next: {next open flag title}." or " All flags reviewed." (design: "Fixed. Totals recalculated, Level 2 stays. Next: …"). The level text comes from the server result.
   - The page reloads the result and flags; the context line drops "fixing: …".
3. A conflict picked in C01 while fixing ("Use {value}") also closes the flag as Fixed ("used {value} from {file}.").
4. **Teach instead**: `/teach` in the same chat opens the C03c rule builder. "Also correct this RFP now" (C03c) applies the change here too; the saved-rule reply says "Also corrected on this RFP: flags from that step reopen and the RFP recalculates."
5. Undo on a Fixed flag (S06a) reopens it; it does not undo the correction (ask the backend; the design only reopens the flag).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/corrections` | `{ fieldId, value, note, flagId?, baseVersion }` (shared with C03b); response `{ review, nextFlagId }` (backend B13b); with `flagId` the server closes the flag as fixed and returns the new result, flags and next open flag |

## Mock data
Fix on the assumed-quantity flag (flag 2 of 6) with the card filled "3,100 sqm" and an invented note; S06.5 state: that flag Fixed with its "how" text and one other flag Kept.

## States
- Applying: card button busy.
- 422 on the value: error in the card (C03b); the flag stays open.
- 409: S06.8 banner (S06d) and reload; the card keeps the typed values.

## Validation
New value and note required (C03b: "Enter the new value and a note.").

## Accessibility
- Fix moves focus to the `/correct` card's "New value" field; the context line is read by screen readers (part of the chat's labelled region).
- After closing a flag, the toast is a status message; focus returns to the next open flag's "Fix" button, or to the counter when none are left.

## Tests
- S06.4: Fix opens the chat with the context line, the agent message (flag number, title, detail, RFP facts, field) and `/correct` on the right field.
- S06.5: applying closes the flag as Fixed with "Fixed: {how}", posts the reply, shows the toast with the next flag, and updates the counter.
- Fix on the last open flag ends the toast with "All flags reviewed."
- Teach instead opens the rule builder in the same chat.

## Out of scope
The chat itself (C03a–C03c). Missing information (S06c). Proceed (S06d).

## Build decisions (G4)
- Corrections are posted the way C03b built them: through the chat (`POST /chat/threads/{id}/messages` with `correct`, B17b), which runs B13b. The reply card carries `{ review, nextFlagId }`. The chat calls the screen's `onCorrected(card, flagId)`, and the page uses it to store the review, show the toast and move focus.
- `fixField` for each flag kind is in the table in backend B13a rule 2. The page uses the field the server sends.
- After a fix, focus goes to the next open flag's Fix button, or to the counter when no flag is left. The chat reply does not take focus.
- When a conflict is picked in Source while its flag is being fixed, the Fix ends and the page shows the Fixed toast instead of the "Using …" one.
- Undo on a Fixed flag reopens the flag only (B13a rule 7).

## Done
- [x] README §5 checklist
- [x] `fixField` per flag kind agreed with the backend and written here
