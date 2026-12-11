# S08a Output: TG sheet, study fields, approve

**Branch:** `feature/fe-s08a-output` · **Depends on:** S07, C01 · **Status:** see [README](README.md) §2

## Goal
Engineers check the generated TG sheet row by row against its sources, fill in the study fields, and approve. Approval freezes the drafts and makes them downloadable.

## Design
| Case | File | State |
|---|---|---|
| S08 | `project/Output.dc.html` | TG sheet tab, header fields, actions |
| S08.3 | `project/Output-Approved.dc.html` | Approved: drafted and downloadable |
| S08.4 | `project/Output-OutOfDate.dc.html` | Out of date |
| S08.5 | `project/Output-VersionRefused.dc.html` | Approval refused: newer version |
| S08.6 | `project/Output-RowSource.dc.html` | TG sheet row opened to its source (drawer) |

## Route
`/rfps/:rfpId/output`. Tab in the URL (`?tab=tg-sheet|proposal|email`); source drawer `?source=<valueId>`.

## Build
`src/pages/output/OutputPage.jsx`:
1. `PageHeader`: back link, `<h1>` development name, meta (reference, status, revision).
2. Study fields: "Analyst" (required), "RTA TIS No.", "Liaison Engineer", "Revision" (read-only), "Client contact name (required)". Saved on blur (or debounced) with `baseVersion`.
3. Actions: "Approve", "Reopen review", "Export audit log".
   - **Approve** checks on click (the design does not disable it): required fields, a template chosen and proposal generated (S08b), not out of date. Missing items are listed in an `Alert` with links to them. Then the server checks again.
   - **Reopen review**: confirm dialog explaining that a new revision starts and these drafts become out of date; then go to S06 (S06.10 banner).
   - **Export audit log**: as S02a (snapshot after approval; working copy before).
4. "Studies for this development": list of other studies and revisions with status and links.
5. Tabs (F02 `Tabs`): "TG sheet", "Proposal" (S08b), "Cover email" (S08b).
6. **TG sheet** table: Class | Land use | Quantity | AM | LT | PM | PHG | Source, with a totals row and the governing period marked in text. Source cell is a C02 line; activating it opens C01 in a **drawer** (S08.6).
7. S08.3 **Approved**: status "Drafted"; fields read-only; download buttons for each output (TG sheet, proposal, cover email); "Reopen review" stays.
8. S08.4 **Out of date**: banner explaining what changed since generation, with "Regenerate" (back to S07) and the old drafts still visible.
9. S08.5 **Refused**: 409 on approve → banner "Approval refused: someone else changed this study. It has been reloaded." Copy the exact text from the case file.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/output` | Study fields, TG sheet rows and totals (values in C02 shape), status, version, outOfDate reason, other studies |
| PATCH | `/rfps/{id}/output/fields` | `{ analyst, rtaTisNo, liaisonEngineer, clientContactName, baseVersion }` |
| POST | `/rfps/{id}/output/approve` | `{ baseVersion }` → 200, 409, 422 with missing items |
| POST | `/rfps/{id}/output/reopen` | `{ baseVersion }` → new revision |
| GET | `/rfps/{id}/output/files/{kind}` | Download (after approval) |

## Mock data
Invented TG sheet: four classes, AM/LT/PM/PHG per row, totals AM 312, LT 401, PM 527, PHG 540; two other studies for the development.

## States
- Loading: table skeleton.
- Field save error: field-level error, value kept.
- Approve running: busy; errors as above.
- Downloads: each button busy while fetching; error toast.

## Validation
- Analyst and Client contact name required before approval ("Enter the analyst." / "Enter the client contact name.").
- RTA TIS No.: format from the backend if any; otherwise free text up to 50 characters.

## Accessibility
- Table caption "TG sheet"; numbers right-aligned; the governing period is text.
- Approve's missing items are links that move focus to the field or tab.
- Drawer follows F03.

## Tests
- S08: table, totals, governing text; fields save.
- Approve with missing fields lists them; with all present posts and shows S08.3.
- S08.3: read-only fields and download buttons.
- S08.4: out-of-date banner and regenerate.
- S08.5: 409 banner and reload.
- S08.6: row source opens the drawer with the right value.
- Reopen review confirm → S06.

## Out of scope
Proposal and cover email tabs (S08b), AI editing (S08c).

## Done
- [ ] README §5 checklist
