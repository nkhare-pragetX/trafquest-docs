# S02a RFP workspace: list

**Branch:** `feature/fe-s02a-workspace-list` · **Depends on:** F05, C03a · **Status:** see [README](README.md) §2

## Goal
The home screen after sign-in: every RFP in one table with its status, and one clear next action per row. Engineers also export audit logs from here.

## Design
| Case | File | State |
|---|---|---|
| S02 | `project/Workspace.dc.html` | All RFPs table (intake area is S02b) |
| S02.4 | `project/Workspace-Studies.dc.html` | Ready and drafted studies |
| S02.5 | `project/Workspace-Export.dc.html` | Export audit logs |

## Route
`/rfps`. Filter, search and page live in the URL query (`?status=needs-input&q=marsa`) so they survive reload and back.

## Build
`src/pages/workspace/WorkspacePage.jsx` (S02b adds the intake panel above the table):
- Heading "All RFPs". Filter pills by status (one per status below, plus "All") with counts. Search by RFP reference or development name.
- Table columns: Select (checkbox) | RFP | Development | Status | Governing trips | Level | Open flags | Open | More.
  - Governing trips: number and period, for example "PM 527". Blank until calculated.
  - Open: the action for the status:

    | Status | Action | Goes to |
    |---|---|---|
    | Extracting | Progress view | `/rfps/:id/progress` (S03) |
    | Extraction failed | Retry extraction | posts a retry, then S03 |
    | Needs input | Resolve | `/rfps/:id/needs-input` (S04) |
    | Awaiting review | Review | `/rfps/:id/review` (S06) |
    | Generation failed | Retry generation | posts a retry, then S07 |
    | Ready for approval | Output | `/rfps/:id/output` (S08) |
    | Drafted | Open study | `/rfps/:id/output` (S08) |
    | Closed | Record | `/rfps/:id/closed` (S05) |
- S02.4: "Ready for approval" and "Drafted" rows as above.
- S02.5: select rows, bulk button "Export audit logs ({n})". Row "More" menu (F03 `Menu`) → "Export audit log", which asks: "Frozen snapshot" (as approved) or "Working copy" (current state). Exports download a file from the API.
- Statuses refresh: poll the list every 15 seconds while any row is Extracting or generating, and stop when none are.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps?status=&q=&page=&pageSize=` | Rows `{ id, reference, development, status, governing: { trips, period } \| null, level \| null, openFlags }`, counts per status, total |
| POST | `/rfps/{id}/extraction/retry` | Retry extraction |
| POST | `/rfps/{id}/generation/retry` | Retry generation |
| POST | `/rfps/audit-logs/export` | `{ rfpIds, variant: 'snapshot' \| 'working' }` → file download |

## Mock data
12 invented RFPs covering every status, references `RFP-0000-001`…, invented development names. At least one row each with no governing value and with open flags.

## States
- Loading: table skeleton (5 rows).
- Empty (no RFPs at all): "No RFPs yet. Create one with New RFP above." (points to S02b).
- Empty filter result: "No RFPs match these filters." with "Clear filters".
- Error: `ErrorState` in place of the table.
- Retry running: the row's action is busy; on error a toast with the message.
- Export running: bulk button busy; on error `Alert` above the table.

## Validation
Bulk export disabled with zero rows selected.

## Accessibility
- Table has a caption (visually hidden) "All RFPs".
- Row checkboxes are labelled "Select {reference}"; a header checkbox selects the visible rows.
- Status is text in a badge, not colour only.
- Action links have names that include the RFP, for example "Review RFP-0000-001" (visually hidden suffix).

## Tests
- Each status shows its action and link target.
- Filter pills and search update the URL and the rows.
- S02.5: select two rows → "Export audit logs (2)"; More → Export asks snapshot or working copy and posts the right body.
- Polling starts with an Extracting row and stops without one (fake timers).
- Loading, empty, filtered-empty and error states.

## Out of scope
Intake (S02b). Deleting RFPs (not in the design).

## Done
- [ ] README §5 checklist
