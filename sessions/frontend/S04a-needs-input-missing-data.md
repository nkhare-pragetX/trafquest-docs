# S04a Needs input: missing data and client reply

**Branch:** `feature/fe-s04a-needs-input` · **Depends on:** C01, C04, S02a · **Status:** see [README](README.md) §2

## Goal
When the platform cannot calculate because data is missing, show what is missing and why, draft the email to ask the client, and read the client's reply into the gaps.

The FRD (E9) stops the run for missing data in only four cases: no GFA or units at all, BUA with no parking shown, a marina with no berth count, or a Dubai hotel given only as rooms or keys. Any other missing quantity is filled from the Plan B ladder, flagged, and reviewed on S06, not here.

## Design
| Case | File | State |
|---|---|---|
| S04 | `project/NeedsInput.dc.html` | Missing data, steps 1–3 |
| S04.1 | `project/NeedsInput-ReplyRead.dc.html` | Client reply read, values matched to gaps |

## Route
`/rfps/:rfpId/needs-input`. The source drawer value can be in the URL (`?source=<valueId>`).

## Build
`src/pages/needs-input/NeedsInputPage.jsx`:
- `PageHeader`: back link, `<h1>` development name, meta with reference and "Needs input" badge.
- **What is missing** table: Item | Why | Resumes at | Status. "Resumes at" names the step the calculation restarts from.
- Toggle "Show extracted records": the values found so far, each with a C02 source line that opens C01 in a **drawer**.
- **Step 1, ask the client**: C04 email draft, drafted by the platform. **Copy only, no send.**
- **Step 2, client reply**: "Paste the client reply" textarea and "Attach a document" (`DropZone`, single file); button "Read reply".
- S04.1: after reading, a table of gaps with the value found in the reply and its source (C02); the engineer accepts each match (or edits it) and resumes. Copy the labels from the case file.
- **Step 3, no reply**: pills for the three paths (professional figure, keep waiting, close). They are built in S04b; in this session render the pills and route to placeholders.
- Edits to the email draft are saved (debounced, 1 second).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/needs-input` | `{ kind: 'missing-data' \| 'no-manual', gaps: [{ id, item, why, resumesAt, status }], records: [value], email: { subject, body, outOfDate } }` |
| PUT | `/rfps/{id}/needs-input/email` | Save draft edits `{ subject, body, baseVersion }` |
| POST | `/rfps/{id}/needs-input/reply` | multipart: text and/or file → matches `[{ gapId, value, source }]` |
| POST | `/rfps/{id}/needs-input/resolve` | `{ matches: [{ gapId, value }], baseVersion }` → new status |

## Mock data
Invented: two gaps ("Hotel GFA: only the key count is given (Dubai)", "Marina berth count"), three extracted records, a reply that matches one gap and not the other.

## States
- Loading: skeletons for the table and the draft.
- No gaps left: "Nothing is missing. The RFP has moved on." with a link to its current screen.
- Reading reply: button busy, "Reading the reply…" status.
- Reply matched nothing: "No values in the reply match the missing items." and keep the reply text.
- Errors: `Alert` per step; `VERSION_CONFLICT` reloads with a banner.

## Validation
- "Read reply" needs text or a file.
- Accepted values follow each gap's type (number with unit, class code); server 422 shown on the row.

## Accessibility
- Steps are a list of `section`s with headings "Step 1…", "Step 2…", "Step 3…".
- Drawer focus rules from F03.
- Status changes ("Reading the reply…", "Reply read: 1 of 2 items matched") are announced.

## Tests
- S04: renders gaps table, email draft with Copy and no Send, reply input.
- S04.1: reading a reply shows matches with sources; resolve posts accepted values.
- Extracted records toggle and drawer open/close.
- Draft edits saved after debounce.
- Error and empty states.

## Out of scope
Step 3 paths and the no-default-manual variant (S04b).

## Done
- [ ] README §5 checklist
