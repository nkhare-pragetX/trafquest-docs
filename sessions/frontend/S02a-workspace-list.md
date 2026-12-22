# S02a RFP workspace: records dashboard

**Branch:** `feature/fe-s02a-workspace-list` · **Depends on:** F05, C03a · **Status:** see [README](README.md) §2

## Goal
The home screen after sign-in: every RFP in one table with its status and one clear next action per row, including approved and closed studies. Engineers also export audit logs from here.

## Design
| Case | File | State |
|---|---|---|
| S02 | `project/Workspace.dc.html` | S02 Records dashboard and upload: the "All RFPs" table (the upload area is S02b) |
| S02.4 | `project/Workspace-Studies.dc.html` | Case of S02: Studies by status (filter "Approved" selected) |
| S02.5 | `project/Workspace-Export.dc.html` | Case of S02: Export audit logs (row menu open, two rows selected) |

## Route
`/rfps`. Filter and search live in the URL query (`?status=flags_to_review&q=example`) so they survive reload and back.

## Build
`src/pages/workspace/WorkspacePage.jsx` (S02b adds the upload area above the table):
- Page heading "RFP workspace"; intro "Start a new RFP or act on an existing one. Every RFP, including approved and closed studies, stays listed here."
- Section heading "All RFPs" with the bulk button "Export audit logs ({n})".
- Filter pills with counts, in this order: "All", "Uploaded", "Processing", "Flags to review", "Generate proposal", "Approval required", "Approved", "Closed" (label + " ({count})"). Search field "Search RFP or development" (matches reference, RFP name and development).
- Table columns: Select | RFP | Development | Status | Governing trips | Level | Open flags | Open | More.
  - RFP: reference and name, for example "RFP-0000-151 Example Tower".
  - Governing trips, Level and Open flags show "-" until calculated.
  - Status (badge text) and the Open action:

    | Status (design text) | API `status` | Filter pill | Open action | Goes to |
    |---|---|---|---|---|
    | Uploaded | `uploaded` | Uploaded | Open | `/rfps/:id` (S03 Development) |
    | Processing | `processing` | Processing | Progress | `/rfps/:id/progress` (S04) |
    | Processing failed | `processing_failed` | Processing | Retry processing (button) | posts a retry, then S04 |
    | Flags to review | `flags_to_review` | Flags to review | Review flags | `/rfps/:id/review` (S06) |
    | Flags cleared: generate proposal | `generate_proposal` | Generate proposal | Output | `/rfps/:id/output?tab=proposal` (S08.1) |
    | Proposal generated: approval required | `approval_required` | Approval required | Review proposal | `/rfps/:id/output?tab=proposal` (S08.8) |
    | Proposal approved | `approved` | Approved | Open | `/rfps/:id/output` (S08.3) |
    | Closed | `closed` | Closed | Record | `/rfps/:id/closed` (S05) |

    These are the design's status texts, and since FRD 1.1 they are also the FRD statuses (README §4, Q8 resolved). Map each API `status` value to its label in one place (`src/features/rfps/status.js`).
- Retry processing: toast "{action} started for {reference}" (design: "Retry processing started for RFP-…").
- S02.5 **Export**:
  - Row "More" menu (F03 `Menu`) with one item "Export audit log" and a note under it. The export type follows the status, the user does not choose it: "Proposal approved" and "Closed" → note "Frozen snapshot"; other calculated statuses → "Working copy, not frozen"; "Uploaded", "Processing", "Processing failed" → item disabled, note "Available after processing".
  - Row toast: "Audit log for {reference} downloaded (frozen snapshot)." or "(working copy, not frozen)."
  - Select checkboxes are disabled for rows that cannot be exported. Bulk button "Export audit logs ({n})" (disabled at 0) downloads one zip; toast "{n} audit logs downloaded as one zip." and clears the selection.
