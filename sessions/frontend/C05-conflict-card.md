# C05 Conflict card

**Branch:** `feature/fe-c05-conflict-card` · **Depends on:** C03c · **Status:** see [README](README.md) §2

> **Q2 decided** (README §4): the design now matches the FRD. In the chat the card only reports the clash and links to Admin, Rules, Open conflicts (S06.13); conflicts are decided only on S16 (FR-CL-09, FR-CL-11).

## Goal
When a new rule clashes with an active rule, show both side by side. In the chat, say it was saved as Conflict open and link to where it is decided. On S16 Open conflicts, let the user decide.

## Design
- `project/C03-ChatAndRules.dc.html` (C05 conflict card, chat form).
- `project/Review-ChatConflict.dc.html` (S06.13 Chat rule conflict).
- `project/AdminRules-Conflicts.dc.html` (S16.1 Open conflicts, decision form).
- The board's note still says "On S16 it drops Decide later"; no screen shows Decide later any more. Ignore it.

## Route
None. The chat link goes to `/admin/rules?tab=conflicts&conflict={conflictId}` (FRD: opens that conflict selected).

## Build
`src/components/ConflictCard/` with two variants:
- **Chat** (`variant="chat"`), inside the message list:
  - Heading "This rule conflicts with an active rule".
  - Two columns: "Your new rule" (rule text; "Scope: {scope}") and "{id} (active)" (rule text; "Taught by {name}, {date} · applied on {n} RFPs").
  - Line "Saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." and the link "Open conflicts in Rules".
  - No decision buttons.
- **Rules** (`variant="rules"`), on S16:
  - Title from the server (design example: "{topic}: two rules give different classes").
  - Two columns: "New: {id}" (rule text; "Taught by {name} on {date}, from {RFP id}") and "Active: {id} v{version}" (rule text; "Taught by {name}, used on {n} RFPs").
  - Note: "Left open in the chat on {date}. While it is open, matching uses the active rule. Change in chat opens the rule builder with {new id} loaded; saving it runs the conflict check again."
  - Buttons: "Keep existing", "Replace with new", "Narrow new rule", "Change {new id} in chat", "Delete {new id}".
  - "Change {new id} in chat" calls C03c `openTeach` with the new rule loaded (stage, type, When, Then, scope).
  - "Delete {new id}": inline confirm, `role="alert"`, "Delete {new id}? It was never active, so no RFP used it. The deletion is recorded in Rule history." with "Cancel" and "Delete rule".
  - "Replace with new" retires a rule another user may have taught. Ask first: "Retire {id}, taught by {name}? It stops applying from the next RFP." (ours, not in the design).
  - Outcome text from the server, shown as a toast by S16. Design texts: Keep "Kept {old}. {new} was not saved."; Replace "{new} v1 active from the next RFP; {old} retired."; Narrow "{new} v1 active from the next RFP, narrowed so it no longer overlaps {old}."; Delete "{new} deleted. {old} stays active. Recorded in Rule history."

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/conflicts` | Open conflicts (S16) |
| POST | `/rules/conflicts/{conflictId}/decision` | `{ action: 'keep' \| 'replace' \| 'narrow' \| 'delete' }` → outcome text and updated rules |

The chat variant needs no call: the C03c `POST /rules` 409 `RULE_CONFLICT` response carries both rules and the `conflictId`.

**Backend contract (backend README §6):** Conflicts add `narrowOptions` and `canDelete`; an already decided conflict returns 409 `VERSION_CONFLICT`. Backend: B16.

**Built (G1):** `<ConflictCard variant="chat" conflictId newRule activeRule />` takes the chat reply's `card` (`kind: 'rule_conflict'`) as props; the chat renders it in place of the reply text and its link action. `<ConflictCard variant="rules" conflict onDecided />` takes one `GET /rules/conflicts` item; `onDecided(result)` gives S16 `result.message` for its toast. Narrow is hidden when `narrowOptions` is empty, posts the only option at once, and shows a "Narrow {new id} to" select when there are several. Delete is shown only when `canDelete`. The Replace confirm button reads "Retire {old id}". "Change {new id} in chat" calls `openTeach` with `ruleId` and `baseVersion` (the rule's `lockVersion`), so Confirm saves with `PUT /rules/{id}`. A decision refetches the `['rules']` queries, including after a 409.

## Mock data
Invented: new rule `R-900` "Any unit with serviced apartments maps to 000", scope "Dubai manual only", taught by "A. Colleague" on 1 November 2026 from `RFP-0000-001`; active rule `R-901` v3 "Any unit with hotel services maps to 000", taught by "B. Colleague", applied on 12 RFPs.

## States
- Decision running: all actions disabled, the chosen one busy.
- Error: `Alert` in the card; actions enabled again.
- Already decided by someone else (409): "Someone else already decided this conflict." and refresh.

## Validation
Delete and Replace need their confirm.

## Accessibility
- The two columns are a list or a table with headers, so screen readers hear which rule is which.
- The inline Delete confirm moves focus to "Delete rule"; Cancel returns focus to "Delete {new id}".

## Tests
- S06.13: chat variant shows both rules, the "Saved as Conflict open …" line and the link to `/admin/rules?tab=conflicts&conflict=…`; no decision buttons.
- S16.1: rules variant shows the title, both columns, the note and the five buttons.
- Replace asks for confirmation before posting; Delete shows the inline confirm.
- Each action posts the right body and shows the outcome.
- "Change … in chat" calls `openTeach` with the new rule.
- 409 message.

## Out of scope
The S16 screen itself.

## Done
- [x] README §5 checklist
