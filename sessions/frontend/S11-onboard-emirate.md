# S11 Onboard an emirate

**Branch:** `feature/fe-s11-onboard-emirate` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q6:** the design no longer says "notified". S11.4 now reads "{emirate} is live. 2 RFPs flagged "no default manual" for {emirate} were recalculated." This is an in-app change only (no email), which matches the FRD ("resumes its waiting RFPs", AC-AD-05). Proposed as resolved in README §4.

## Goal
Add a new emirate's manual from a workbook so RFPs for plots in that emirate can be calculated, with no code change. If the emirate's calculation method differs from Dubai and Abu Dhabi, it is a change request and cannot be onboarded here.

## Design
| Case | File | State |
|---|---|---|
| S11 | `project/AdminOnboard.dc.html` | Three numbered sections, nothing uploaded |
| S11.1 | `project/AdminOnboard-DiffMethod.dc.html` | Different method: change request |
| S11.2 | `project/AdminOnboard-SchemaErrors.dc.html` | Workbook rejected |
| S11.3 | `project/AdminOnboard-Valid.dc.html` | Workbook valid |
| S11.4 | `project/AdminOnboard-Live.dc.html` | Emirate live |

## Route
`/admin/emirates`. Optional `?emirate=` preselects one (link from S04.6).

## Build
`src/pages/admin/onboard/OnboardPage.jsx`. `<h1>` "Onboard an emirate" and the intro "Self-service onboarding works only when the emirate uses the same calculation method as Dubai and Abu Dhabi. A different method is a change request." One page with three numbered sections (not a stepper):
1. **"Emirate and method"**
   - "Emirate" select with the emirates that are not live yet (design: Ajman, Umm Al Quwain, Fujairah), and the help text "Emirates with no default manual. Dubai and Abu Dhabi are live; Sharjah uses the Dubai manual, and Ras Al Khaimah uses the Abu Dhabi manual (Al Ain non-CBD rates) with its own study levels. Al Ain and Al Dhafra are regions of Abu Dhabi."
   - "Same calculation method (rate per unit, In/Out split, governing peak)?" select "Yes" / "No".
   - S11.1 (No): alert "Not possible here: a different calculation method is a change request. Raise it with PragetX." Sections 2 and 3 are hidden. Nothing is created or sent.
2. **"Upload the workbook and study levels"** (only when Yes): "Upload rate workbook" and "Upload study levels" (XLSX), each showing its file name once chosen.
3. **"Check and go live"**: "Check workbook". Without both files: "Upload both files first."
   - S11.2 rejected: alert "Workbook rejected. Column errors: {errors}. Fix the file and upload it again." (design example: "Out" missing in sheet Weekday, column O; class code 112 repeated at row 41), and "Upload corrected workbook". Nothing goes live.
   - S11.3 valid: "Schema valid: {n} classes, weekday and weekend rates, study levels found." and "Set {emirate} live".
   - S11.4 live: status "{emirate} is live. {n} RFPs flagged "no default manual" for {emirate} were recalculated." Link to the new manual in S10 (Rates).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/manuals/onboarding/emirates` | Emirates not live yet |
| POST | `/manuals/onboarding` | `{ emirate }` → onboarding ID (only for the same method) |
| POST | `/manuals/onboarding/{id}/files` | multipart, `kind=workbook\|levels` |
| POST | `/manuals/onboarding/{id}/check` | → `{ valid, errors[] (sheet, row, column, message), summary: { classes } }` |
| POST | `/manuals/onboarding/{id}/go-live` | → published manual, count of RFPs flagged no default manual that were recalculated |

**Backend contract (backend README §6):** `POST /manuals/onboarding` sends `{ emirateId, methodMatches, sameMethodAsManualId?, authorityName? }`; "No" also posts and saves a change request. `check` returns 202; poll `GET /manuals/onboarding/{id}`. The levels file is a sheet with `Level`, `From`, `To` (BQ13). Backend: B19.

## Mock data
Invented emirate from the not-live list; invented file names; a rejected check with two column errors; a valid check with an invented class count; 2 RFPs flagged no default manual recalculated.

## States
- Emirate list loading and error.
- Upload, check and go-live busy and error.
- Leaving mid-way: the onboarding is kept as a draft (confirm with the backend) and the page offers "Continue onboarding {emirate}".

## Validation
- Emirate and method answer required; "No" stops here.
- Both files required before "Check workbook"; XLSX only; size limit from the backend.

## Accessibility
- Each numbered section has a heading; the method question is a labelled select.
- Rejected and change-request messages use `role="alert"`; the live message uses `role="status"`.

## Tests
One test per case: S11 (both upload buttons, check without files shows "Upload both files first."); S11.1 alert and no upload section; S11.2 rejection text with column errors and "Upload corrected workbook"; S11.3 summary and "Set {emirate} live"; S11.4 live message.

## Built (G8)
- `?emirate=` takes the emirate code (for example `fujairah`) and preselects it until the user picks.
- The answers are posted as soon as both the emirate and the method are chosen (`POST /manuals/onboarding`); "No" saves the change request and shows the alert. Sections 2 and 3 render from `GET /manuals/onboarding/{id}`, polled every second while `check.status` is `running`.
- Rejected: the column errors are the server `message`s joined with "; ". A file that is not `.xlsx` is refused before upload with "Choose an XLSX file." (ours).
- Leaving mid-way: every emirate in the list with an open onboarding (not a change request) shows "Continue onboarding {emirate}", which posts again and gets the same onboarding with its files.
- Live: the status message links "Open the {emirate} manual in Rates" (`/admin/rates?manual={code}`, ours). The emirate leaves the select.

## Out of scope
Editing the manual after it is live (S10). Raising the change request itself (outside the platform).

## Done
- [ ] README §5 checklist
