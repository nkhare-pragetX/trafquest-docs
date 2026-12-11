# S13 Land-use dictionary

**Branch:** `feature/fe-s13-dictionary` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Admins manage the wording-to-class dictionary used in Step 3 (land-use matching). A dictionary entry cannot contradict a taught rule.

## Design
| Case | File | State |
|---|---|---|
| S13 | `project/AdminDictionary.dc.html` | Dictionary table, taught rules, add form |
| S13.1 | `project/AdminDictionary-Blocked.dc.html` | Save blocked by a taught rule |

## Route
`/admin/dictionary`. Search and manual in the URL.

## Build
`src/pages/admin/dictionary/DictionaryPage.jsx`. Copy labels and texts from the files:
- Dictionary table (wording, class, manual, and the other columns in the file), with search.
- Taught rules that map wording to classes: read-only, linked to S17.
- Add (and edit, if the design has it) form: wording, class (searchable select from the manual), manual.
- S13.1: the server blocks a save that conflicts with a taught rule; show the rule (link to S17) and the design's message.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/dictionary?q=&manualId=&page=` | Entries |
| POST | `/dictionary` / PUT `/dictionary/{id}` | Save; 409 `RULE_CONFLICT` with the rule |
| DELETE | `/dictionary/{id}` | Delete with confirm (if in the design) |
| GET | `/rules?stage=s3&type=wording-to-class` | Taught rules |

## Mock data
Invented: 10 entries; one taught rule that blocks "serviced apartments".

## States
Loading, empty, no search result, error; save busy; S13.1 blocked message.

## Validation
Wording required (trimmed, unique per manual); class required.

## Accessibility
The blocked message is an `Alert` with a link to the rule; focus moves to it.

## Tests
Search; add succeeds; S13.1 blocked shows the rule link; taught rules are read-only.

## Out of scope
Changing taught rules (S16).

## Done
- [ ] README §5 checklist
