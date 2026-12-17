# S03 Development: documents and Calculate trips

**Branch:** `feature/fe-s03-development` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
The page for one uploaded RFP development: see its documents, add more, and start the calculation with "Calculate trips". An RFP that will not go ahead is closed here as not quotable.

## Design
| Case | File | State |
|---|---|---|
| S03 | `project/Development.dc.html` | S03 Development: documents and Calculate trips |
| S03.1 | `project/Development-AddDoc.dc.html` | Case of S03: Add document |

Note: the S00 screen map still says "S03 and S07 have no blue card in Miro: they are status views of back-end steps". That sentence is out of date: S03 is now this page, and S07 is withdrawn (FRD 1.1).

## Route
`/rfps/:rfpId`. The add-document panel can be in the URL (`?add=1`).

## Build
`src/pages/development/DevelopmentPage.jsx`:
1. Back link "Back to records" (to `/rfps`).
2. `PageHeader`: `<h1>` RFP name; meta "{reference} · Development: {development} · [{status}] · Uploaded {date} by {user}". Actions "Add document" and "Calculate trips" (primary).
3. **S03.1 Add document**: panel "Drop more files for this development" with the hint "PDF, scanned PDF, DOCX, XLSX, or a ZIP up to 100 MB." (same accepted types as S02b), buttons "Cancel" and "Upload". "Add document" is offered while the status is Uploaded or Flags to review. Before any calculation the success toast is the design's "Document added. It is read with the others when you calculate trips." After a calculation (FRD 1.1 BQ2, FR-WS-05) the server reads the document and re-runs the calculation by itself: toast "Document added. It is being read and the trips are recalculated." (text ours), the status becomes Processing and the page goes to S04. Engineer corrections are kept.
4. **Documents ({n})** table, with the note "Checked when you calculate trips". Columns File | Type | Size | From | actions.
   - File: name in bold, with a note line when there is one (design examples: "Could not be opened: it will be raised as a flag." and "Password protected: it will be skipped. Attach an unlocked copy."; for a file of another type inside a ZIP, ours: "Not an accepted type: it will be skipped. Attach a PDF, DOCX or XLSX copy.").
   - Type: PDF, Scanned PDF, DOCX, XLSX…; From: the ZIP and folder ("{pack}.zip › Letters") or "Uploaded on its own".
   - Row action "View" (opens the file in a new tab). No "Remove" for now (backend BQ3, 16 December 2026: backend only, no button until a later scope).
5. Side panel:
   - "What happens next": "Calculate trips reads every document, shows each one as accepted, skipped or corrupted, and opens the flags page. Missing information is raised there as flags."
   - "Details": Client; Emirate ("Detected when you calculate trips" until calculated); Calculations ("None yet" or the list). No "Edit details" button for now (BQ3).
   - "Not going ahead?": "Close it as not quotable. The record is kept read-only." with the action "Close as not quotable" → reason dialog (required, audited) → S05.
6. **Calculate trips** posts the start of processing and goes to S04.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}` | Header, status, details, calculations |
| GET | `/rfps/{id}/documents` | `[{ id, fileName, type, size, from: { zip, folderPath } \| null, note }]` |
| POST | `/rfps/{id}/documents` | Add documents (same upload rules as S02b; another type on its own gets 415 with the accepted-formats message) |
| GET | `/rfps/{id}/documents/{documentId}/file` | Open the file |
| POST | `/rfps/{id}/processing` | Calculate trips → 202, then S04 |
| POST | `/rfps/{id}/close` | `{ reason, baseVersion }` → S05 |

**Backend contract (backend README §6):** `GET /rfps/{id}/documents` returns `{ items, total, page, pageSize }`; items add `format`, `readState`, `notReadReason`, `status`, `pageCount`, `isLate`, `duplicateOfId`, `canRemove`. A ZIP shows as one row ("Being opened…") until the intake job lists its files (BQ17). Remove returns 204 and is allowed only while a document was never processed (BQ3). `POST /processing` returns 409 `PIPELINE_RUNNING` with `jobId` when a run is active: go to S04. `PATCH developmentName` moves the RFP to that development; it never renames a shared one. Adding a document after a calculation enqueues the run and the status becomes `processing` (BQ2). Close is allowed from every status except `closed`, `uploaded` included (BQ27). Backend: B06a, B06b, B21a.

## Mock data
Invented RFP "Example Harbour Block" (status Uploaded) with six documents shaped like the design: files from a ZIP and its folders (one with the "Could not be opened" note, one password protected with the "will be skipped" note), one scanned PDF, one PDF "Uploaded on its own".

## States
- Loading: header and table skeletons.
- 404: `ErrorState` "This RFP does not exist." with a link to the workspace.
- Status is not Uploaded (already processing or later): the page still shows the documents read-only and links to the current screen (S04, S06 or S08); "Calculate trips" is hidden. "Add document" stays at Flags to review; "Close as not quotable" stays in every status except Closed, including Approved (BQ33).
- Upload and close: busy buttons; errors as `Alert` in their panel.

## Validation
- Close: reason required, at least 10 characters (audited).
- Upload: as S02b.

## Accessibility
- The add panel moves focus to its heading when opened and back to "Add document" when closed.
- Row actions include the file name in their accessible name ("View {file}").
- Close asks for confirmation (F03 `ConfirmDialog`).

## Tests
- S03: header, six documents with their notes and "From" values, side panel texts.
- S03.1: Add document opens the panel; Upload posts and shows the toast; Cancel closes.
- Calculate trips posts and goes to S04.
- Add document at Flags to review: posts, shows the recalculation toast and goes to S04.
- Close as not quotable needs a reason and goes to S05.
- No Remove or Edit details action is shown (BQ3).

## Out of scope
Reading or checking the files (S04). The no-default-manual flag itself (S06c); this page only offers Close as not quotable, one of its resolutions.

## Build decisions (G3)
- The close dialog is the F03 `Modal` with a required "Reason" field; `ConfirmDialog` takes no fields. Same focus trap, Escape and Cancel.
- Add document moves focus to the panel (a region named "Drop more files for this development"; the design draws no heading) and back to "Add document" when it closes.
- Upload shows its progress on the button ("Uploading… {n} percent").
- After a calculation (Flags to review) a successful add always goes to S04 with the recalculation toast.
- Texts ours: at any status other than Uploaded, a note "This RFP is at {status}. The documents are shown read-only here." with the status table's action (S02a); an empty list "No documents yet. Add them with Add document."; each calculation as "{development}: {trips} trips ({period}), {level}".
- Mock notes use the B06a texts (for example the password note adds "and raised as a flag").

## Done
- [x] README §5 checklist
