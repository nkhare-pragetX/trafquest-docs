# S12 Location exceptions

**Branch:** `feature/fe-s12-location-exceptions` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Users manage location exceptions, places whose plot sits in a different emirate than the documents suggest (FRD example: Al Marjan and Al Hamra resolve to Ras Al Khaimah), test which exception a location matches, and keep the Abu Dhabi CBD sector list. Each applied exception is flagged for the engineer's review.

> **Q7 resolved by FRD 1.1** (A1, FR-AD-06, AC-AD-10; backend W13): the final CBD sector list is edited here, beside the location exceptions, with a plot-number test that shows the sector read and the CBD result. The editor is a required part of this screen. The design draws only the "Edit the list" button, not the editor, so its texts are ours (see Build 3).

## Design
| Case | File | State |
|---|---|---|
| S12 | `project/AdminLocations.dc.html` | Test tool, exceptions table, CBD sectors, taught rules, add form |
| S12.1 | `project/AdminLocations-Test.dc.html` | Test result |
| S12.2 | `project/AdminLocations-Overlap.dc.html` | Overlap warning |

## Route
`/admin/locations`.

## Build
`src/pages/admin/locations/LocationsPage.jsx`. `<h1>` "Location exceptions" and the intro "Places whose plot sits in a different emirate than the documents suggest. Step 1 checks this table first. Saving marks affected RFPs."
1. **Test tool**: "Test a location" (placeholder "Type a locality as it appears in an RFP") and "Test". S12.1 result texts:
   - Match: "Matches "{keyword}": the plot is treated as {emirate}."
   - CBD sector: "Sector {sector} is on the CBD list: Abu Dhabi CBD rates."
   - None: "No exception matches. The emirate read from the documents is used; a sector not on the CBD list is non-CBD."
2. **Exceptions table**: "Location keyword | Actual emirate | Active | (action)". Active shows "On" / "Off"; the action button is "Turn off" / "Turn on". Each toggle saves at once: toast "Saved. Affected RFPs marked for recalculation."
3. **CBD sectors**: `<h2>` "CBD sectors (Abu Dhabi manual)" and the text "Final list from the rule book, Step 1 table (ITC Circular 2024-TIS-0078). The sector is the prefix of the plot number; any sector not on this list is non-CBD. Update it only when ITC issues a new circular."
   - Examples table "Plot number example | Sector read | Result" (Result "CBD" or "Non-CBD"; a sector not on the list reads "{sector} (not on the list)").
   - "View the full sector list" opens a dialog with the full list.
   - "Edit the list" (required, FRD 1.1 A1): the design only shows the message "Edit the sector list. Saving marks affected RFPs for recalculation."; the editor is not drawn. Build a dialog with that message, the list (sector code or area, with its zone) with add and remove, and Save; on save toast "Saved. Affected RFPs marked for recalculation."
   - **Plot-number test** in the editor (FRD 1.1 A1; texts ours): "Test a plot number" and "Test". Results: "Reads sector {sector}: CBD." / "Reads sector {sector}: non-CBD (not on the list)." / "The sector cannot be read from this plot number." (no guess). FRD example: RT6-C32 reads sector RT6 and shows CBD; E34 02 reads sector E34 and shows non-CBD. The test uses the saved list and saves nothing.
