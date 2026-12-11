# C03b Chat commands: /help, /correct, /source

**Branch:** `feature/fe-c03b-chat-commands` · **Depends on:** C03a, C02 · **Status:** see [README](README.md) §2

## Goal
Typing `/` in the chat lists commands. `/correct` changes one value on this RFP only, with a note. `/source` opens the source of a value. `/help` explains the chat.

## Design
- `project/C03-ChatAndRules.dc.html` (slash menu, /correct and /source cards).
- `project/Review-ChatSlash.dc.html` (S06.11 chat slash menu).

## Route
None.

## Build
1. **Command menu.** When the input starts with `/`, show a listbox (`aria-label="Commands"`) under the input, filtered by what is typed:
   - `/teach`: teach a rule (C03c; shown here, built there).
   - `/correct`: only on screens with an RFP and correctable fields.
   - `/source`: only on screens that registered values with sources.
   - `/help`: always.
   - No match: "No command matches. Type / to see all."
   - Sending an unknown command: reply "Unknown command. Type / to see the list."
2. **/help**: a local reply listing the available commands for this screen, ending with "Without a command I only answer questions; I never change data."
3. **/correct card**, inside the message list: heading "Correct a value on this RFP only"; field pills from the screen's correctable fields; "New value"; "Note (required)"; button "Apply to this RFP".
   - Success reply: "Corrected for this RFP only, with your note. Confirmations from the owning step reset and the RFP recalculated, the same as the change dialog. To use this on future RFPs, type /teach."
   - After success, refresh the screen's data (invalidate the RFP queries).
4. **/source card**: "Open the source of" with one button per value the screen registered; a button opens C01 for that value through the screen.

## API (proposed)
The same endpoint as the S06 change dialog, so both paths behave the same:

| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{rfpId}/corrections` | `{ fieldId, value, note, baseVersion }` → updated RFP summary. 409 `VERSION_CONFLICT`, 422 `VALIDATION_ERROR` |

## Mock data
Invented fields: "Emirate of the plot", "Podium retail class", "Podium retail GFA", "Medical centre GFA".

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

## Tests
- `/` shows four commands on an RFP screen and only `/teach` and `/help` on the admin home (when no sources or fields are registered).
- `/xyz` → "No command matches. Type / to see all."
- /help text ends with the "never change data" sentence.
- /correct: missing note shows the error; success posts the right body and shows the success reply; 409 shows the conflict message.
- /source button calls the screen's open-source handler.

## Out of scope
/teach and the rule builder (C03c).

## Done
- [ ] README §5 checklist
