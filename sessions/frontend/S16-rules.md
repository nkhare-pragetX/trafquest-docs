# S16 Rules and open conflicts

**Branch:** `feature/fe-s16-rules` · **Depends on:** S09, C03c (and C05 for the conflicts tab) · **Status:** see [README](README.md) §2

## Goal
Everyone can see the rules taught through the chat, edit or retire them, restore retired ones, and decide open conflicts between rules. Open conflicts is the only place a conflict is decided (FRD A2).

## Design
| Case | File | State |
|---|---|---|
| S16 | `project/AdminRules.dc.html` | Active rules |
| S16.1 | `project/AdminRules-Conflicts.dc.html` | Open conflicts |
| S16.2 | `project/AdminRules-Retired.dc.html` | Retired rules |

## Route
`/admin/rules?tab=active|conflicts|retired`; `&conflict=<id>` opens that conflict (link from the chat, C03c).

## Build
`src/pages/admin/rules/RulesPage.jsx`. `<h1>` "Rules" and the intro "Rules taught with /teach in the chat. A confirmed rule applies from the next RFP. Only a conflict with an active rule waits for a decision, and anyone can make it."
- Tabs with counts: "Active ({n})", "Open conflicts ({n})", "Retired ({n})", and the link "Open rule history" (S17).
- **Active and Retired tabs** (S16, S16.2):
  - "Search rules" (matches ID, text and stage).
  - Table "Rule | Stage | Scope | Taught by | Version | Used on | Actions". Rule is "{id} {text}" (for example "R-0xx Land use reads "…" → class 116"); Version "v{n}"; Used on "{n} RFPs".
  - Actions: "History" (S17 at that rule), "Edit" (opens the chat rule builder prefilled, C03c), "Retire" on active rows or "Restore" on retired rows.
  - Retire toast: "{id} retired as v{n}." Restore runs the rule checks first; toast "{id} restored after the rule checks passed as v{n}." A restore that clashes with an active rule becomes an open conflict instead (FRD A2).
  - Note under the table: "Edit opens the rule builder in the chat, prefilled; saving creates a new version and runs the same checks as a new rule. Retire and restore are recorded in Rule history."
  - Empty: "No rules in this view."
- **Open conflicts tab** (S16.1): one card (C05) per conflict:
  - Title (for example "Serviced residences: two rules give different classes").
  - Two columns: "New: {id}" with text and "Taught by {initials} on {date}, from {RFP}"; "Active: {id} v{n}" with text and "Taught by {initials}, used on {n} RFPs".
  - Text "Left open in the chat on {date}. While it is open, matching uses the active rule. Change in chat opens the rule builder with {id} loaded; saving it runs the conflict check again."
  - Buttons "Keep existing", "Replace with new", "Narrow new rule", "Change {id} in chat", "Delete {id}".
  - Delete asks inline: "Delete {id}? It was never active, so no RFP used it. The deletion is recorded in Rule history." with "Cancel" and "Delete rule".
  - Outcome toasts: Keep "Kept {old}. {new} was not saved."; Replace "{new} v1 active from the next RFP; {old} retired."; Narrow "{new} v1 active from the next RFP, narrowed so it no longer overlaps {old}."; Delete "{new} deleted. {old} stays active. Recorded in Rule history." The card closes and the tab count drops.
  - Empty: "No open conflicts."
  - The FRD card also lists the RFPs where the active rule applied; the design shows only the count. Show the count and link to S17 for the list.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules?status=active\|retired&q=` | Rules with tab counts |
| POST | `/rules/{id}/retire` | `{ baseVersion }` → new version |
| POST | `/rules/{id}/restore` | → new version; 409 `RULE_CONFLICT` → open conflict |
| GET | `/rules/conflicts` | Shared with C05 |
| POST | `/rules/conflicts/{conflictId}/decision` | `{ action: keep\|replace\|narrow\|delete }` (shared with C05); delete refused for a rule that has been active |

**Backend contract (backend README §6):** Restore sends `{ baseVersion }`. Narrow sends `scope`, chosen from the conflict's `narrowOptions`; hide Narrow when there are none (BQ19). Retiring the active side of an open conflict is refused until it is decided. Toast texts come from the response `message`. Backend: B16.

## Mock data
Invented: 6 active rules across stages, 1 retired, 1 open conflict, in the design's shape (ID, stage, text, scope, author initials, version, used count). Initials and RFP numbers invented.

## States
Per tab loading, empty ("No rules in this view." / "No open conflicts."), error; action busy; 409 reload.

## Validation
Delete confirm inline before deleting a never-active rule.

## Accessibility
Tabs pattern; action buttons named with the rule ID ("Retire R-0xx"); the inline delete confirm is `role="alert"` and takes focus.

## Tests
- Tab counts and switching; search filters by ID, text and stage.
- Retire and Restore post and show their toasts; a restore conflict moves the rule to Open conflicts.
- Edit opens the rule builder with the rule.
- S16.1: card shows both rules; each action posts and shows its outcome; Delete needs the inline confirm; `&conflict=` opens that conflict.
- S16.2: retired rows show "Restore".

## As built (G10)
- Edit shows on active rows only: the backend refuses an edit of a retired rule ("Restore {code} before editing it.").
- A restore that clashes (409 `RULE_CONFLICT` with `conflictId`) switches to Open conflicts with `&conflict=<id>`, shows the server message, and focuses that card.
- Under each conflict card, "Where {code} applied" links to S17 for the RFP list.

## Out of scope
Version history (S17).

## Done
- [x] README §5 checklist
