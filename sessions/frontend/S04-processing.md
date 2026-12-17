# S04 Processing: progress and each document checked

**Branch:** `feature/fe-s04-processing` · **Depends on:** S03 · **Status:** see [README](README.md) §2

## Goal
While the platform reads the documents and runs trip generation, show a percentage bar and the result for each document (accepted, skipped or corrupted). When processing ends, open the flags page.

## Design
| Case | File | State |
|---|---|---|
| S04 | `project/Progress.dc.html` | S04 Processing: progress and each document checked |
| S04.1 | `project/Progress-Done.dc.html` | Case of S04: Processing complete |

This replaces the old S03 Extraction progress and the old S04 Needs input screen. Missing information no longer has its own screen: it is raised as flags on S06 (S06.14). README §4, Q9 (resolved by FRD 1.1).

## Route
`/rfps/:rfpId/progress`.

## Build
`src/pages/processing/ProcessingPage.jsx`:
1. Back link "Back to the development" (S03).
2. `PageHeader`: `<h1>` RFP name; meta "{reference} · [{status}]" ("Processing", then "Flags to review").
3. Progress card: "{barText}" with "{pct} percent" and a bar. Running: "Processing document {n} of {m}". Done (S04.1): "Processing complete: {n} flags raised". Help text: "Reading documents, extracting values, then trip generation Steps 1 to 7 and flags. You can leave this screen."
4. **Documents** table with a summary on the right ("{a} accepted, {s} skipped, {c} corrupted so far"; done: without "so far"). Columns Document | Result | Detail.
   - Result badges: "Accepted" (ok), "Reading" (info), "Waiting" (neutral), "Skipped" (warn), "Corrupted" (bad).
   - Detail examples: "Read: 2 pages, native text", "Read: 2 sheets", "Read as client correspondence: 2 pages", "Read: 6 pages", "Read: 3 scanned pages with OCR", "OCR on scanned pages", "The file cannot be opened." (Corrupted), "Password protected, so it cannot be read. Attach an unlocked copy." (Skipped). A file of another type inside a ZIP is Skipped with our text "Not an accepted file type. Attach a PDF, DOCX or XLSX copy." (FRD 1.1 CR-01).
   - ZIP contents are their own rows, named by folder path ("Plans/Old_Plan.pdf").
   - Note under the table: "Skipped and corrupted documents are also listed on the flags page, where you can add a replacement or continue without them." Each one is a blocking flag there (FRD 1.1).
   - The accepted, skipped and corrupted counts add up to the number of documents when done (AC-IN-07).
5. Footer: while running, a disabled "Open flags" with "Opens by itself when processing ends."; when done (S04.1), the link "Open flags" (S06; with skipped documents or missing information this is the S06.14 state).
6. Poll every 3 seconds while running. When processing ends, announce "Processing complete" and open S06 by itself (FRD 1.1). The engineer may leave this screen while it runs; the RFP then waits at Flags to review. Processing failed: `Alert` with the reason and "Retry processing" (same call as S02a).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/processing` | `{ status, percent, current: { n, of }, flagsRaised?, documents: [{ name, result: 'accepted' \| 'reading' \| 'waiting' \| 'skipped' \| 'corrupted', detail }], error? }` |
| POST | `/rfps/{id}/processing/retry` | Retry |

**Backend contract (backend README §6):** The payload adds `jobId` and `documents[].id`; `status` is one of the eight FRD 1.1 values (no `stage`); `error` is `{ code, message }`. Each finished document is `accepted`, `skipped` (type not accepted or password protected; the reason is in `reason`) or `corrupted` (could not be opened). Backend: B06b.

## Mock data
Eight invented document rows shaped like the design (client letter, brief, area schedule, a corrupted plan, scanned plan, a password-protected file skipped, revised brief); a sequence that ends with "Processing complete: 9 flags raised" and "6 accepted, 1 skipped, 1 corrupted"; a variant that fails.

## States
- Loading: skeleton for the card and table.
- RFP not found (404): `ErrorState` "This RFP does not exist." with a link to the workspace.
- Poll error: keep the last values, show "Connection lost. Retrying…" in a status line; keep polling with backoff.
- Wrong status (not processing and not just finished): redirect to the right screen (S02a status table).

## Validation
None.

## Accessibility
- The bar is a `role="progressbar"` with the percentage as text.
- Changes are announced through one `role="status"` line ("Processing document 6 of 8"), not by re-announcing the table.
- Result badges are text, not colour only.
- The disabled "Open flags" has its reason as visible text linked with `aria-describedby`.

## Tests
- Percentage and rows advance with polls (fake timers); summary counts update.
- S04.1: done shows "Processing complete: 9 flags raised", the final summary (counts add up to the documents) and an enabled "Open flags"; the page moves to S06 by itself.
- Skipped and corrupted rows show their details.
- Failure → alert and "Retry processing".
- 404 → error state; wrong status → redirect.

## Out of scope
Cancelling processing (not in the design). Resolving skipped documents (S06.14).

## Build decisions (G3)
- When the run ends on this screen, S04.1 shows for 2 seconds, announces "Processing complete", then opens S06. Opened at any status other than Processing or Processing failed, the screen redirects to that status's screen at once.
- After a failed poll it polls again after 6, 12 and 24 seconds, then every 30 seconds.
- Texts ours: bar "Starting" before the first document, "Processing failed" after a failure (the `Alert` shows `error.message` with "Retry processing").
- The mock moves the run on one document per poll; the processing RFP starts at document 6 of 8 as in the design.

## Done
- [x] README §5 checklist
