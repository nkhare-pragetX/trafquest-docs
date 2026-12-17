# C03c Chat teach mode

**Branch:** `feature/fe-c03c-chat-teach` · **Depends on:** C03b · **Status:** see [README](README.md) §2

## Goal
`/teach` turns a correction into a rule for future RFPs. The engineer picks the stage, writes When and Then, picks the scope, previews the rule and confirms it. The server refuses rules that break the rule book.

## Design
- `project/C03-ChatAndRules.dc.html` (teach mode field table and outcomes).
- `project/Review-ChatTeach.dc.html` (S06.12 Chat teach mode, two panes); outcome messages in the `Review.dc.html` chat script.
- Prefilled openers: the change dialog's "Teach a rule" (`Review.dc.html`; the dialog is still in the markup but no case draws it any more) and "Change {id} in chat" on S16 Open conflicts (`AdminRules-Conflicts.dc.html`, S16.1). FRD FR-CM-06 still requires "Teach a rule" from a class change.

## Route
None.

## Build
1. `/teach` replies "Pick the stage and rule type in the rule builder, then fill When and Then. I will restate the rule for you to confirm." and widens the chat to two panes (about 840 wide): messages on the left, `Rule builder` (`aria-label="Rule builder"`, header "Rule builder" with a "Close" button) on the right. On narrow screens the panes stack.
2. Rule builder fields:
   - "Stage you are teaching" select: "Step 1 · Jurisdiction and location", "Step 2 · Development type", "Step 3 · Land-use matching", "Steps 4 and 5 · Quantities and ratios", "Step 6 · Calculation (rule book and rates only)" (disabled), "Step 7 · Flags". Text under it: "Step 6 cannot be taught: it follows the rule book and the rate tables. Change rates in Admin, Rates."
   - Default stage from the screen context (`stage` registered by the screen). S06 passes the step that owns the value or flag in view (the S06 screen no longer has sections, so the old section map is gone). Admin defaults in the design: Location exceptions and Onboarding → Step 1; Settings → Steps 4 and 5; Templates → Step 7; every other screen → Step 3.
   - "Rule type" pills for the chosen stage (from the API). Design types: Step 1 "Location belongs to emirate"; Step 2 "Signal sets development type"; Step 3 "Wording maps to class", "Exclude a use"; Steps 4 and 5 "Preferred quantity source", "Ratio for a missing quantity"; Step 7 "Raise a flag when". Changing the stage picks its first type.
   - "When" and "Then" inputs; placeholders come with the rule type (design example for "Wording maps to class": "Land use reads "showroom"" / "Class 116").
   - "Scope": All RFPs, one option per published emirate manual (the design shows "Dubai manual only" and "Abu Dhabi manual only"; load the list, because S11 can add emirates), "This development only" (RFP screens only).
   - Checkbox "Also correct this RFP now", on by default, RFP screens only.
   - Button "Preview rule in chat". Footer: "A confirmed rule applies from the next RFP. You only decide something when it conflicts with an active rule."
3. Preview card "Rule to confirm" in the messages: "{stage} · {rule type}: when {When}, then {Then}. Scope: {scope}." plus " It will also correct this RFP now." when the box is ticked; buttons "Confirm rule" and "Edit" on the newest card only (Edit returns to the builder with the values kept). Confirm posts "Confirm" as the user's message.
4. Outcomes, **decided by the server**, not by matching words in the browser (the design's mock checks for "internal capture" or "PHG"; do not copy that):
   - Saved: "Saved as rule {id} v{version}. It applies from the next RFP." plus, when "Also correct this RFP now" was ticked, " Also corrected on this RFP: flags from that step reopen and the RFP recalculates."; link "Open in Rule history" (`/admin/rules/history?rule={id}`). The builder closes and clears.
   - Invariant refused: show the server message. Design text: "Refused. This would override a rule-book invariant (internal capture is never applied; the Peak Hour Generator never governs). Nothing was saved. Use /correct to change this RFP only."
   - Conflict with an active rule: the C05 card in its chat form (no decisions; Q2 decided, S06.13): "Saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." and the link "Open conflicts in Rules".
5. `openTeach(prefill)` on the chat context, used by the S06 change dialog and S16 "Change {id} in chat": opens the chat in teach mode with stage, rule type, When, Then and scope filled in.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/types?stage={stage}` | Rule types with When/Then placeholders |
| GET | `/manuals` | Published emirate manuals for the scope list |
| POST | `/rules` | `{ stage, type, when, then, scope, alsoCorrectRfpId? }`; when opened from S16 "Change {id} in chat", save with `PUT /rules/{id}` `{ stage, type, when, then, scope, baseVersion }` instead (backend B16) → 201 `{ id, version }`; 422 `INVARIANT_REFUSED`; 409 `RULE_CONFLICT` with the active rule |

**Backend contract (backend README §6):** Confirm sends `whenParams`, `thenParams` and `chatMessageId`, then refetches the thread (the server writes the outcome message). "Preview rule in chat" posts `/teach` through the chat endpoint. Backend: B16, B17b.

**Built (G1):** `openTeach(prefill)` and `closeTeach()` are on the chat context; prefill is `{ stage, type, when, then, scope, alsoCorrect, ruleId, baseVersion }` (`ruleId` makes Confirm a `PUT /rules/{id}`). A typed `/teach` opens the builder when the server reply carries `card: { kind: 'teach_open' }`. Preview posts `{ text: '/teach', context, teach: { stage, type, when, then, scope, alsoCorrectRfpId?, ruleId?, baseVersion? } }` and renders the `teach_preview` card; the restatement text, overlap and refusal come from the server. Confirm sends the card's `draft` with `chatMessageId`, then refetches the thread: on 201, 409 `RULE_CONFLICT` and 422 `INVARIANT_REFUSED` the server has written "Confirm" and the outcome. After Confirm, focus moves to the outcome message. Links in a reply's `actions` (`href`) render as links; a `/teach` action with a `prefill` opens the builder. Screens register `teachStage` and, on RFP screens, `developmentId`.

## Mock data
Invented: the design's rule types and placeholders per stage (above); scopes "All RFPs", "Dubai manual only", "Abu Dhabi manual only", "This development only"; saved rule `R-900 v1`; one active rule `R-901` for the conflict outcome.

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
- Scope is a labelled select (as in the design).

## Tests
- S06.12: two panes with stage "Step 3 · Land-use matching", type "Wording maps to class", When, Then and scope "Dubai manual only" filled from the prefill.
- `/teach` posts the design reply and opens the builder with the screen's default stage.
- Step 6 disabled with its reason.
- Empty When/Then → "Fill When and Then first."
- Confirm → saved message and Rule history link.
- Ticked "Also correct this RFP now" adds the sentence to the preview and the saved message.
- 422 → refusal message; 409 → C05 chat card with "Open conflicts in Rules".
- `openTeach` prefill (class change example: Step 3, "Wording maps to class", When and Then) fills the builder.

## Out of scope
- The conflict card itself (C05).
- Rule management screens (S16, S17).

## Done
- [x] README §5 checklist
