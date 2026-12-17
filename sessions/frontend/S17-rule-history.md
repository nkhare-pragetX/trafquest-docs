# S17 Rule history

**Branch:** `feature/fe-s17-rule-history` · **Depends on:** S16 · **Status:** see [README](README.md) §2

## Goal
An audit trail of every rule event, each rule's versions, a comparison between two versions, restore of an old version, and where a version was applied. Versions are only added, never overwritten.

## Design
| Case | File | State |
|---|---|---|
| S17 | `project/RuleHistory.dc.html` | Event log and versions panel |
| S17.1 | `project/RuleHistory-Compare.dc.html` | Compare v1 with v3 |

## Route
`/admin/rules/history?rule=<id>&v=<n>&from=&to=&stage=&action=&q=`. Linked from C01 "Set by rule", C03c "Open in Rule history", S06, S12, S13, S16.

## Build
`src/pages/admin/rule-history/RuleHistoryPage.jsx`. `<h1>` "Rule history" and the intro "Every change to every rule. Versions are only added, never overwritten; restoring an old version creates a new one and runs the same checks as a new rule."
- **Filters** (in the URL): "Stage" pills "All", "Step 1", "Step 3", "Steps 4 and 5", "Step 7"; "Action" pills "All", "Created", "Edited", "Conflicts" (events "Conflict left open"), "Retired", "Restored"; search "Rule, user or RFP".
- **Event log** table "When | Rule | Action | User | From RFP". Rule is a button "{id} v{n}" that selects the rule, with a one-line note under it (for example "Scope widened from Dubai manual only to All RFPs"); Action is a tag; From RFP links to that RFP ("-" when none). Empty: "No changes match these filters."
- **Versions panel** for the selected rule: `<h2>` "{id} versions" and "Pick two versions to compare." One row per version: "v{n}", "{initials}, {date}", status tag ("Active", "Retired", "Conflict open"), "From" and "To" buttons (pressed state), and "Restore as new version" on every version except the latest. Default compare: the latest version against the one before.
- **Compare** (S17.1): table "Field | v{from} | v{to}" with rows "When", "Then", "Scope", "Status"; a changed field is marked with text as well as a highlight.
- **Where applied**: "Where v{to} was applied", one line per RFP and field ("RFP-… · {field}"), each a link to that RFP field (FRD AC-RU-05); empty "Not applied to any RFP yet."
- **Restore**: runs the rule checks; toast "v{old} restored as v{new}. The rule checks passed; it applies from the next RFP." A "Restored" event is added ("v{old} restored after the rule checks passed"). If the restored version clashes with an active rule, it is not activated and becomes an open conflict (FRD A2): show the conflict and link to S16 Open conflicts.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/events?ruleId=&stage=&action=&q=&page=` | Event log `{ at, ruleId, version, stage, action, user, rfp?, note }` |
| GET | `/rules/{id}/versions` | Versions `{ v, when, then, scope, status, by, at }` |
| POST | `/rules/{id}/versions/{v}/restore` | New version; 409 `RULE_CONFLICT` → conflict ID |
| GET | `/rules/{id}/versions/{v}/applications` | Where applied (RFP, field) |

**Backend contract (backend README §6):** Restore sends `{ baseVersion }`. Versions add `isCurrent`. Applications return `{ rfpId, rfpReference, valueId, fieldKey, fieldLabel, lineId, appliedAt }` (links, FQ13). Backend: B16.

## Mock data
Invented rule IDs with 1–3 versions each (one with v1–v3 where the scope widens in v3), eight events across the five actions, initials as users, a few invented RFP numbers where applied.

## States
Loading, empty ("No changes match these filters."), error; restore busy; restore conflict.

## Validation
None in the browser; restore checks run on the server.

## Accessibility
- Filter pills expose their pressed state; the event table has a caption.
- Compare marks changed fields with visible text ("Changed"), not colour only.
- From/To buttons are named with the version ("Compare from v1").

## Tests
- Filters update the URL and the table; search by rule, user or RFP; empty message.
- `?rule=` selects the rule; clicking a rule in the log selects it.
- S17.1: from v1 to v3 (Stage filter "Step 3") shows When and Scope as changed, Then and Status unchanged; Where applied lists v3's RFPs.
- Restore posts, adds the event and shows the toast; a restore conflict links to S16.
- The latest version has no "Restore as new version".

## As built (G10)
- The Stage filter also has "Step 2" (a teachable stage the design's pills leave out).
- `?rule=` takes the rule id or its code (C01 "Set by rule" links with the code); with none, the newest event's rule is shown. `v` sets the "To" version.
- Restore needs `baseVersion` and the versions list has no lock version, so the page reads the rule with `GET /rules?status=&q={code}` first. No contract change.
- Where applied links to the RFP's flags page (`/rfps/{rfpId}/review`); S06 does not take a value anchor yet.
- The log shows the first page only (shortcut: add paging when a rule history passes one page).

## Out of scope
Editing rules (S16 and C03c).

## Done
- [x] README §5 checklist
