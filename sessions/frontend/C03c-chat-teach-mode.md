# C03c Chat teach mode

**Branch:** `feature/fe-c03c-chat-teach` · **Depends on:** C03b · **Status:** see [README](README.md) §2

## Goal
`/teach` turns a correction into a rule for future RFPs. The engineer picks the stage, writes When and Then, picks the scope, previews the rule and confirms it. The server refuses rules that break the rule book.

## Design
- `project/C03-ChatAndRules.dc.html` (rule builder, preview card, outcomes).
- `project/Review-ChatTeach.dc.html` (S06.12 chat teach mode, two panes).
- `project/Review-ChangeClass.dc.html` (S06.4): the change dialog's "Teach a rule" opens this builder prefilled.

## Route
None.

## Build
1. Teach mode widens the chat to two panes (about 840 wide): messages on the left, `Rule builder` (`aria-label="Rule builder"`) on the right. On narrow screens the panes stack.
2. Rule builder fields:
   - "Stage you are teaching" select. Default from the screen context. S06 section map: 1 → Step 1; 2, 3, 7 → Step 2; 4, 5 → Step 3; 6, 8 → Steps 4 and 5; 9 → Step 7. Step 6 is listed but disabled, with the text "Step 6 cannot be taught: it follows the rule book and the rate tables. Change rates in Admin, Rates."
   - Rule-type pills for the chosen stage (from the API).
   - "When" and "Then" inputs; placeholders come with the rule type.
   - "Scope": All RFPs, one option per published emirate manual (the design shows "Dubai manual only" and "Abu Dhabi manual only"; load the list, because S11 can add emirates), "This development only" (RFP screens only).
   - Checkbox "Also correct this RFP now", on by default, RFP screens only.
   - Button "Preview rule in chat". Footer: "A confirmed rule applies from the next RFP. You only decide something when it conflicts with an active rule."
3. Preview card "Rule to confirm" in the messages, with "Confirm rule" and "Edit" (Edit returns to the builder with the values kept).
4. Outcomes, **decided by the server**, not by matching words in the browser (the design's mock checks for "internal capture" or "PHG"; do not copy that):
   - Saved: "Saved as rule {id} v{version}. It applies from the next RFP." and a link "Open in Rule history" (`/admin/rules/history?rule={id}`).
   - Invariant refused: show the server message. Design text: "Refused. This would override a rule-book invariant (internal capture is never applied; the Peak Hour Generator never governs). Nothing was saved. Use /correct to change this RFP only."
   - Conflict with an active rule: until Q2 is answered, show "This rule conflicts with an active rule, {id}. It is listed under Admin, Rules, Open conflicts." with a link to `/admin/rules?tab=conflicts`. C05 replaces this if Q2 is decided in favour of deciding in the chat.
5. `openTeach(prefill)` on the chat context, used by the S06 change dialog: opens the chat in teach mode with stage, rule type, When and Then filled in.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/types?stage={stage}` | Rule types with When/Then placeholders |
| GET | `/manuals` | Published emirate manuals for the scope list |
| POST | `/rules` | `{ stage, type, when, then, scope, alsoCorrectRfpId? }` → 201 `{ id, version }`; 422 `INVARIANT_REFUSED`; 409 `RULE_CONFLICT` with the active rule |

## Mock data
Invented: types "Wording maps to class" (Step 3), "Preferred quantity source" (Steps 4 and 5); saved rule `R-900 v1`; one active rule `R-901` for the conflict outcome.

## States
- Types or manuals loading: select and pills show skeletons; Preview disabled.
- Confirm running: busy button, card read-only.
- Network error on confirm: `Alert` in the card, values kept.

## Validation
- When and Then required: "Fill When and Then first." (design text), shown next to the fields.
- Step 6 cannot be selected.
- Limit When and Then to 500 characters each.

## Accessibility
- Entering teach mode moves focus to the stage select; leaving returns it to the input.
- The disabled Step 6 option's reason is visible text, not only a tooltip.
- Scope is a radio group with a legend.

## Tests
- S06.12: `/teach` opens two panes; stage defaults from the section (section 5 → Step 3).
- Step 6 disabled with its reason.
- Empty When/Then → "Fill When and Then first."
- Confirm → saved message and Rule history link.
- 422 → refusal message; 409 → conflict message and link.
- `openTeach` prefill from the S06.4 example fills stage, type, When and Then.

## Out of scope
- The conflict card with its decisions (C05, blocked by Q2).
- Rule management screens (S16, S17).

## Done
- [ ] README §5 checklist
