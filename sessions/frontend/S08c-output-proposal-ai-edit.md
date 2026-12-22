# S08c Output: edit the proposal with AI

**Branch:** `feature/fe-s08c-proposal-ai-edit` · **Depends on:** S08b · **Status:** see [README](README.md) §2

## Goal
Engineers improve the proposal wording by asking the AI in a side panel, see each changed section highlighted, and undo it. The AI never changes a number from the TG sheet.

## Design
| Case | File | State |
|---|---|---|
| S08.8 | `project/Output-ProposalEdit.dc.html` | Case of S08: Proposal generated, approval required, edit with AI |

## Route
`/rfps/:rfpId/output?tab=proposal&edit=1`.

## Build
- Two panes: the generated proposal (S08b) on the left; the aside "Edit with AI" on the right, opened by "Edit with AI" and closed by "Close" or "Hide AI chat".
- Panel header "Edit with AI" with "Changes apply to this proposal only. Numbers come from the TG sheet and cannot be changed here."
- Messages, newest last; first message "The proposal is ready. Tell me what to change: tone, length, wording, or a section. I will show the change on the left so you can keep or undo it."
- Suggestion chips (from the server; design examples "Add payment terms to the fee", "Make the basis of fee shorter", "Mention a site visit in the scope"). A chip sends its text.
- Input "Ask for a change" (placeholder "Make the basis of fee shorter") and "Send"; Enter sends.
- Success reply "Done. I changed {section}. It is highlighted on the left; use Undo to revert it." The changed section is highlighted and shows "Edited by AI" with "Undo" (toast "{section} restored.").
- **Refusal**: a request that would change trip numbers or the study level is refused by the server; show its reply. Design text: "I cannot change trip numbers or the study level here: they come from the approved TG sheet. Reopen the review to change them." The browser does not try to detect numbers itself.
- While this panel is open the C03 chat button is hidden (design), so only one chat is on screen.
- Edits are saved as versions of the proposal; closing the panel keeps them.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/output/proposal/edits` | `{ instruction, baseVersion }` → `{ reply, editId, changedSection, sections, lockVersion }` (`editId` and `changedSection` are null when the model gave no usable answer) or 422 `NUMBER_CHANGE_REFUSED` with the reply and `details: [{ editId, refusalCode }]` |
| POST | `/rfps/{id}/output/proposal/edits/{editId}/undo` | Undo → `{ message, sections, lockVersion }` |
| GET | `/rfps/{id}/output/proposal/edits` | Messages, suggestions and edit history |

**Backend contract (backend README §6):** Edits send `baseVersion` = `proposal.lockVersion`. `GET …/edits` returns `{ messages, suggestions, edits }`. A model failure is a 200 reply, not an error. Backend: B22.

## Mock data
One instruction that rewrites the fee section (the S08.8 state: "Add payment terms to the fee" applied to "2. Fee"); one that asks to change the trip total and is refused.

## States
- Sending: busy Send; the proposal shows a status "Applying your change…".
- Error: `Alert` in the panel; instruction kept.
- 409: reload with the S08.5 banner.
- After approval (S08.3): "Edit with AI" not available.

## Validation
Instruction required, up to 1,000 characters.

## Accessibility
- The aside is labelled "Edit with AI"; new replies are announced.
- "Edited by AI" is text, not only a highlight colour.
- Undo buttons say what they undo ("Undo: 2. Fee").
- After Send, focus stays in the input.

## Tests
- S08.8: the edited section is highlighted with "Edited by AI"; Undo restores it and shows the toast.
- A chip sends its text and shows the reply.
- A number change is refused with the server's reply.
- Not available once approved; the C03 chat button is hidden while the panel is open.

## Built (G6)
- The panel is open while the URL has `edit=1` on the proposal tab; Close and Hide AI chat remove it.
- Messages always come from `GET …/edits`, reloaded after each send or undo. A 422 `NUMBER_CHANGE_REFUSED` clears the input and the reply shows from the reloaded messages; it is not an error.
- A 409 on an edit or undo shows the S08.5 banner and reloads the proposal.

## Out of scope
Free editing of the proposal text by hand (not in the design). Changing numbers (never).

## Done
- [ ] README §5 checklist
