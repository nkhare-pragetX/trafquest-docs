# S03 Extraction progress

**Branch:** `feature/fe-s03-progress` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
While the platform reads an RFP's documents, show which step it is on, and move the engineer on when it finishes or fails.

## Design
| Case | File | State |
|---|---|---|
| S03 | `project/Progress.dc.html` | Five steps with Done / Running / Waiting badges |

## Route
`/rfps/:rfpId/progress`.

## Build
`src/pages/progress/ProgressPage.jsx`:
- `PageHeader`: back link "Back to workspace", `<h1>` development name, meta line with RFP reference and status.
- F02 `StepList` with the five steps from the design (copy their names and descriptions), each with Done / Running / Waiting, plus Failed.
- Poll every 3 seconds while running.
- When finished, go to the screen for the new status (Needs input → S04, Awaiting review → S06) with a status message "Extraction finished." Do not jump without telling the user: show the message and a "Continue" link, and auto-move after 3 seconds only if the user has not interacted (confirm with the user; the design does not say).
- On failure: `Alert` with the reason and "Retry extraction" (same call as S02a).
- **Files not read** (FRD CR-01, CR-02; not in the design): below the steps, list every file the platform could not read with its folder path and reason (for example DWG, password protected, corrupt, hidden sheet, .xls). Show "{read} files read, {notRead} not read". Never hide this list.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/extraction` | `{ status, steps: [{ key, name, state, detail? }], files: { read, notRead: [{ fileName, folderPath, reason }] }, error? }` |
| POST | `/rfps/{id}/extraction/retry` | Retry |

## Mock data
A sequence that advances one step per poll and ends in Awaiting review; a variant that fails at step 3.

## States
- Loading: step skeleton.
- RFP not found (404): `ErrorState` "This RFP does not exist." with a link to the workspace.
- Poll error: keep the last steps, show "Connection lost. Retrying…" in a status line; keep polling with backoff.
- Wrong status (already past extraction): redirect to the right screen.

## Validation
None.

## Accessibility
- Step changes are announced through one `role="status"` line ("Step 3 of 5: {name}, running"), not by re-announcing the whole list.
- Badges are text.

## Tests
- Steps advance with polls (fake timers); finished → link to S06.
- Failure → alert and retry.
- Files not read: list with reasons and the read / not-read counts.
- 404 → error state.
- Status already Awaiting review → redirect.

## Out of scope
Cancelling extraction (not in the design).

## Done
- [ ] README §5 checklist
