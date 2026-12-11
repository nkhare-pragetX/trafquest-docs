# S14 Templates

**Branch:** `feature/fe-s14-templates` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q5 open** (README §4): the design has front page, letterhead and footer uploads; the FRD does not mention them. Build template versions and placeholder mapping; leave the asset uploads until Q5 is answered.

## Goal
Admins manage the document templates used for outputs (proposal, TG sheet, emails): upload new versions, download the current one, and check that every placeholder maps to a platform field.

## Design
| Case | File | State |
|---|---|---|
| S14 | `project/AdminTemplates.dc.html` | Template pills, versions, placeholder mapping |
| S14.1 | `project/AdminTemplates-NewVersion.dc.html` | New version uploaded |

## Route
`/admin/templates?template=<id>`.

## Build
`src/pages/admin/templates/TemplatesPage.jsx`. Copy labels and texts from the files:
- Template pills (one per template; radio group).
- Current version, "Download", "Upload new version" (`DropZone`, DOCX or the type the template uses).
- S14.1: after upload, the new version with its placeholder check.
- Placeholder mapping table: placeholder | platform field | status (mapped / unknown). Unknown placeholders block publishing the version if the design says so.
- Asset uploads (front page, letterhead, footer): **wait for Q5**.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/templates` | List with current version |
| GET | `/templates/{id}/versions/{v}/file` | Download |
| POST | `/templates/{id}/versions` | multipart → new version with placeholder check |
| GET | `/templates/{id}/versions/{v}/placeholders` | Mapping table |

## Mock data
Invented: "Proposal", "TG sheet", "Clarification email", "Cover email" templates; a new version with one unknown placeholder.

## States
Loading, error, upload progress and server rejection, placeholder check results.

## Validation
File type and size from the backend.

## Accessibility
Pills as a radio group; upload progress text; unknown placeholders marked with text.

## Tests
Switch template; download link; S14.1 upload shows the new version and the unknown placeholder.

## Out of scope
Asset uploads until Q5. Editing templates in the browser.

## Done
- [ ] README §5 checklist
- [ ] Q5 answer written here
