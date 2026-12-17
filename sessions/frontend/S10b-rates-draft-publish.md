# S10b Rates: add class, review and publish, import

**Branch:** `feature/fe-s10b-rates-publish` · **Depends on:** S10a · **Status:** see [README](README.md) §2

## Goal
Users add new classes, import a revised workbook, review every change in the draft and publish it as a new rate-table version. A new version applies to RFPs from then on; an approved RFP keeps the version it was calculated with (FR-AD-07).

## Design
| Case | File | State |
|---|---|---|
| S10.1 | `project/AdminRates-AddClass.dc.html` | Add a class: group, category, code, variable |
| S10.2 | `project/AdminRates-NewClass.dc.html` | New class added: fill its rates |
| S10.3 | `project/AdminRates-Review.dc.html` | Review and publish the draft |
| S10.4 | `project/AdminRates-Import.dc.html` | Import a revised workbook |

## Route
`/admin/rates` (dialogs on the same page).

## Build
1. **Add class** (S10.1), `Modal` "Add a class to {manual}", one form with four numbered parts:
   - "1. Group": pills per group ("100 Commercial Group") and "Add new group" (fields "Group no.", "Group name").
   - "2. Category": pills for the chosen group's categories ("110 Shopping Malls/Centres") and "Add new category" (fields "Category no.", "Category name").
   - "3. Class code" and "Class name". Messages under them: duplicate "Class code {code} already exists in this manual." (blocks); out of range "Code {code} is outside category {category} (codes usually start with {prefix}). Check before adding." (warning only).
   - "4. Variable": pills "{variable} · {factor}".
   - Note "Rates, splits and parking are filled in the class editor after adding." Buttons "Cancel" and "Add to draft". Errors on add: "Enter a class code and name." / "Choose an unused class code."
   - Success: toast "Class {code} added to the draft. Fill in its rates below.", the dialog closes and the new class is selected in the editor.
