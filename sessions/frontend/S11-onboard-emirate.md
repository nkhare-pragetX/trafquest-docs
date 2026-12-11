# S11 Onboard an emirate

**Branch:** `feature/fe-s11-onboard-emirate` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q6 open** (README §4): S11.4 says waiting RFPs were "notified". The platform sends no email; confirm that this means an in-app status change only, and adjust the text.

## Goal
Add a new emirate's manual so RFPs for plots in that emirate can be calculated. If the emirate's method differs from the existing ones, it becomes a change request instead.

## Design
| Case | File | State |
|---|---|---|
| S11 | `project/AdminOnboard.dc.html` | Three-step stepper |
| S11.1 | `project/AdminOnboard-DiffMethod.dc.html` | Different method: change request |
| S11.2 | `project/AdminOnboard-SchemaErrors.dc.html` | Workbook rejected |
| S11.3 | `project/AdminOnboard-Valid.dc.html` | Workbook valid |
| S11.4 | `project/AdminOnboard-Live.dc.html` | Emirate live |

## Route
`/admin/emirates`. Optional `?emirate=` preselects one (link from S04.6).

## Build
`src/pages/admin/onboard/OnboardPage.jsx`, a three-step stepper (F02 `StepList` as navigation). Copy step names, questions and texts from the files:
1. Describe the emirate and its authority, and answer whether its method matches an existing one.
   - S11.1: a different method stops onboarding here and creates a change request (no workbook upload). Show the request summary.
2. Upload the workbook (`DropZone`, XLSX).
   - S11.2: rejected: list of schema errors (sheet, row, column, message) and "Upload a corrected workbook".
   - S11.3: valid: summary of what was read (classes, rates) and a button to go live.
3. Go live.
   - S11.4: emirate live; RFPs that were waiting for this manual move on (in-app; Q6). Link to the published manual in S10.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/manuals/onboarding` | `{ emirate, authority, sameMethodAs? }` → onboarding ID or change request |
| POST | `/manuals/onboarding/{id}/workbook` | multipart → `{ valid, errors[], summary }` |
| POST | `/manuals/onboarding/{id}/go-live` | → published manual, count of waiting RFPs released |

## Mock data
Invented emirate "Example Emirate"; a workbook with three schema errors; a valid workbook summary.

## States
- Each step busy and error.
- Leaving mid-way: the onboarding is kept as a draft (confirm with the backend) and the page offers "Continue onboarding {emirate}".

## Validation
- Step 1: emirate and authority required; method answer required.
- Step 2: XLSX only; size limit from the backend.

## Accessibility
- Stepper shows the current step with `aria-current="step"`.
- Schema errors are a table with headers; the error count is announced.

## Tests
One test per case: S11.1 change request path; S11.2 error table; S11.3 summary; S11.4 live message and link.

## Out of scope
Editing the manual after it is live (S10).

## Done
- [ ] README §5 checklist
- [ ] Q6 answer written here and the S11.4 text adjusted
