# S14 Templates

**Branch:** `feature/fe-s14-templates` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q5 open** (README §4): the design has a "Template details and assets" block (template name, front page, letterhead and footer uploads); the FRD does not mention it. Build template versions and placeholder mapping; leave that block until Q5 is answered.

## Goal
Users manage the masters used for every output: upload a new version, download the current one, and map each placeholder to a data field. Placeholders without a field are not guessed; the engineer fills them on the output screen.

## Design
| Case | File | State |
|---|---|---|
| S14 | `project/AdminTemplates.dc.html` | Template pills, current version, assets, placeholder mapping |
| S14.1 | `project/AdminTemplates-NewVersion.dc.html` | New version uploaded |

## Route
`/admin/templates?template=<id>`.

## Build
`src/pages/admin/templates/TemplatesPage.jsx`. `<h1>` "Templates" and the intro "Masters for every output. A new version is read for placeholders; any placeholder without a data field is shown to the engineer on the output screen."
- Template pills (radio group): "Proposal", "TG sheet", "Cover email", "Clarification email". With several proposal templates, the Proposal pill lists each by name.
- **Add proposal template** (BQ26, 16 December 2026; no design, texts ours): button "Add proposal template" → `Modal` with "Template name" (1 to 120 characters) and a Word file (`DropZone`, `.docx`). On save: toast "Template {name} added. Its placeholders were read." and the new template opens with its placeholder table. It can be picked on S08b at once. Only proposal templates can be added.
- Current version "{template} v{n}", "Upload new version" (`DropZone`, the file type the template uses) and "Download current".
- S14.1: after upload the version goes up by one and the file is read for placeholders; toast "New version read: {n} new placeholder found. Affected RFPs marked." The new placeholder appears in the table as "Not mapped".
- Placeholder table "Placeholder | Data field | Status": Data field is a select (label "Data field for {placeholder}") with "Not mapped" and the platform fields (design: Project name, Client name, Study level fee, Plot location, Analyst); Status "Mapped to {field}" or "Not mapped". Changing the select saves the mapping. Unmapped placeholders do not block anything.
- Note under the table: "Unmapped placeholders are not guessed: the engineer fills them on the output screen. Saving a new version marks affected RFPs."
- "Template details and assets" ("Template name"; "Template front page" SVG, PNG or JPG; "Letterhead" SVG or PNG; "Letter footer" SVG or PNG): **wait for Q5**.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/templates` | List with current version |
| GET | `/templates/{id}/versions/{v}/file` | Download |
| POST | `/templates/{id}/versions` | multipart → new version with `newPlaceholders` |
| GET | `/templates/{id}/versions/{v}/placeholders` | Mapping table |
| PUT | `/templates/{id}/versions/{v}/placeholders/{name}` | `{ field \| null }` |
| GET | `/templates/fields` | Data fields for the select |
| POST | `/templates` | multipart `name`, `kind=proposal`, `file` → 201 `{ templateId, version: 1, placeholderCheck, newPlaceholders }`; 413, 415, 422 (BQ26, B20) |

## Mock data
Invented: the five templates with small version numbers; four placeholders with one not mapped; a new version that adds one unmapped placeholder.

## States
Loading, error, upload progress and server rejection, mapping save error (select returns to its last value with an error).

## Validation
- Add proposal template: name required (1 to 120 characters) and a `.docx` file; 415 and 422 show the server message in the dialog.
File type and size from the backend.

## Accessibility
Pills as a radio group; each select labelled "Data field for {placeholder}"; upload progress text; status as text, not colour only.

## Tests
- Add proposal template: saves, shows the toast, and the new template is listed with its placeholders.
Switch template shows its version; download link; mapping a placeholder shows "Mapped to {field}"; S14.1 upload raises the version, shows the toast and the new "Not mapped" row.

## Built (G9)
- Pills follow the kind order Proposal, TG sheet, Cover email, Clarification email; with more than one proposal template each shows its name, with one it shows "Proposal". The open template is kept in `?template=<id>`.
- "Upload new version" is a `DropZone` with the kind's file type (DOCX, XLSX, or `.txt` for the emails); choosing a file uploads it at once, with "Uploading {file}: {n} percent" in a `role="status"` line. 413, 415 and 422 show the server message. Toast: "New version read: {n} new placeholder(s) found. Affected RFPs marked."
- "Download current" is a link to `GET /templates/{id}/versions/{v}/file`.
- The placeholder column shows the key as the server sends it (for example `client_contact`). A mapping save that fails puts the select back and shows "The mapping for {placeholder} was not saved. {message}".
- Add proposal template (texts ours): dialog "Add proposal template", "Template name", a "Word file" drop zone, button "Add template". Errors "Enter a template name of 1 to 120 characters." and "Choose a Word file (.docx)."; a 422 on `name` shows under the field, other errors in the dialog.
- The template mock store (`src/features/templates/mocks.js`) also serves S08b, so a template added here can be picked there.
- Q5 is still open: the "Template details and assets" block is not built.

## Out of scope
The "Template details and assets" block until Q5. Editing templates in the browser.

## Done
- [ ] README §5 checklist
- [ ] Q5 answer written here
