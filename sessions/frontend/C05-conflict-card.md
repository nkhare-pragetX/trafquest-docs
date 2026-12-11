# C05 Conflict card

**Branch:** `feature/fe-c05-conflict-card` · **Depends on:** C03c · **Status:** see [README](README.md) §2

> **Partly blocked by Q2** (README §4). The design decides rule conflicts in the chat (S06.13). The FRD says the chat only reports the clash and the decision is made in Admin, Rules, Open conflicts. The card is needed on S16 either way; only its use **inside the chat** waits on Q2.

## Goal
When a new rule clashes with an active rule, show both side by side and let the user decide what happens.

## Design
- `project/C03-ChatAndRules.dc.html` (conflict card).
- `project/Review-ChatConflict.dc.html` (S06.13 chat rule conflict).
- `project/AdminRules-Conflicts.dc.html` (S16.1 open conflicts).

## Route
None.

## Build
`src/components/ConflictCard/`:
- Heading "This rule conflicts with an active rule".
- Two columns: "Your new rule" (text and scope) and "{id} (active)" (text; "Taught by {name}, {date}"; "applied on {n} RFPs").
- Actions, by host:
  - Chat (only if Q2 allows): "Keep existing", "Replace with new", "Narrow new rule", "Decide later".
  - S16: "Keep existing", "Replace with new", "Narrow new rule", "Change in chat", "Delete" (inline confirm, not a modal).
- Outcome text from the server. Design examples:
  - Keep: "Kept {id}. Your rule was not saved…"
  - Replace: "{new} v1 is active from the next RFP. {old} is retired (v{n})…"
  - Decide later: "Left open. It is listed under Rules, Open conflicts, until someone decides."
- "Narrow new rule" opens the rule builder (C03c) with the new rule prefilled, so the user can tighten When or scope.
- "Replace with new" retires a rule another user taught. Ask for confirmation: "Retire {id}, taught by {name}? It stops applying from the next RFP."

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/conflicts` | Open conflicts (S16) |
| POST | `/rules/conflicts/{conflictId}/decision` | `{ action: 'keep' \| 'replace' \| 'later' \| 'delete' }` → outcome text and updated rules |

## Mock data
Invented: new rule "Any unit with serviced apartments maps to 000"; active rule `R-901` "Any unit with hotel services maps to 000", taught by "A. Colleague", 1 November 2026, applied on 12 RFPs.

## States
- Decision running: all actions disabled, the chosen one busy.
- Error: `Alert` in the card; actions enabled again.
- Already decided by someone else (409): "Someone else already decided this conflict." and refresh.

## Validation
Delete needs the inline confirm.

## Accessibility
- The two columns are a list or a table with headers, so screen readers hear which rule is which.
- The inline Delete confirm moves focus to its confirm button; Cancel returns focus to Delete.

## Tests
- Renders both rules and the S16 actions.
- Replace asks for confirmation before posting.
- Each action posts the right body and shows the outcome.
- 409 message.
- In the chat host, actions are shown only when the Q2 setting allows them.

## Out of scope
The S16 screen itself.

## Done
- [ ] README §5 checklist
- [ ] Q2 answer written into this file