4. **Taught rules**: `<h2>` "Taught rules that also apply here" and "Taught in the chat with /teach. Read-only here so the two lists cannot disagree; change them in Rules." Table "Location keyword | Actual emirate | Rule | (links)", Rule as a tag "Taught rule R-{id} v{n}", links "Edit in Rules" (S16) and "History" (S17 at that rule).
5. **Add form**: "Location keyword", "Actual emirate" select (Dubai, Sharjah, Abu Dhabi, Ras Al Khaimah), "Add and save". Empty keyword: "Enter a location keyword." Success toast "Saved. Affected RFPs marked for recalculation."
   - S12.2: the exception is saved and an overlap warning shows: "Overlap warning: "{new}" overlaps "{existing}". Check which one should apply."
   - A save that conflicts with an active taught location rule is **blocked** and names the rule with a link to Rules (FR-AD-06, AC-AD-06). The design shows the blocked save only on S13.1; reuse that pattern and wording.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/location-exceptions` | Table |
| POST | `/location-exceptions/test` | `{ location }` → `{ kind: exception\|cbd\|none, keyword?, emirate?, sector? }` |
| POST | `/location-exceptions` | Create `{ keyword, emirate }` → saved row plus `overlaps?` warning; 409 `RULE_CONFLICT` with the taught rule |
| PATCH | `/location-exceptions/{id}` | `{ active }`; 409 `RULE_CONFLICT` |
| GET | `/cbd-sectors` | Abu Dhabi CBD sector list and examples |
| PUT | `/cbd-sectors` | Save the list `{ sectors, baseVersion }` |
| POST | `/cbd-sectors/test` | `{ plotNumber }` → `{ sector, isCbd, readable }` |
| GET | `/rules?affects=location&status=active` | Taught rules, read-only |

**Backend contract (backend README §6):** Create returns `overlaps` as a list. The test result adds `zone` and `provisional`, and drops `sector`. PATCH sends `baseVersion`. The CBD list items are sectors (`matchType` `sector_code`) or areas, each with a zone (W §2 decision 5): `PUT /cbd-sectors` sends `{ items: [{ id?, keyword, zone, matchType? }], baseVersion }`, with no `examples` block (show the plot-number test instead of server examples). `POST /cbd-sectors/test` returns `{ sector, isCbd, readable }`; an unreadable sector returns `readable: false` and `sector: null` (W13). The taught-rule list uses `affects=location`. Backend: B19.

## Mock data
Invented: two exceptions (for example "Example Island" → Ras Al Khaimah, "Example Port" → Sharjah), a third that overlaps one of them for S12.2, a short invented CBD sector list with five plot-number examples, plot-number test answers (CBD, non-CBD, not readable), one taught rule.

## States
- Table loading, empty ("No location exceptions yet."), error.
- Test running and error.
- CBD list loading and error; save running; 409 → reload.
- Plot-number test running and error.
- Add running; overlap warning; blocked by a taught rule.

## Validation
- Keyword required; emirate required.
- CBD sector codes: non-empty, no duplicates.
- Plot number: required, up to 100 characters.
- Server 422 on fields.

## Accessibility
- Test result and overlap warning announced via `role="status"` (as in the design); a blocked save uses `role="alert"`.
- Turn on / Turn off buttons name the row ("Turn off Example Island").
- Tables have headers.

## Tests
- S12.1: each of the three result texts.
- S12.2: adding an overlapping keyword saves it and shows the warning.
- Toggle switches On/Off and shows the toast.
- CBD section renders examples; View opens the list dialog; Edit adds and removes entries and saves.
- Plot-number test: a listed sector shows CBD; a sector not on the list shows non-CBD; `readable: false` shows "The sector cannot be read from this plot number."
- Taught rules have no edit actions, only the two links.
- A conflict with a taught rule blocks the save and names the rule.

## Built (G8)
- The plot-number examples table shows the design's five examples as fixed text: the backend has no `examples` block.
- The test tool's CBD result names the matched list `keyword` (the contract drops `sector`); the exception result uses `emirate.name`.
- The CBD editor lists each sector or area with its zone (labels for the five rate-zone codes are ours: Abu Dhabi CBD, Abu Dhabi non-CBD, Al Ain CBD, Al Ain non-CBD, Al Dhafra). New entries are `sector_code`. Empty: "Enter a sector code or area."; duplicate: ""{keyword}" is already in the list." (ours). A 409 shows the server message in the dialog and reloads the list into it.
- Plot-number test texts as in Build 3; a plot number over 100 characters: "Use up to 100 characters." (ours).
- Toggle and add errors: `VERSION_CONFLICT` shows the server message as a warning and reloads; `RULE_CONFLICT` uses the S13.1 wording ("Save blocked: "{keyword}" to {emirate} conflicts with active rule {ruleId} ({ruleText}).") with "Resolve in Rules", shared with S13 in `pages/admin/TaughtRules.jsx`.
- The overlap warning names every overlapping keyword.
- Taught-rule columns show the rule's `when` and `then`. "Edit in Rules" links to `/admin/rules`, "History" to `/admin/rules/history?rule={id}`.

## Out of scope
Editing taught rules here (S16).

## Done
- [ ] README §5 checklist
