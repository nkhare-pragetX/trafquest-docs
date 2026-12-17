# S10a Rates: class tree and editor

**Branch:** `feature/fe-s10a-rates-editor` · **Depends on:** S09 · **Status:** see [README](README.md) §2

> **Q4 decided** (README §4, FRD update): while any RFP is processing, the rate edit and publish controls are **disabled** and "Rate change is blocked till the current process is completed" is shown; the controls return when processing ends. The design does not show it.

## Goal
Users browse a manual's land-use classes and edit a class and its trip rates in a **draft**. Published rates never change in place.

## Design
| Case | File | State |
|---|---|---|
| S10 | `project/AdminRates.dc.html` | Manual select, class tree, class editor, rate grid |

## Route
`/admin/rates`. Manual and class in the URL: `?manual=dubai&class=112`.

## Build
`src/pages/admin/rates/RatesPage.jsx`:
1. Header: `<h1>` "Rates" and the intro "Classes and their weekday and weekend rates for each manual. Edits collect in a draft; publishing creates the next rate-table version and marks the RFPs that use the changed classes." "Manual" select ("Dubai (RTA)", "Abu Dhabi (ITC)"); badge "Published v{n}"; badge "Draft: {n} changed values" when the draft has changes.
2. Actions: "Add class", "Import revised workbook", "Review and publish", "Discard draft". The last two are disabled while the draft has no changes. S10b builds Add class, Import and Review and publish. "Discard draft" is here: confirm first, then toast "Draft discarded." (the design discards at once; we keep a confirm because it deletes work).
3. Left, `nav` "Classes": search "Find a class by code or name" (placeholder "112 or supermarket") filters by code or name; tree group ("100 Commercial Group") > category ("110 Shopping Malls/Centres") > class button "{code} {name}", with an "Edited" badge on classes changed in the draft. No result: "No class matches." Nested lists of buttons are enough (the ARIA tree pattern is optional).
4. Right, section "Class editor":
   - `<h2>` "{code} {name}" and the path "100 Commercial Group > 110 Shopping Malls/Centres > 112".
   - "Class name" input. "Class code" shown read-only with "fixed; add a new class to use a new code".
   - Abu Dhabi manual only: "Rate variant (Abu Dhabi manual)" select with "Applies to all Abu Dhabi variants", "Abu Dhabi CBD", "Abu Dhabi non-CBD", "Al Ain CBD", "Al Ain non-CBD (also used for Ras Al Khaimah)", "Al Dhafra"; help text "Which of the five variants this code suffix is used for. Step 1 picks the variant from the plot's region and CBD sector." Change toast: "Variant mapping saved to the draft."
   - "Variable (unit the rate is per)": a button showing the current variable (`aria-expanded`) that opens the fixed list "{variable} · {factor}" (for example "100 Sqm of GFA · 0.01"); note "Conversion factor follows the variable." Picking a variable sets its factor.
   - "Conversion factor" input. When it differs from the variable's standard factor, "Reason for a non-standard factor (required)" appears.
   - Parking fields from the manual's schema, not hard-coded: Dubai "Parking rate"; Abu Dhabi "Parking, employees or residents", "Parking, visitors", "Parking, buses or trucks".
   - "Weekday" / "Weekend" toggle and "Copy weekday to weekend" (toast "Weekday rates copied to weekend in the draft.").
   - Rate grid, columns "Period | Rate | In (share) | Out (calculated)", rows "AM peak hour", "LT peak hour", "PM peak hour", "Peak hour generator". Out = 1 − In, read-only; it shows "Enter In" when In is empty and "Check In" when In is outside 0 to 1. Note under the grid: "Out is always 1 minus In, so a split can never fail to add up. In must be between 0 and 1."
   - New class still missing rates (S10.2, built in S10b): status "New class in the draft. Enter the rate and the In share for all four periods, on Weekday and on Weekend ({n} of 8 rows done). It cannot be published until all are filled."
