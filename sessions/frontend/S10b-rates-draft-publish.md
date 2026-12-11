# S10b Rates: add class, review and publish, import

**Branch:** `feature/fe-s10b-rates-publish` · **Depends on:** S10a · **Status:** see [README](README.md) §2

## Goal
Admins add new classes, import a revised workbook, review every change in the draft and publish it as a new version. A new version applies to RFPs from then on.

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
1. **Add class** (S10.1), `Modal` with steps: group, category, code, variable. Validation for a duplicate code and a code out of the category's range (copy the design messages). Creates the class in the draft and selects it (S10.2), with its empty rate grid showing "Enter In" hints.
2. **Review and publish** (S10.3), `Modal`: a diff of the draft against the published version (added, changed, removed classes and rates; old → new values). "Publish v{n+1}" is disabled while the draft is incomplete (for example a class without rates), with the list of what is missing as links. Publish asks for a short change note if the design has one (check the file).
3. **Import** (S10.4), `Modal`: `DropZone` for a workbook (XLSX); the server parses it and returns a diff; the admin accepts or rejects each change (and "Accept all" / "Reject all" if the design has them); accepted changes go into the draft.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/manuals/{id}/draft/classes` | Add class `{ group, category, code, variable }`; 422 duplicate or out of range |
| GET | `/manuals/{id}/draft/diff` | Diff and completeness |
| POST | `/manuals/{id}/draft/publish` | `{ note?, baseVersion }` → new version; 423 while locked (Q4) |
| POST | `/manuals/{id}/draft/import` | multipart workbook → import diff `{ importId, changes }` |
| POST | `/manuals/{id}/draft/import/{importId}` | `{ accepted: [changeId] }` |

## Mock data
Invented: one new class added to the draft; a diff with 3 changes; an import with 4 changes, one invalid.

## States
- Diff loading and error inside the modal.
- Publish running; locked (Q4) message; 409 → reload.
- Import parsing ("Reading the workbook…"); workbook rejected with row and column errors.

## Validation
- Add class: all four steps required; code unique and in range.
- Publish disabled until complete.
- Import: XLSX only, size limit from the backend.

## Accessibility
- Multi-step modal shows "Step {n} of 4" and moves focus to each step's heading.
- Diff uses text markers ("Added", "Changed from 1.2 to 1.4"), not colour only.

## Tests
- S10.1: duplicate code and out-of-range messages; success selects the new class.
- S10.2: new class shows empty grid hints.
- S10.3: publish disabled with missing items; enabled when complete; posts and shows "Published v{n}".
- S10.4: import diff accept/reject posts the right IDs; rejected workbook shows errors.

## Out of scope
Onboarding a new emirate manual (S11).

## Done
- [ ] README §5 checklist
