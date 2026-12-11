# S07 Generating outputs

**Branch:** `feature/fe-s07-generating` · **Depends on:** S06e · **Status:** see [README](README.md) §2

## Goal
After the engineer proceeds, show the platform checking the gate again, freezing the snapshot and generating the outputs, including retries and failure.

## Design
| Case | File | State |
|---|---|---|
| S07 | `project/Generating.dc.html` | Four steps running |
| S07.1 | `project/Generating-Retrying.dc.html` | Retrying generation (attempt 2 of 3) |
| S07.2 | `project/Generating-Failed.dc.html` | Generation failed after 3 attempts |

## Route
`/rfps/:rfpId/generating`.

## Build
`src/pages/generating/GeneratingPage.jsx`:
- `PageHeader` as S03.
- F02 `StepList` with four steps (copy names and descriptions from the design): gate re-check, freeze the snapshot, audit and learning record, generate outputs.
- S07.1: the generate step shows "Retrying: attempt {n} of {max}".
- S07.2: `Alert` "Generation failed after {max} attempts." with the reason and "Retry generation"; link back to the workspace.
- Poll every 3 seconds while running. Done → go to S08 with a status message (same rule as S03).
- If the gate re-check fails here, go back to S06 with the S06.9 banner.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/generation` | `{ status, steps, attempt, maxAttempts, error? }` |
| POST | `/rfps/{id}/generation/retry` | Retry (shared with S02a) |

## Mock data
Three sequences: success; retry at attempt 2 then success; fail after 3 attempts.

## States
As S03 (loading, 404, poll error with backoff, wrong status redirect).

## Validation
None.

## Accessibility
One `role="status"` line for progress; failure as `role="alert"`.

## Tests
S07 success → S08; S07.1 shows "attempt 2 of 3"; S07.2 alert and retry; gate failure → S06 with banner.

## Out of scope
Cancelling generation (not in the design for this screen).

## Done
- [ ] README §5 checklist