5. Every edit writes to the draft (autosave with `baseVersion`). The first edit creates the draft.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/manuals` | Manuals with published version, draft change count and `ratesLocked` (true while any RFP is processing) |
| GET | `/manuals/{id}/classes?version=draft\|published` | Tree, with an `edited` flag per class in the draft |
| GET | `/manuals/{id}/classes/{code}?version=` | Class detail: name, variable, factor, factor reason, parking, Abu Dhabi variant, weekday/weekend rate and In |
| GET | `/manuals/{id}/variables` | Fixed variable list with standard factors |
| PUT | `/manuals/{id}/draft/classes/{code}` | Save to draft `{ ..., baseVersion }`; 423 `RATES_LOCKED` while an RFP is processing (Q4) |
| DELETE | `/manuals/{id}/draft` | Discard draft |

**Backend contract (backend README §6):** The Abu Dhabi rate variant is `appliesToZones` (a list of zones; 113-A covers two), not one of five choices. `DELETE /draft` takes `?baseVersion=`; the first edit sends `baseVersion: null`. Backend: B18.

## Mock data
Invented: two manuals (Dubai with 1 parking field, Abu Dhabi with 3, names as above), published v12, a small tree (2 groups, 3 categories, 6 classes), weekday and weekend rate and In (share 0 to 1) for the four periods. Values invented, **not** copied from the real rate sheets or the design.

## States
- Tree loading, empty search ("No class matches."), error.
- Editor loading; class not found (bad URL) → message and clear selection.
- Locked (`ratesLocked` true): `Alert` "Rate change is blocked till the current process is completed", fields read-only, Add class / Import revised workbook / Review and publish / Discard draft disabled. Refetch every 10 seconds while locked so the controls return when processing ends.
- Save error per field; a 423 `RATES_LOCKED` on save (lock started after load) switches to the locked state.
- 409 → reload the class with a banner.

## Validation
- Rates: numbers ≥ 0 with the manual's decimal places. In: a share between 0 and 1 (Out shows "Check In" otherwise).
- Non-standard factor needs a reason (FRD AC-AD-01).
- Server 422 details on fields.

## Accessibility
- Tree groups and categories are labelled lists; search results announce the count.
- Rate grid is a table with inputs labelled "{period} rate" and "{period} In" (as in the design).
- Weekday/Weekend are a toggle group with the pressed state exposed.
- The variable button exposes `aria-expanded`.

## Tests
- Manual switch loads its tree and parking fields (1 for Dubai, 3 for Abu Dhabi); the variant select shows only for Abu Dhabi.
- Search filters the tree; no match shows "No class matches."
- Editing a rate saves to the draft, marks the class "Edited" and shows "Draft: 1 changed values".
- Out shows 1 − In, "Enter In" when empty, "Check In" when In is 1.2.
- Non-standard factor without reason → error.
- Copy weekday to weekend fills Weekend and shows the toast.
- Locked response shows the message and makes fields read-only.
- Discard confirm deletes the draft and shows "Draft discarded."

## Built (G7)
- The Manual select shows "{name} ({authorityCode})" from `GET /manuals` ("Dubai (RTA)"); `name` alone stays "Dubai" for the C03c scope list ("Dubai manual only"). Manuals without a published version (onboarding, S11) are not listed. The URL uses the manual `code` (`?manual=dubai&class=112`).
- Each field saves on leaving it (one PUT per change, run one after another so each sends the lock version the previous one returned). The variable, the variant and Copy weekday to weekend save at once.
- The rate variant select maps to `appliesToZones`: "Applies to all Abu Dhabi variants" is `[]`, a variant is `[code]`; a class that already covers two zones (113-A) shows them as one extra option ("Abu Dhabi CBD and Al Ain CBD"). Options come from the tree's `rateVariants`. The tree filter by variant (`?variant=`) is not built: no design control for it.
- An In outside 0 to 1 is not sent (the server refuses it); Out shows "Check In" until it is corrected. A negative or non-numeric rate shows "Enter a number of 0 or more." under the row.
- A non-standard factor saves only with its reason; without it the reason field shows "Enter a reason for a non-standard factor."
- Discard asks "Discard the draft?" / "The {n} changed values in the {manual} manual draft are deleted. Published rates do not change." (ours).
- No class in the URL: "Pick a class from the list." A class not in the manual: "Class {code} was not found in the {manual} manual. Pick a class from the list."
- The lock is page-wide (`ratesLocked` on any manual): the message, a disabled editor (`fieldset disabled`) and disabled actions; `GET /manuals` is polled every 10 s while locked.

## Out of scope
Add class, import, review and publish (S10b). The CBD sector list (S12).

## Done
- [ ] README §5 checklist
- [ ] Locked state (Q4) built and tested: disabled controls, message, controls return when unlocked
