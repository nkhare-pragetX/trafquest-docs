# S16 Rules and open conflicts

**Branch:** `feature/fe-s16-rules` · **Depends on:** S09, C03c (and C05 for the conflicts tab) · **Status:** see [README](README.md) §2

## Goal
Everyone can see the rules taught through the chat, edit or retire them, restore retired ones, and decide open conflicts between rules.

## Design
| Case | File | State |
|---|---|---|
| S16 | `project/AdminRules.dc.html` | Active rules |
| S16.1 | `project/AdminRules-Conflicts.dc.html` | Open conflicts |
| S16.2 | `project/AdminRules-Retired.dc.html` | Retired rules |

## Route
`/admin/rules?tab=active|conflicts|retired`.

## Build
`src/pages/admin/rules/RulesPage.jsx`:
- Tabs with counts: "Active ({n})", "Open conflicts ({n})", "Retired ({n})".
- Table: Rule | Stage | Scope | Taught by | Version | Used on | Actions.
  - Active: "History" (S17), "Edit" (opens the chat rule builder prefilled, C03c), "Retire" (confirm).
  - Retired: "History", "Restore" (confirm; restores as a new version).
- S16.1: one C05 conflict card per open conflict, with the S16 actions (Keep existing, Replace with new, Narrow new rule, Change in chat, Delete with inline confirm).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rules?status=active\|retired` | Rules with counts |
| POST | `/rules/{id}/retire` | `{ baseVersion }` |
| POST | `/rules/{id}/restore` | → new version |
| GET | `/rules/conflicts` | Shared with C05 |

## Mock data
Invented: 6 active rules across stages, 2 retired, 2 open conflicts.

## States
Per tab loading, empty ("No open conflicts."), error; action busy; 409 reload.

## Validation
Confirm before Retire and Restore.

## Accessibility
Tabs pattern; action buttons named with the rule ID ("Retire R-900").

## Tests
Tab counts and switching; Retire and Restore confirm and post; Edit opens the rule builder with the rule; S16.1 shows conflict cards.

## Out of scope
Version history (S17).

## Done
- [ ] README §5 checklist