2. **New class** (S10.2): the S10a editor shows the new class with empty rows ("Enter In" in Out) and the status "New class in the draft. Enter the rate and the In share for all four periods, on Weekday and on Weekend ({n} of 8 rows done). It cannot be published until all are filled."
3. **Review and publish** (S10.3), `Modal` "Review draft before publishing v{n+1}":
   - Table "Class | Field | Published | Draft" with one row per changed value (fields such as "Name", "Variable", "Conversion factor", "Weekday AM peak hour rate", "Weekend PM peak hour In", parking fields, "New class").
   - Incomplete draft: alert "New class {codes} still has empty rates. Fill every period on Weekday and Weekend, then publish." and "Publish v{n+1}" disabled. The FRD also blocks publish while any In share is outside 0 to 1 (FR-AD-03); the design only blocks on empty rates, so add that reason to the alert.
   - Impact line: "Affects {n} open RFPs that use these classes: each is marked for recalculation. Approved and closed RFPs are not changed." The FRD asks to list the affected open RFPs (FR-AD-03); the design shows only the count. Show the count line and the RFP list under it (README §4, Q13). "In review" means status Flags to review; "drafted outputs" are the generated outputs of RFPs at Flags cleared: generate proposal, Proposal generated: approval required or Proposal approved (FRD 1.1 has no Drafted status; the text is the design's).
   - Buttons "Keep editing" and "Publish v{n+1}". Success toast: "Published v{n+1}. Open RFPs that use these classes are marked for recalculation."
4. **Import** (S10.4), `Modal` "Import a revised workbook for {manual}":
   - Text "Uses the same reader as onboarding. Accept or reject each difference; accepted rows go into the draft."
   - "Choose workbook" (XLSX). After reading: "{file name} · {n} differences".
   - Table "Class | Field | Published | In workbook | Decision", with "Accept" and "Reject" per row (pressed state shown).
   - Buttons "Cancel" and "Add accepted to draft". Without a file: "Choose a workbook first." Success toast "{n} accepted differences added to the draft." Rejected rows leave the published values untouched.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/manuals/{id}/groups` | Groups and categories for the pickers |
| POST | `/manuals/{id}/draft/classes` | Add class `{ group, category, code, name, variable }` (new group or category with number and name); 422 duplicate; response carries an out-of-range warning |
| GET | `/manuals/{id}/draft/diff` | Changed values (class, field, published, draft), incomplete classes and affected open RFPs (count and list) |
| POST | `/manuals/{id}/draft/publish` | `{ baseVersion }` → new version; 423 `RATES_LOCKED` while an RFP is processing (Q4) |
| POST | `/manuals/{id}/draft/import` | multipart workbook → `{ importId, fileName, differences }` |
| POST | `/manuals/{id}/draft/import/{importId}` | `{ accepted: [differenceId] }` |

**Backend contract (backend README §6):** `POST /draft/import` returns 202 `{ importId, jobId, fileName, status }`; poll `GET /manuals/{id}/draft/import/{importId}` for `differences`. Accept sends `baseVersion`. The diff adds `incomplete`, `invalidShares`, `blockReasons` and `affectedRfps { count, items }` (FQ13). The publish toast says "marked for recalculation", not "recalculated" (W §15.5). Backend: B18.

## Mock data
Invented: S10.1 a new class 117 "Furniture showroom" under 100 / 110 with variable "100 Sqm of GFA"; S10.2 that class with 2 of 8 rows filled; S10.3 a diff with four changed values on two classes (three rate changes, one name change) and 5 affected open RFPs; S10.4 an import with 3 differences (two accepted, one rejected). Values invented.

## States
- Diff loading and error inside the modal.
- Publish running; locked (Q4): the S10a message and disabled "Add class", "Import revised workbook" and "Publish"; 409 → reload.
- Import reading ("Reading the workbook…"); workbook rejected by the reader with its row and column errors.
- Groups loading and error in Add class.

## Validation
- Add class: group, category, code, name and variable required; code unique in the manual; out-of-range is a warning.
- Publish disabled until no new class has empty rates and every In share is between 0 and 1.
- Import: XLSX only, size limit from the backend; same manual only.

## Accessibility
- Add class dialog: each numbered part is a labelled group; the pill rows are radio groups (or toggle buttons with pressed state); code messages are tied to the code field (`aria-describedby`); the duplicate message is `role="alert"`.
- Diff and import tables use text, not colour only.
- Accept/Reject expose their pressed state.

## Tests
- S10.1: duplicate code and out-of-range messages; out of range still adds; success selects the new class and shows the toast.
- S10.2: new class shows "Enter In" rows and "2 of 8 rows done".
- S10.3: diff rows match the draft; publish disabled with the empty-rates alert; disabled when an In is 1.2; enabled when complete; posts and shows "Published v13. …".
- S10.4: accept/reject posts only the accepted IDs; toast counts them; no file shows "Choose a workbook first."; rejected workbook shows errors.

## Built (G7)
- The three dialogs use a new `wide` option of `Modal` (760 px, as in the design).
- Add class preselects the first group, category and variable. A code already in the tree shows the duplicate alert at once (the server checks again). Picking "Add new group" also switches the category to "Add new category"; empty number or name: "Enter the number and name of the new group." / "� new category." (ours).
- The diff's `blockReasons` are shown as given in one alert; Publish follows `canPublish`. The affected RFPs are listed under the impact line, each linking to the RFP with its status label.
- Import: a file that is not `.xlsx` is refused before upload with "Choose an XLSX workbook." (ours). The import is polled every second while `status` is `parsing`; `rejected` shows "The workbook was rejected: {file}. Correct it and choose it again." with "Sheet {sheet}, row {row}, column {column}: {message}" per issue; any other status is read as ready (B18 does not name it). Rows start undecided; only rows marked Accept are posted. Accept is disabled on a `removed` row.
- A 423 or 409 from any dialog closes it and the page shows the locked state or reloads with the banner.

## Out of scope
Onboarding a new emirate manual (S11).

## Done
- [ ] README §5 checklist