- S02.4: the "Approved" filter shows the approved studies, each with "Open".
- Statuses refresh: poll the list every 15 seconds while any row is "Processing", and stop when none are.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps?status=&q=&page=&pageSize=` | Rows `{ id, reference, name, development, status, governing: { trips, period } \| null, level \| null, openFlags \| null }` and counts per status. Filter by `status`, one of the eight FRD 1.1 values (`uploaded`, `processing`, `processing_failed`, `flags_to_review`, `generate_proposal`, `approval_required`, `approved`, `closed`), which map 1:1 to the design labels. There is no `stage` field (FQ8, B21a) |
| POST | `/rfps/{id}/processing/retry` | Retry processing |
| POST | `/rfps/{id}/audit-log/export` | One file; the server picks snapshot or working copy from the status. Backend change (backend README §5–§6): returns 202 `{ exportId, jobId }`; poll `GET /exports/{exportId}` until `ready`, then download `GET /exports/{exportId}/file` (BQ5, B21b). Show "Preparing…" on the menu item meanwhile |
| POST | `/rfps/audit-logs/export` | `{ rfpIds }` → one zip. Same job flow as above (BQ5) |

**Backend contract (backend README §6):** Rows also carry `development { id, name }`, `emirate`, `revision` and `exportLabel` (`frozen_snapshot` or `working_copy`). Use `exportLabel` for the export note: a closed RFP that was never approved exports as a working copy (BQ28). Backend: B21a, B21b.

## Mock data
Nine invented RFPs, one per status in the table above (two "Proposal approved"), references `RFP-0000-1xx`, invented development names. Rows before calculation show "-" for trips, level and flags.

## States
- Loading: table skeleton (5 rows).
- Empty filter or search result: "No RFPs match this filter." (design text).
- Empty (no RFPs at all): same table area with "No RFPs yet. Upload the first one above." (not in the design; points to S02b).
- Error: `ErrorState` in place of the table.
- Retry running: the row's button is busy; on error a toast with the message.
- Export running: the menu item or bulk button is busy; on error `Alert` above the table.

## Validation
Bulk export disabled with zero rows selected; rows that cannot be exported cannot be selected.

## Accessibility
- Table has a caption (visually hidden) "All RFPs".
- Row checkboxes are labelled "Select {reference}" (design `aria-label`).
- "More" has `aria-expanded`; the menu uses `role="menu"` / `menuitem`; Escape closes it and returns focus.
- Status is text in a badge, not colour only.
- Action links have names that include the RFP, for example "Review flags RFP-0000-151" (visually hidden suffix).

## Tests
- Each status shows its badge text, action and link target (table above).
- Filter pills show counts and filter; search filters by reference, name or development; both update the URL.
- S02.4: "Approved" shows only approved rows.
- S02.5: export note per status; disabled for Uploaded/Processing rows; row export toast says snapshot or working copy; bulk with two rows posts both ids and shows the zip toast.
- Polling starts with a Processing row and stops without one (fake timers).
- Loading, empty, filtered-empty and error states.

## Out of scope
Upload and revision (S02b). Deleting RFPs (not in the design).

## Build decisions (G2)
- The "Processing" pill sends `?status=processing,processing_failed`: `status` takes a comma-separated list, and `counts` follow `q` but not `status` (backend README §6, B21a).
- One page of 200 rows (the API maximum); paging is a `shortcut:` in `src/features/rfps/queries.js`.
- Polling runs while `counts.processing > 0`, so a processing RFP hidden by the filter still refreshes the list.
- Retry processing shows the toast, then opens S04. Export downloads `GET /exports/{id}/file` through a link once the job is `ready` (polled every second).
- `Menu` items take `disabled` and `note`; each "More" is named "More {reference}". `DataTable` takes a visually hidden `caption`.

## Done
- [x] README §5 checklist
- [x] Status labels match the eight FRD 1.1 `status` values (Q8 resolved) and are written here
