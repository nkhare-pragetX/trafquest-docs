# S02b RFP workspace: intake

**Branch:** `feature/fe-s02b-workspace-intake` · **Depends on:** S02a · **Status:** see [README](README.md) §2

## Goal
Start work on an RFP: upload its documents and link it to a development, add a document that arrived late, or start a revision or re-quote.

## Design
| Case | File | State |
|---|---|---|
| S02 | `project/Workspace.dc.html` | New RFP tab |
| S02.1 | `project/Workspace-LateDoc.dc.html` | Add a late document |
| S02.2 | `project/Workspace-RevOnPlatform.dc.html` | Revision, prior TIS on the platform |
| S02.3 | `project/Workspace-RevOutside.dc.html` | Revision, prior TIS not on the platform |

## Route
`/rfps` (above the table from S02a). The active tab is in the URL (`?intake=late-doc`).

## Build
Intake panel with F02 `Tabs`: "New RFP", "Add late document", "Revision or re-quote".
1. **New RFP**: `DropZone` for the RFP files; chosen files as removable chips; "Development": find-or-create (type to search existing developments; "Create {name}" when none match); button "Validate and create RFP". After success the new row appears in the table as Extracting and the app goes to S03 (or stays, with a toast; confirm with the user).
2. **Add late document** (S02.1): pick the RFP (searchable select of open RFPs); `DropZone`; submit. Copy the design text about what happens next (the RFP is re-checked with the new document).
3. **Revision or re-quote** (S02.2, S02.3): choose whether the prior TIS is on the platform.
   - On the platform: pick the prior study; upload the new documents.
   - Not on the platform: upload the prior TIS as a document plus the new documents.
   - Submit creates a new revision linked to the development.
   Copy exact labels and help text from the case files.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/developments?q=` | Find developments |
| POST | `/developments` | `{ name }` → created |
| POST | `/rfps` | multipart: files + `developmentId` → `{ id }` (server validates file types) |
| — | ZIP upload | A ZIP goes straight to document storage, not through the API server (FRD CR-01). Agree the flow with the backend (for example a signed upload URL, then a call that registers the stored file) |
| POST | `/rfps/{id}/documents` | multipart: late documents |
| GET | `/studies?developmentId=` | Prior studies on the platform |
| POST | `/rfps/{id}/revisions` or `POST /rfps` with `revisionOf` | Revision or re-quote (agree with the backend) |

## Mock data
Invented developments "Example Tower", "Sample Gardens"; invented PDF, XLSX and ZIP file names; one DWG to show the refusal.

## States
- Uploading: progress per file (percentage text, not only a bar); Cancel per upload.
- Server validation errors per file (wrong type, unreadable, too large) shown on the chip and in an `Alert`.
- Development search loading and empty ("No development named '{q}'. Create it?").
- Submit error: `Alert`; the chosen files are kept.

## Validation
- At least one file. Accepted (FRD E2, CR-01, CR-02): PDF (native or scanned), DOCX, XLSX, and ZIP up to 100 MB. Show this under the drop zone; take the exact list and limits from the backend.
- A ZIP over 100 MB is refused in the browser before transfer: "This zip is larger than 100 MB." The server still checks.
- A DWG on its own is refused: "Drawings (DWG) are not read. Upload a PDF export of the drawing." Files inside a zip are checked by the server and listed on S03 and S06 if not readable.
- The same rules apply to late documents and revision uploads.
- Development required.
- Late document: RFP required.
- Revision: prior study (on platform) or prior TIS file (outside) required.

## Accessibility
- Drop zone has a "Choose files" button (F02).
- Upload progress uses `role="progressbar"` with text value; completion is announced.
- Find-or-create is a combobox with a labelled listbox.

## Tests
- S02: create with files and a new development posts multipart and adds the row.
- S02.1: late document needs an RFP; posts to the right RFP.
- S02.2 and S02.3: each path asks for the right inputs.
- File rejected by the server shows the reason on the chip.
- A 140 MB zip is refused before upload; a DWG on its own is refused with the PDF-export message.
- Submit disabled reasons shown for missing inputs.

## Out of scope
The table (S02a). Extraction itself (backend). Editing a development's details.

## Done
- [ ] README §5 checklist
- [ ] Allowed file types and size agreed with the backend and written here
