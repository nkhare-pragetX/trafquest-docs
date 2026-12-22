# S08a Output: TG sheet, header fields, approve

**Branch:** `feature/fe-s08a-output` · **Depends on:** S06d, C01 · **Status:** see [README](README.md) §2

## Goal
Engineers check the TG sheet row by row against its sources, fill the fields the RFP could not fill, and approve the proposal once it is generated. Approval makes the TG sheet, proposal and cover email downloadable.

## Design
| Case | File | State |
|---|---|---|
| S08 | `project/Output.dc.html` | S08 Output: TG sheet tab, header fields, actions |
| S08.3 | `project/Output-Approved.dc.html` | Case of S08: Proposal approved |
| S08.4 | `project/Output-OutOfDate.dc.html` | Case of S08: Out of date |
| S08.5 | `project/Output-VersionRefused.dc.html` | Case of S08: Approval refused: newer version |
| S08.6 | `project/Output-RowSource.dc.html` | Case of S08: TG sheet row opened to its source (drawer) |

## Route
`/rfps/:rfpId/output`. Tab in the URL (`?tab=tg-sheet|proposal|email`); source drawer `?source=<valueId>`.

## Build
`src/pages/output/OutputPage.jsx`:
1. Back link "Back to records".
2. `PageHeader`: `<h1>` "Output: {RFP name}"; meta "{reference} · [{status}] · Review is read-only · Built from snapshot v{n}". Status texts: "Flags cleared: generate proposal", "Proposal generated: approval required", "Proposal approved" (the `status` values `generate_proposal`, `approval_required`, `approved`; FRD 1.1, Q8 resolved).
3. Banners:
   - S08.4 (`role="status"`): the server's out-of-date reason, for example "Out of date: the Dubai rate table changed after this snapshot. Reopen review to recalculate before approving."
   - S08.5 (`role="alert"`): "Refused: someone else changed this RFP. The output screen has been reloaded."
   - S08.3 (`role="status"`): "Proposal approved. The records dashboard now shows this RFP as Proposal approved."
4. Left column, four cards:
   - **TG sheet header**: "Filled from the RFP: client {client}; project {project}; location plot {plot}, {emirate}; date today. The fields below are not in the RFP." Fields "Analyst (required)" (placeholder "Engineer preparing the study"), "RTA TIS No. (optional, issued after registration)", "RTA Liaison Engineer (optional)", and "Revision" "R{n} (set automatically)" read-only. Saved debounced with `baseVersion`.
   - **Proposal fields the data could not fill**: "Placeholders in the proposal template with no mapped data. They are flagged rather than guessed." One input per placeholder from the server; the design shows "Client contact name (required)".
   - **Actions**: before approval, "Approve proposal" with the help "Unlocks once the proposal is generated. An engineer reviews it, then approves. Needs Analyst and Client contact." After approval (S08.3), "Download TG sheet", "Download proposal", "Download cover email". Always: "Reopen review" with "Opens the review workspace as revision R{n+1}. These drafts are kept and marked out of date." and "Export audit log" with "Every value with file, page, section, quote, basis and who confirmed it: the same fields as the source panel (SOW task 67)." (toast "Audit log exported with per-field sources.").
   - **Studies for this development**: this study ("{reference} R{n} · this study" with its status) and earlier studies ("{reference} R{n} · {date} · {level}" with "Open").
