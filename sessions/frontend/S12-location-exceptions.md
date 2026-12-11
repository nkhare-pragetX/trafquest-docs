# S12 Location exceptions

**Branch:** `feature/fe-s12-location-exceptions` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Admins manage areas where a different rate variant applies (for example a CBD) and test which exception, if any, a location matches.

## Design
| Case | File | State |
|---|---|---|
| S12 | `project/AdminLocations.dc.html` | Test tool, exceptions table, taught rules |
| S12.1 | `project/AdminLocations-Test.dc.html` | Test result |
| S12.2 | `project/AdminLocations-Overlap.dc.html` | Overlap warning when adding |

## Route
`/admin/locations`.

## Build
`src/pages/admin/locations/LocationsPage.jsx`. Copy labels and texts from the files:
1. **Test tool**: input for a location (as the design asks, for example community or plot); "Test"; S12.1 result: which exception matches and the rate variant, or "No match".
2. **Exceptions table** per manual, with the toggle the design shows (for example active / all). Columns from the file.
3. **Taught rules** that affect locations: read-only list with links to S17.
4. **Add exception** form; S12.2: the server warns that it overlaps an existing exception; the admin can go back or save anyway if the design allows (check the file).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/location-exceptions?manualId=&status=` | Table |
| POST | `/location-exceptions/test` | `{ location }` → match |
| POST | `/location-exceptions` | Create; 409 `OVERLAP` with the overlapping exception (or a warning flag) |
| GET | `/rules?affects=location` | Taught rules, read-only |

## Mock data
Invented: two exceptions ("Example CBD", "Example Free Zone"), one taught rule.

## States
Table loading, empty ("No location exceptions for this manual."), error. Test running and error. Add running; overlap warning.

## Validation
Required fields per the form; server 422 on fields.

## Accessibility
Test result announced via `role="status"`. The overlap warning is an `Alert` linked to the form.

## Tests
S12.1 test result and "No match"; S12.2 overlap warning; table toggle; taught rules have no edit actions.

## Out of scope
Editing taught rules here (S16).

## Done
- [ ] README §5 checklist
