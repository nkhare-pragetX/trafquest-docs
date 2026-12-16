# S07 Generating outputs

**Branch:** `feature/fe-s07-generating` · **Depends on:** S06d · **Status:** **Withdrawn** (README §2)

> **Withdrawn (FRD 1.1).** FRD 1.1 has no S07 Generating screen. Proceed returns 202 and the engineer lands on Output (S08). Generation progress, retries, failure with Retry and Cancel are shown on the Output screen (FRD 1.1 E14, S08.7, AC-OP-04); the work moves to S08a (TG sheet and cover email generation) and S08b (proposal generation). `GET /rfps/{id}/generation` and `/generation/retry` are dropped. Do not build this session. The text below is kept for history only.

> **Q11 (historical)** (README §4): the design has **no S07 board**. The S00 screen map says S07 "has no blue card in Miro: it is a status view of a back-end step", and S06 "Proceed to output" now links straight to `Output.dc.html`; proposal generation progress is drawn on S08.7. The FRD still lists S07 Generating (S07.1 retrying, S07.2 failed). Do not start this session until Q11 says whether S07 is a screen. If it is, build it from the FRD as below, reusing the S04 progress layout; if not (the design's answer), remove this file and its route.

## Goal
After the engineer proceeds, show the platform checking the gate again, freezing the snapshot and generating the outputs, including retries and failure (FRD; no design).

## Design
None. The old design files `Generating.dc.html`, `Generating-Retrying.dc.html` and `Generating-Failed.dc.html` were removed from the design.

## Route
`/rfps/:rfpId/generating`.

## Build
`src/pages/generating/GeneratingPage.jsx`:
- `PageHeader` as S04 (Processing).
- F02 `StepList` with four steps (names from the FRD; no design): gate re-check, freeze the snapshot, audit and learning record, generate outputs.
- S07.1: the generate step shows "Retrying: attempt {n} of {max}".
- S07.2: `Alert` "Generation failed after {max} attempts." with the reason and "Retry generation"; link back to the workspace.
- Poll every 3 seconds while running. Done → go to S08 with a status message (same rule as S04).
- If the gate re-check fails here, go back to S06 with the S06.9 banner.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/generation` | `{ status, steps, attempt, maxAttempts, error? }` |
| POST | `/rfps/{id}/generation/retry` | Retry |

## Mock data
Three sequences: success; retry at attempt 2 then success; fail after 3 attempts.

## States
As S04 (loading, 404, poll error with backoff, wrong status redirect).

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
