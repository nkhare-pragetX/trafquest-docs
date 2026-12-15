# S10a Rates: class tree and editor

**Branch:** `feature/fe-s10a-rates-editor` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q4 decided** (README §4, FRD update): while any RFP is processing, the rate edit and publish controls are **disabled** and "Rate change is blocked till the current process is completed" is shown; the controls return when processing ends. The design does not show it.

## Goal
Admins browse an emirate manual's land-use classes and edit a class and its trip rates in a **draft**. Published rates never change in place.

## Design
| Case | File | State |
|---|---|---|
| S10 | `project/AdminRates.dc.html` | Manual select, tree, class editor, rate grid |

## Route
`/admin/rates`. Manual and class in the URL: `?manual=dubai&class=116`.

## Build
`src/pages/admin/rates/RatesPage.jsx`:
1. Top: "Manual" select (published manuals); badges "Published v{n}" and "Draft" when a draft exists; actions "Add class", "Import", "Review and publish", "Discard" (the last three act on the draft; S10b builds Add class, Import and Review and publish; Discard is here, with a confirm).
2. Left: tree group > category > class, with a search box that filters by code or name. Tree follows the ARIA tree pattern (or nested lists of buttons with `aria-expanded`, simpler and acceptable).
3. Right: class editor:
   - Name; fixed code (read-only); variable pills (the unit the rate applies to) each with its conversion factor; a non-standard factor needs a reason (required).
   - Parking fields: the number depends on the manual (Dubai 1, Abu Dhabi 3 in the design). Render them from the manual's schema, not hard-coded.
   - "Weekday" / "Weekend" tabs, with "Copy weekday rates" on Weekend.
   - Rate grid: Period | Rate | In | Out. Out is calculated (read-only). Hints "Enter In" when empty and "Check In" when the server flags it. Copy the exact texts.
4. Every edit writes to the draft (autosave with `baseVersion`, status "Saved to draft"). Creating the first edit creates the draft.
5. Show which RFPs a published change would affect only if the backend provides it (not in the design).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/manuals` | Published manuals with version, draft flag and `ratesLocked` (true while any RFP is processing) |
| GET | `/manuals/{id}/classes?version=draft\|published` | Tree |
| GET | `/manuals/{id}/classes/{code}?version=` | Class detail with variables, factors, parking, weekday/weekend rates |
| PUT | `/manuals/{id}/draft/classes/{code}` | Save to draft `{ ..., baseVersion }`; 423 `RATES_LOCKED` while an RFP is processing (Q4) |
| DELETE | `/manuals/{id}/draft` | Discard draft |

## Mock data
Invented: two manuals (Dubai with 1 parking field, Abu Dhabi with 3), a small tree (2 groups, 3 categories, 6 classes), rates for AM/LT/PM/PHG. Values invented, **not** copied from the real rate sheets.

## States
- Tree loading, empty search ("No class matches '{q}'."), error.
- Editor loading; class not found (bad URL) → message and clear selection.
- Locked (`ratesLocked` true): `Alert` "Rate change is blocked till the current process is completed.", fields read-only, Add class / Import / Review and publish / Discard disabled. Refetch every 10 seconds while locked so the controls return when processing ends.
- Save error per field; a 423 `RATES_LOCKED` on save (lock started after load) switches to the locked state.
- 409 → reload the class with a banner.

## Validation
- Rates: numbers ≥ 0 with the manual's decimal places; In between 0 and 100 (if it is a percentage; confirm with the backend).
- Non-standard factor needs a reason.
- Server 422 details on fields.

## Accessibility
- Tree items expose expanded state; search results announce the count.
- Rate grid is a table with inputs labelled "{period} rate", "{period} in".
- Weekday/Weekend are tabs.

## Tests
- Manual switch loads its tree and parking field count.
- Search filters the tree.
- Editing a rate saves to the draft and shows "Draft".
- Non-standard factor without reason → error.
- Copy weekday rates fills Weekend.
- Locked response shows the message and makes fields read-only.
- Discard confirm deletes the draft.

## Out of scope
Add class, import, review and publish (S10b).

## Done
- [ ] README §5 checklist
- [ ] Locked state (Q4) built and tested: disabled controls, message, controls return when unlocked
