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
- **Closed after approval** (BQ33, 16 December 2026; texts ours): when `GET /rfps/{id}/output` has `approval`, add a card "Approved before closing" with "Approved by {user} · {date}" and the links "Download TG sheet", "Download proposal", "Download cover email" (`GET /rfps/{id}/output/files/{kind}`). Its export stays a frozen snapshot.
- No export button on this screen in the design; the audit log of a closed RFP is exported from S02a (frozen snapshot).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}` | Summary incl. `closed: { reason, by, at }` and `documentCount` |
| GET | `/rfps/{id}/output` | Only its `approval` (null when never approved), for the closed-after-approval card (BQ33) |
| GET | `/rfps/{id}/output/files/{kind}` | Downloads of an RFP closed after approval |

## Mock data
Invented: RFP "Example Logistics Yard", reason "Emirate has no default manual; client did not want a non-default manual." (shape of the design text), closed by `engineer@example.test`, 4 files kept.

## States
Loading skeleton; 404 error state; RFP not closed → redirect to its current screen.

## Validation
None.

## Accessibility
Date in a `<time>` element.

## Tests
- An RFP closed after approval shows "Approved before closing" with the three downloads; one never approved does not.
Renders reason, closed by and "{n} files kept"; the revision link carries the RFP ID; a not-closed RFP redirects.

## Out of scope
Reopening a closed RFP in place (the design uses a revision). A document list (the design shows only the count).

## Build decisions (G3)
- `GET /rfps/{id}/output` answering 409 `WRONG_STATUS` means the RFP never had an output, so no approval card; any other error shows an `Alert`.
- The three downloads are plain links to `/rfps/{id}/output/files/{kind}`.
- S02b "Revision or re-quote" reads `?from={rfpId}` and preselects that RFP's development; the prior study keeps its default.
- The Output mock returns only `rfpId`, `version`, `revision`, `status` and `approval` until S08a builds the rest.

## Done
- [x] README §5 checklist
