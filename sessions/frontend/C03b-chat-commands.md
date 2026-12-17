# C03b Chat commands: /help, /correct, /source

**Branch:** `feature/fe-c03b-chat-commands` · **Depends on:** C03a, C02 · **Status:** see [README](README.md) §2

## Goal
Typing `/` in the chat lists commands. `/correct` changes one value on this RFP only, with a note. `/source` opens the source of a value. `/help` explains the chat. **Fix** on an S06 flag opens the chat with the flag as context and `/correct` prefilled; applying it closes the flag as Fixed.

## Design
- `project/C03-ChatAndRules.dc.html` (slash menu and command table).
- `project/Review.dc.html` chat (the /correct and /source cards): `Review-ChatSlash.dc.html` (S06.11 Chat slash menu), `Review-FixChat.dc.html` (S06.4 Fix opens the chat with the flag context), `Review-FixDone.dc.html` (S06.5 Flag closed as Fixed from the chat).

## Route
None.

## Build
1. **Command menu.** When the input starts with `/` (and has no space), show a listbox (`aria-label="Commands"`) above the input, filtered by what is typed. Each row shows the command and its description (design text):
   - `/teach` "Teach the agent a rule" (C03c; shown here, built there). Everywhere.
   - `/correct` "Correct a value for this RFP only". Only inside an RFP, on screens with correctable fields (S06, S08 in the design).
   - `/source` "Open the source of a value". Only on screens that registered values with sources (S06, S08).
   - `/help` "List commands". Everywhere.
   - No match: "No command matches. Type / to see all."
   - Sending an unknown command, or one not offered on this screen: toast "Unknown command. Type / to see the list." and nothing is sent; the text stays in the box.
   - Picking a command (Enter or click) sends it at once.
2. **/help**: posted to the chat endpoint; the server's reply is shown (backend B17b Rule 3, which lists the commands of the thread). The design text was a local reply "Commands: {command} ({description}); … . Without a command I only answer questions; I never change data." listing the commands available on this screen. (The mock lowercases each description, giving "rfp"; keep "RFP".)
3. **/correct card**, inside the message list: heading "Correct a value on this RFP only"; field pills from the screen's correctable fields (first one picked when opened by typing `/correct`); "New value"; "Note (required)"; button "Apply to this RFP".
   - After apply the card closes and shows "{field}: {new value}".
   - Success reply: "Corrected for this RFP only, with your note. The RFP recalculated from the owning step. To use this on future RFPs, type /teach."
   - After success, refresh the screen's data (invalidate the RFP queries).
4. **/source card**: "Open the source of" with one button per value the screen registered (S06 mock: "Emirate of the plot", "Medical centre GFA", "Podium retail GFA"); a button opens C01 for that value through the screen.
5. **Fix from a flag** (S06.4, S06.5). `openFix(flag)` on the chat context, called by the S06 flag's "Fix" button with `{ flagId, number, total, title, detail, fieldId }`:
   - Opens the chat (clears the unread badge) and appends " · fixing: {flag title}" to the context line.
   - Posts a TrafQuest message: "Fixing flag {n} of {total}: {title}. {detail} {RFP id} {RFP name}, development {development}, plot {plot}, {emirate}. I opened /correct on {field}: enter the new value and a note. Type /teach instead to make it a rule for future RFPs, or /source to see the evidence."
   - Then a /correct card with that field picked.
   - Apply sends the correction with the `flagId`. The reply starts "Flag closed as Fixed. " followed by the success reply above; the "fixing" part of the context line is removed; the screen refetches and shows the flag as "Fixed" with "Fixed: {field} corrected to {new value} in the chat." and "Undo" (built in S06).
   - If the user types /teach or /source instead, the flag stays open.

## API (proposed)
The same endpoint as the S06 change dialog, so both paths behave the same:

| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{rfpId}/corrections` | `{ fieldId, value, note, baseVersion, flagId? }` → `{ review, nextFlagId }` (`review` is the S06a payload; backend B13b); with `flagId` the flag is closed as Fixed in the same call. 409 `VERSION_CONFLICT`, 422 `VALIDATION_ERROR` |

**Backend contract (backend README §6):** `/help`, `/source` and `/correct` go through `POST /chat/threads/{threadId}/messages` with structured parts; the reply carries `card.review` and `card.nextFlagId`. Backend: B17b.

**Built (G1):** typing `/correct` or `/source` posts the bare command and renders the server's `correct_form` or `source_pick` card. The `/correct` form is open only while it is the newest message. Apply posts `{ text: '/correct', context, correct: { fieldId, value, note, baseVersion, flagId? } }`; the user's bubble reads "{field}: {new value}". A source button posts `{ text: '/source', source: { valueId } }` and then calls the screen's `openSource(valueId)`. Fix is local: the "Fixing flag …" message is added to the list in the browser and the form is rendered below it. Screens register `fields`, `values`, `openSource`, `baseVersion` and `rfp { reference, name, development, plot, emirate }` with `useChatContext` (see `chatContext.js`).

## Mock data
Invented, in the design's shape: fields "Emirate of the plot", "Podium retail class", "Podium retail GFA", "Medical centre GFA". One open flag for Fix: flag 2 of 6, "Retail GFA has no source: assumed at 5 percent", detail "Plan B assumption, not confirmed by the client. Could change the study level.", field "Podium retail GFA". Invented RFP identity (no real plot or client).

## States
- Apply running: button busy, card fields read-only.
- Error: `Alert` in the card with the message; the card stays open.
- `VERSION_CONFLICT`: "Someone else changed this RFP. It has been reloaded; check the value and apply again." and reload the RFP.

## Validation
- A field must be picked; "New value" and "Note" are required. Missing input: "Enter the new value and a note." (design text), shown next to the fields, not only as a toast.
- Value format follows the field type sent by the API (number, class code, emirate from a list). Server 422 details are shown on the fields.

## Accessibility
- Command menu follows the combobox pattern: `aria-expanded`, `aria-controls`, `aria-activedescendant`; arrow keys move, Enter picks, Escape closes the menu without closing the chat.
- Field pills are a radio group. Cards are labelled regions.
- After a card action, focus moves to the reply.
- `openFix` moves focus to the "New value" input of the new card.

## Tests
- `/` shows four commands on an RFP screen and only `/teach` and `/help` on the admin home (when no sources or fields are registered).
- `/xyz` → "No command matches. Type / to see all."
- /help text ends with the "never change data" sentence.
- /correct: missing note shows the error; success posts the right body and shows the success reply; 409 shows the conflict message.
- /source button calls the screen's open-source handler.
- S06.4: `openFix` opens the chat, the context line ends " · fixing: {title}", the fix message names flag "2 of 6", and the /correct card has "Podium retail GFA" picked.
- S06.5: Apply with a value and note posts `flagId`; the reply starts "Flag closed as Fixed."; the context line loses "fixing".

## Out of scope
- /teach and the rule builder (C03c).
- The flag card, its "Fixed" label and Undo (S06).

## Done
- [ ] README §5 checklist
