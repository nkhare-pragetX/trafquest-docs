# S08c Output: edit the proposal with AI

**Branch:** `feature/fe-s08c-proposal-ai-edit` · **Depends on:** S08b · **Status:** see [README](README.md) §2

## Goal
Engineers improve the proposal wording by asking the AI in a side panel, see each change, and undo it. The AI must never change a number from the calculation.

## Design
| Case | File | State |
|---|---|---|
| S08.8 | `project/Output-ProposalEdit.dc.html` | Proposal generated, edit with AI side by side |

## Route
`/rfps/:rfpId/output?tab=proposal&edit=1`.

## Build
- Two panes: the proposal preview (S08b) on the left; an AI edit panel on the right.
- AI panel: instruction input (labelled, for example "What should change?"), "Apply", a list of applied edits with "Undo" for each (or the last; copy the design).
- Changed text is highlighted in the preview, with a text marker for screen readers ("changed").
- **Refusal**: if the request would change a number (trips, quantities, rates, level), the server refuses and the panel shows its message. Copy the design text. The browser does not try to detect numbers itself.
- Edits are saved as versions of the proposal; leaving edit mode keeps them.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/output/proposal/edits` | `{ instruction, baseVersion }` → new preview + edit record, or 422 `NUMBER_CHANGE_REFUSED` |
| POST | `/rfps/{id}/output/proposal/edits/{editId}/undo` | Undo |
| GET | `/rfps/{id}/output/proposal/edits` | Edit history |

## Mock data
One instruction that rewrites a paragraph; one that asks to change the trip total and is refused.

## States
- Applying: busy, preview dimmed with a status "Applying your change…".
- Error: `Alert` in the panel; instruction kept.
- 409: reload with a banner.
- After approval (S08.3): edit mode not available.

## Validation
Instruction required, up to 1,000 characters.

## Accessibility
- Highlighted changes are not colour only.
- After Apply, focus stays in the panel and the result is announced.
- Undo buttons say what they undo ("Undo: shorten the scope paragraph").

## Tests
Apply shows the change; Undo restores; number change refused shows the message; not available once approved.

## Out of scope
Free editing of the proposal text by hand (not in the design). Changing numbers (never).

## Done
- [ ] README §5 checklist