5. Right column: tabs "TG sheet", "Proposal" (S08b), "Cover email" (S08b), and the note "Built from the active templates: TG sheet v{n}, Proposal v{n}, Cover email v{n}".
6. **TG sheet** table: Class | Land use | Quantity | AM | LT | PM | PHG | Source of quantity, with a bold "Total" row. The source cell is a C02 line with its confidence text; activating it opens C01 in a **drawer** (S08.6). Under the table: "Governing {period} {trips} on weekday rates (PHG never governs). Study level {n}."
7. **Approve proposal** checks on click (the design does not disable it) and shows the design toasts: out of date or refused → "Version not current. Reopen review or reload first."; proposal not generated → "Generate the proposal first."; fields missing → "Fill Analyst and Client contact name first." Then the server checks again.
8. **Reopen review** goes to S06 as the next revision (S06.10 banner). The design has no confirm dialog; the help text above says what happens.
9. S08.3 **Approved**: header fields read-only; downloads shown; "Reopen review" and "Export audit log" stay.
10. **TG sheet and cover email generation** (moved here from the withdrawn S07; FRD 1.1 E14, FR-OP-02; no design, texts ours). Proceed lands here while the server builds the TG sheet and the cover email. While `generation.status` is running, show a `role="status"` progress line with the server's steps in place of the table, and poll every 3 seconds. On a retry: "Retrying: attempt {n} of {max}". After the third failure: `Alert` "Generation failed after {max} attempts." with the server's reason and "Try again" (posts the retry). The snapshot is kept, the status stays "Flags cleared: generate proposal", and nothing can be downloaded.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/output` | Header facts, fields and placeholders, TG sheet rows and totals (values in C02 shape), status, snapshot version, template versions, outOfDate reason, other studies |
| PATCH | `/rfps/{id}/output/fields` | `{ analyst, rtaTisNo, liaisonEngineer, placeholders: { clientContactName }, baseVersion }` |
| POST | `/rfps/{id}/output/approve` | `{ baseVersion }` → 200, 409, 422 with missing items |
| POST | `/rfps/{id}/output/reopen` | `{ baseVersion }` → new revision |
| POST | `/rfps/{id}/output/retry` | `{ baseVersion }` → 202; retry a failed TG sheet or cover email generation (B15) |
| GET | `/rfps/{id}/output/files/{kind}` | Download `tg-sheet`, `proposal`, `cover-email` (after approval) |
| POST | `/rfps/{id}/audit-log/export` | Export audit log (shared with S02a). Sends `{ origin: "output" }`. Backend change (backend README §5–§6): 202 `{ exportId, jobId }`, then `GET /exports/{exportId}` and `/file` (BQ5, B21b) |

**Backend contract (backend README §6):** `tgSheet.sheets[]` holds one table per development (BQ21). There is no fee field for now (BQ24, 16 December 2026): approval needs only Analyst and Client contact name, and a fee placeholder is left blank for the engineer to fill in the downloaded Word file. The `rtaTisNo` label follows `header.authority` (RTA or ITC). PATCH fields returns `version`. Generation progress and failure are in `generation: { status, steps, attempt, maxAttempts, error }` on this payload (FQ11); a failed generation is not a status, the RFP stays `generate_proposal`. There is no `/generation` endpoint. Backend: B15.

## Mock data
Invented TG sheet with three rows shaped like the design (residential 701 derived, retail 116 assumed, medical centre 531 with two documents disagreeing), totals AM 312, LT 401, PM 527, PHG 540; one earlier study for the development. Three generation sequences: success; retry at attempt 2 then success; fail after 3 attempts.

## States
- Loading: table skeleton.
- Field save error: field-level error, value kept.
- Approve running: busy; errors as above.
- Downloads: each button busy while fetching; error toast.

## Validation
- Analyst and Client contact name required before approval ("Fill Analyst and Client contact name first.").
- RTA TIS No.: format from the backend if any; otherwise free text up to 50 characters.

## Accessibility
- Table caption "TG sheet"; numbers right-aligned; the governing period is text.
- Tabs follow the tabs pattern.
- Drawer follows F03.

## Tests
- S08: header text, fields, table, totals and governing text; fields save.
- Approve before the proposal is generated → "Generate the proposal first."; with missing fields → "Fill Analyst and Client contact name first."; with everything → S08.3.
- S08.3: approved banner, read-only fields and three download buttons.
- S08.4: out-of-date banner; Approve → "Version not current. Reopen review or reload first."
- S08.5: 409 banner and reload.
- S08.6: row source opens the drawer on the right value.
- Reopen review → S06 with the reopened banner.
- Generation: progress while running; "Retrying: attempt 2 of 3"; failure after 3 attempts shows the alert, no downloads, and "Try again" posts the retry.

## Built (G6)
- Field saves wait 800 ms after typing and go one PATCH at a time, each with the version the previous one returned. Approve and Reopen review save pending typing first and send the latest version.
- Generation progress texts are ours: "Building the TG sheet and the cover email." with the server's `generation.steps`, and under the failure alert "The snapshot is kept. Nothing can be downloaded until it succeeds."
- Downloads are fetched through the API client so the button is busy and a failure is a toast. A failed download shows the generic error text: the JSON error inside the file response is not read.
- The C01 drawer here is read-only: C01 shows no "Use {value}" button when the screen passes no `onUseOption`.
- A 409 on Approve, Reopen review or Try again shows the S08.5 banner and the toast "Version not current. Reopen review or reload first."
- The audit export sends `origin: "output"` (B21b).
- Mock variants `generating`, `retry`, `failed` and `outOfDate` are chosen in tests with `setOutputVariant`.

## Out of scope
Proposal and cover email tabs (S08b), AI editing (S08c).

## Done
- [ ] README §5 checklist
