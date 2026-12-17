# S02b RFP workspace: upload and revision

**Branch:** `feature/fe-s02b-workspace-intake` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
Start work on an RFP: upload its files with a percentage bar and link them to a development, or start a revision or re-quote. The new development opens when the upload is done. Files are not checked here; they are checked when the engineer calculates trips (S03, S04).

## Design
| Case | File | State |
|---|---|---|
| S02 | `project/Workspace.dc.html` | S02 Records dashboard and upload: "New RFP" panel |
| S02.1 | `project/Workspace-Uploading.dc.html` | Case of S02: Uploading with a percentage bar |
| S02.2 | `project/Workspace-RevOnPlatform.dc.html` | Case of S02: Revision, prior TIS on the platform |
| S02.3 | `project/Workspace-RevOutside.dc.html` | Case of S02: Revision, prior TIS not on the platform |

Adding a late document is no longer on this screen: it is "Add document" on the development page (S03.1).

## Route
`/rfps` (above the table from S02a). The active panel is in the URL (`?intake=new|revision`).

## Build
Two buttons switch the panel: "New RFP" and "Revision or re-quote".
1. **New RFP** (S02):
   - Drop zone "Drop RFP files here" with the hint "PDF, scanned PDF, DOCX, XLSX, or the whole pack as one ZIP up to 100 MB. Zips open into their files." and the button "Choose files" (F02 `DropZone`).
   - Chosen files as chips; a ZIP chip shows its file count ("{name}.zip: 6 files") and its files with folder paths ("Letters/Land_Use_Letter.pdf", "Plans/Affection_Plan.pdf"). Note under the chips: "Files are checked when you calculate trips: each one is shown as accepted, skipped or corrupted then."
   - "Development (find or create)" combobox, placeholder "Type a development name"; button "Upload and create development".
   - Accepted types are the FRD 1.1 list (FR-WS-02, CR-01, CR-02): PDF, scanned PDF, DOCX, XLSX and ZIP. The design hint names the same list.
2. **S02.1 Uploading**: progress block "Uploading {n} files to {development}" with "{pct} percent" and a bar. When done, status (`role="status"`): "**Uploaded.** {reference} {RFP name} is ready. Open it to check the documents and calculate trips." with the link "Open development" (S03). Move to S03 automatically only if the user has not interacted (S00: "the new development opens when done"); otherwise keep the link.
3. **Revision or re-quote** (S02.2, S02.3):
   - "Development" select; "Prior TIS or MIS" select with "{TIS reference} (on the platform)" options and "Not on the platform".
   - On the platform (S02.2): note "Existing GFA is read from the prior study's snapshot."
   - Not on the platform (S02.3): text "Upload the old TIS PDF. It is classified as the prior TIS and its existing GFA is flagged for your check." and button "Upload old TIS PDF".
   - Button "Create revision RFP"; success toast "Revision development created. Open it to calculate trips."
   - A revised or resubmitted client pack is always a new RFP under the same development, carrying the prior TIS forward and marked against the original (FRD 1.1 E2, AC-WS-05).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/developments?q=` | Find developments |
| POST | `/developments` | `{ name }` → created |
| POST | `/rfps` | multipart: files + `developmentId` → `{ id, reference }`; upload progress from the request |
| — | ZIP upload | A ZIP goes straight to document storage, not through the API server (FRD CR-01). Agree the flow with the backend (for example a signed upload URL, then a call that registers the stored file) |
| GET | `/studies?developmentId=` | Prior studies on the platform |
| POST | `/rfps` with `revisionOf` | Revision or re-quote: `{ developmentId, priorStudyId }` or multipart with the old TIS PDF (agree with the backend) |
| GET | `/uploads/accepted-types` | Accepted types and limits for the hint and checks |

**Backend contract (backend README §6):** Files go as multipart to `POST /rfps` (no signed URL, BQ4); 201 `{ id, reference, status }`, status `uploaded` (BQ1). Revisions are multipart too: `revisionOf`, `priorStudyId` or the file `priorTis`. `GET /uploads/accepted-types` returns `{ extensions, mimeTypes, maxFileBytes, maxFiles, hint }`. Any other type uploaded on its own (DWG, XLS, DOC and so on) gets 415 `FILE_TYPE_REJECTED` with the accepted-formats message (FQ10). Backend: B06a, B21a.

## Mock data
Invented developments "Example Harbour", "Sample Gardens"; an invented pack "Example_Pack.zip" with six files in folders (a PDF letter, an XLSX area schedule, a PDF brief, a scanned PDF plan, a password-protected PDF, a PDF that cannot be opened); one prior study on the platform.

## States
- Uploading: percentage text and bar (not only a bar); Cancel per upload.
- Upload error: `Alert` with the reason; the chosen files are kept.
- Development search loading and empty ("No development named '{q}'. Create it?").
- "Upload and create development" without files: toast "Add files first." (design text).

## Validation
- At least one file and a development.
- A ZIP over 100 MB is refused in the browser before transfer: "This zip is larger than 100 MB." The server still checks.
- A file of any other type uploaded on its own is refused (FRD 1.1 FR-WS-02, CR-01): "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files." The browser checks the extension against `/uploads/accepted-types` and shows the same text; the server's 415 has the final say. A file of another type inside a ZIP is accepted here and shown as skipped in S03/S04.
- Revision: prior study (on platform) or old TIS PDF (not on platform) required.

## Accessibility
- Drop zone has a "Choose files" button (F02).
- Upload progress uses `role="progressbar"` with the percentage as text; completion is announced (`role="status"`).
- Find-or-create is a combobox with a labelled listbox.
- The panel buttons show which panel is active (`aria-pressed` or tabs pattern).

## Tests
- S02: files and a new development post multipart; a ZIP chip lists its contents with folder paths.
- S02.1: percentage advances; done shows "Uploaded." and "Open development" to S03.
- S02.2 and S02.3: each path asks for the right inputs and shows its note; "Create revision RFP" posts and shows the toast.
- A 140 MB zip is refused before upload; a file of another type on its own (for example a DWG) is refused with the accepted-formats message.
- "Upload and create development" without files shows "Add files first."

## Out of scope
The table (S02a). Checking files (S03/S04). Adding documents to an existing RFP (S03.1). Editing a development's details (S03).

## Build decisions (G2)
- Accepted types and size come from `GET /uploads/accepted-types` (B06a): `.pdf`, `.docx`, `.xlsx`, `.zip`, 100 MB a file, refusal text "This file type is not accepted. Upload PDF, DOCX, XLSX or ZIP files.". The browser checks the same list before upload; a ZIP over the limit says "This zip is larger than 100 MB.", any other file "{name} is larger than 100 MB.".
- A ZIP chip's file count and paths are read in the browser from the ZIP's central directory (`src/lib/zipEntries.js`, no dependency; ZIP64 shows the name only).
- Find or create: picking a development sends its id; typed text that matches none is created with `POST /developments` before the upload.
- `POST /rfps` returns no RFP name, so the done message reads "{reference} {development} is ready.".
- Revision on the platform sends `revisionOf` and `priorStudyId`, both the prior study's `rfpId`; not on the platform sends `developmentId` and the file `priorTis`. No client files are sent with a revision (B21a: optional); they are added on S03.

## Done
- [x] README §5 checklist
- [x] Accepted file types and size agreed with the backend and written here
