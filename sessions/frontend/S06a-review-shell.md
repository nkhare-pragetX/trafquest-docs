# S06a Review: shell and section navigation

**Branch:** `feature/fe-s06a-review-shell` · **Depends on:** C01, C03b · **Status:** see [README](README.md) §2

## Goal
The frame of the review screen: header, nine-section navigation with status badges, the active section in the middle and the Source panel on the right. Later S06 sessions fill the sections.

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | Base layout, nav badges, Source panel empty |
| S06.1 | `project/Review-SourceStated.dc.html` | Source opened on a stated value (panel only; section 1 content is S06b) |
| S06.2 | `project/Review-SourceConflict.dc.html` | Source: two documents disagree (panel and "Use" action) |
| S06.3 | `project/Review-SourceNone.dc.html` | Source: assumed value, no source |

All S06 case files are the base screen opened in a preset state; they add no new markup.

## Route
`/rfps/:rfpId/review`. Active section and open source in the URL: `?section=6&source=<valueId>`.

## Build
`src/pages/review/ReviewPage.jsx` and `src/features/review/`:
1. `PageHeader`: back link "Back to workspace"; `<h1>` development name; meta line "{reference} · [Awaiting review] · {emirate} ({authority}) · Governing {period} {trips} trips · Level {n} · Revision R{n} · Changes autosave". The "Proceed to output" area is a slot here; S06e builds it.
2. Three columns: left nav, centre section, right Source panel (C01 inline). On narrow screens the Source panel becomes the C01 drawer.
3. Left nav, `aria-label="Review sections"`: nine items "N. Name", with " · {n} low" when the section has low-confidence values, and a badge:
   - Section 9: "{acknowledged} of {total}" (ok when all).
   - Any section with an open flag: "Flag" (warn).
   - Otherwise "Read" (neutral).
   - Footer: "To proceed: every flag acknowledged." (FRD update: no section is confirmed; the design's "Confirm" badges on sections 1 and 2 are not built. README §4.)
   - Section names: 1 Jurisdiction, 2 Development structure, 3 Existing development and phasing, 4 Client TG table, 5 Land-use matching, 6 Quantities and evidence, 7 Options in the RFP, 8 TG sheet and study level, 9 Flags.
4. Section components are placeholders in this session; S06b–S06d replace them.
5. **Conflict pick** from C01 ("Use {value}", S06.2): posts the choice, then shows the toast "Using {value} from {file}. Recalculated from Step 6." and reloads the review.
6. Register chat context (C03a): label "{development} ({reference}), section {n}", values with sources, correctable fields.
7. The **section-to-stage map** for the chat (C03c) lives in `src/features/review/sections.js`.
8. **Files not read** (FRD CR-01, CR-02; not in the design): when the server lists files it could not read, show a notice under the header, "{n} files could not be read", listing each file, its folder path and reason, with "Add a readable version" (S02b late document) and "Continue without them" (recorded with the user). The notice stays until each file is replaced or skipped.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/review` | Whole review: header facts, version, nine sections (content, flags, low counts), values in the C02 shape, `unreadFiles: [{ documentId, fileName, folderPath, reason }]` |
| POST | `/rfps/{id}/documents/{documentId}/skip` | Continue without an unread file `{ baseVersion }` |
| POST | `/rfps/{id}/values/{valueId}/choice` | `{ optionIndex, baseVersion }` for conflict picks |

All writes send `baseVersion`; a 409 shows the S06.8 banner (S06e).

## Mock data
An invented RFP shaped like the design's example ("Example Tower", `RFP-0000-151`, Dubai, Governing PM 527, Level 2, R0) with the nav state in the design table (sections 1 and 2 shown as Read, see above): 1 Read, 2 Read, 3 Read, 4 Flag 1 low, 5 Flag, 6 Flag 2 low, 7 Read, 8 Flag, 9 "0 of 6".

## States
- Loading: nav and section skeletons.
- RFP not in Awaiting review: redirect to the right screen (S02a status table).
- Error: `ErrorState`.
- Conflict pick running and failing: in the panel (C01).

## Validation
None in the shell.

## Accessibility
- Active nav item has `aria-current="true"`; changing section moves focus to the section heading and announces "Section {n}: {name}".
- Up and Down arrow keys are **not** required in the nav; it is a list of buttons or links.
- Three columns in DOM order nav → section → panel.

## Tests
- Nav renders nine items with the badges from the mock.
- `?section=6` opens section 6; clicking a nav item updates the URL.
- S06.1, S06.2, S06.3: `?source=` opens the panel on that value with the right kind.
- S06.2: "Use 650 sqm" posts the choice and shows the toast.
- Files not read: notice lists each file with its reason; "Continue without them" posts and removes the file from the notice.
- Redirect when status is not Awaiting review.

## Out of scope
Section content (S06b–S06d), proceed gate and banners (S06e).

## Done
- [ ] README §5 checklist
- [ ] Review payload shape agreed with the backend and written here
