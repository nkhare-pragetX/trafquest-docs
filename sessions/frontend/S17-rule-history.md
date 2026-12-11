# S17 Rule history

**Branch:** `feature/fe-s17-rule-history` · **Depends on:** S16 · **Status:** see [README](README.md) §2

## Goal
An audit trail of every rule event, each rule's versions, a comparison between versions, restore of an old version, and where a rule was applied.

## Design
| Case | File | State |
|---|---|---|
| S17 | `project/RuleHistory.dc.html` | Event log and versions panel |
| S17.1 | `project/RuleHistory-Compare.dc.html` | Compare v1 with v3 |

## Route
`/admin/rules/history?rule=<id>&stage=&action=&q=`. Linked from C01 "Set by rule", C03c "Open in Rule history", S06 section 5, S16.

## Build
`src/pages/admin/rule-history/RuleHistoryPage.jsx`:
- Filters: stage, action, search. In the URL.
- Event log table: When | Rule | Action | User | From RFP (link to that RFP).
- Versions panel for the selected rule: list of versions with text and scope.
- S17.1 Compare: "From" and "To" selects; a side-by-side or inline diff, with text markers for added and removed words.
- "Restore as new version" on an old version (confirm).
- "Where applied": RFPs the rule changed, with links.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules/events?ruleId=&stage=&action=&q=&page=` | Event log |
| GET | `/rules/{id}/versions` | Versions |
| POST | `/rules/{id}/versions/{v}/restore` | New version |
| GET | `/rules/{id}/applications` | Where applied |

## Mock data
Invented rule `R-900` with versions v1–v3, eight events, three RFPs where applied.

## States
Loading, empty ("No events match these filters."), error; restore busy; compare with the same version selected shows "Pick two different versions."

## Validation
From and To must differ.

## Accessibility
Diff uses `<ins>` and `<del>` with visible text labels; event table has a caption.

## Tests
Filters update the URL; `?rule=` selects the rule; S17.1 compare shows the diff; restore confirm posts; where-applied links.

## Out of scope
Editing rules (S16 and C03c).

## Done
- [ ] README §5 checklist
