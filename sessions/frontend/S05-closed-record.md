# S05 Closed record

**Branch:** `feature/fe-s05-closed-record` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
A read-only record of an RFP that was closed as not quotable: why, by whom, and how many documents it kept. A revision can re-quote it.

## Design
| Case | File | State |
|---|---|---|
| S05 | `project/ClosedRecord.dc.html` | S05 Closed RFP record |

## Route
`/rfps/:rfpId/closed`.

## Build
`src/pages/closed/ClosedRecordPage.jsx`:
- Back link "Back to workspace".
- `PageHeader`: `<h1>` RFP name; meta "{reference} · [Closed] · Read-only".
- Card "Closed as not quotable" with three rows: "Reason (audited)"; "Closed by" ("{user} · {date}"); "Documents" ("{n} files kept").
- Link "Start a revision to re-quote": goes to S02b "Revision or re-quote" with the development preselected (`/rfps?intake=revision&from={rfpId}`).
- No export button on this screen in the design; the audit log of a closed RFP is exported from S02a (frozen snapshot).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}` | Summary incl. `closed: { reason, by, at }` and `documentCount` |

## Mock data
Invented: RFP "Example Logistics Yard", reason "Emirate has no default manual; client did not want a non-default manual." (shape of the design text), closed by `engineer@example.test`, 4 files kept.

## States
Loading skeleton; 404 error state; RFP not closed → redirect to its current screen.

## Validation
None.

## Accessibility
Date in a `<time>` element.

## Tests
Renders reason, closed by and "{n} files kept"; the revision link carries the RFP ID; a not-closed RFP redirects.

## Out of scope
Reopening a closed RFP in place (the design uses a revision). A document list (the design shows only the count).

## Done
- [ ] README §5 checklist
