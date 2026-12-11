# S05 Closed record

**Branch:** `feature/fe-s05-closed-record` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
A read-only record of an RFP that was closed without a study: why, by whom, and which documents it had. A revision can restart it.

## Design
| Case | File | State |
|---|---|---|
| S05 | `project/ClosedRecord.dc.html` | Closed card |

## Route
`/rfps/:rfpId/closed`.

## Build
`src/pages/closed/ClosedRecordPage.jsx`:
- `PageHeader`: back link, `<h1>` development name, meta with RFP reference and "Closed" badge.
- Card with: Reason; Closed by (name and date); Documents (list; each opens the file in a new tab).
- Button "Start a revision to re-quote": goes to S02b "Revision or re-quote" with the development and prior RFP preselected (`/rfps?intake=revision&from={rfpId}`).
- "Export audit log" if the design shows it on this screen (check the file); otherwise only from S02a.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}` | Summary incl. `closed: { reason, by, at }` |
| GET | `/rfps/{id}/documents` | Document list |

## Mock data
Invented: reason "Not quotable: client did not supply the GFA", closed by "Test Engineer", 2 documents.

## States
Loading skeleton; 404 error state; RFP not closed → redirect to its current screen.

## Validation
None.

## Accessibility
Dates in a `<time>` element; document links say they open in a new tab.

## Tests
Renders reason, closed by and documents; revision button carries the RFP ID; not-closed RFP redirects.

## Out of scope
Reopening a closed RFP in place (the design uses a revision).

## Done
- [ ] README §5 checklist
