# S06a Flags: page, result and flag list

**Branch:** `feature/fe-s06a-flags-page` · **Depends on:** C01, C02, C03b · **Status:** see [README](README.md) §2

## Goal
One page with the result of the calculation and every flag to review. For each flag the engineer opens the Source, fixes it in the chat (S06b), or keeps it. Nothing else needs confirming (FRD: only flagged values are reviewed).

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | S06 Flags: result and every flag on one page |
| S06.1 | `project/Review-SourceStated.dc.html` | Case of S06: Source opened on a stated value |
| S06.2 | `project/Review-SourceConflict.dc.html` | Case of S06: Source: two documents disagree |
| S06.3 | `project/Review-SourceNone.dc.html` | Case of S06: Source: assumed value, no source |

All S06 case files are the base screen opened in a preset state; they add no new markup.

**Not built from the design file:** `Review.dc.html` still contains code for nine review sections, "Change emirate / development type / class / quantity" dialogs and a level "Keep / Set" box, but its page template never renders or opens them. They are leftovers, not part of the design. Corrections go through Fix in the chat (S06b). Overrides the FRD asks for that the chat does not cover are README §4, Q12.

## Route
`/rfps/:rfpId/review`. The open source can be in the URL: `?source=<valueId>`.

## Build
`src/pages/review/ReviewPage.jsx` and `src/features/review/`:
1. Back link "Back to workspace".
2. `PageHeader`: `<h1>` RFP name; meta "{reference} · [{n} flags to review | All flags reviewed] · {emirate} ({authority}) · Governing {period} {trips} trips · Level {n} · Revision R{n} · Changes autosave". The badge is warn until all flags are reviewed, then ok. The "Proceed to output" area is a slot here; S06d builds it.
3. Two columns: main content and the Source panel (C01 inline `aside`) on the right. On narrow screens the Source panel becomes the C01 drawer.
4. **Result** card: "Result" "{level} TIS" with "{manual}, {authority} bands" (for example "Level 2 TIS", "Dubai manual, RTA bands"); the four totals "AM", "LT", "PM (governing)" (the governing one marked in text and bold), "PHG (never governs)"; note "The calculation ran to the end on weekday rates. Low-confidence values, missing information and skipped documents are listed below as flags." The governing period is the highest of AM, LT and PM; **PHG is never governing**, even when it is higher.
5. **Flags to review**: heading, text "Only the items the rule book flags, every low-confidence value, missing information and skipped documents, most likely to change the level first. For each: Source to see the evidence, Fix to correct it in the chat, or Keep.", and the counter "{reviewed} of {total} reviewed".
   - One card per flag, in the server's order: title (bold); detail; the C02 source line of the flagged value; buttons "Source", "Fix", "Keep".
   - When the flagged value is also Low confidence and the title is not already "Low confidence: …", the detail ends with " · Low confidence ({score})".
   - Automatic low-confidence flags come from the server, titled "Low confidence: {value title}" with the detail "Score {n}. Check the source, then keep or fix it." **Do not compute flags in the browser** (the design mock adds them itself).
   - "Source" opens C01 on that value. "Keep" closes the flag as "Kept". Keep is not shown on a `missing` or `no_default_manual` flag (S06c; FRD 1.1 E9). A closed flag shows its label ("Kept" or "Fixed") and "Undo"; Undo reopens it with the toast "Undone. The flag is open again." A fixed flag also shows "Fixed: {how}" under its detail (S06b).
   - "Fix" is built in S06b. In this session it calls `onFix(flag)` (a stub until S06b).
6. **Conflict pick** from C01 ("Use {value}", S06.2): posts the choice, then shows the toast "Using {value} from {file}. Recalculated from Step 6." and reloads the page. If the conflict was opened from Fix, S06b closes the flag instead.
7. Register chat context (C03a): label "{RFP name} ({reference})", values with sources (for /source), correctable fields (for /correct).
8. Assumption block and email: S06c. Proceed gate and banners: S06d.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{id}/review` | Header facts, version, result (level, manual, authority, totals AM/LT/PM/PHG, governing period), `flags: [{ id, title, detail, valueId, lowScore?, state: 'open' \| 'kept' \| 'fixed', how? }]`, values in the C02 shape |
| POST | `/rfps/{id}/flags/{flagId}/keep` | `{ baseVersion }` |
| POST | `/rfps/{id}/flags/{flagId}/reopen` | Undo `{ baseVersion }` |
| POST | `/rfps/{id}/values/{valueId}/choice` | `{ optionIndex, baseVersion }` for conflict picks |

All writes send `baseVersion`; a 409 shows the S06.8 banner (S06d).

**Backend contract (backend README §6):** Flags add `number`, `kind`, `reason`, `alsoReasons`, `blocking`, `effect`, `fixField { fieldId, label }` and `closedBy`. The payload adds `counts`, `correctableFields`, `recalculating`, `outOfDate`, `result.levelLabel`, `bandsText`, `levelText`, `ratesVersion`, `developments[]` (BQ21) and `header.status` (the eight FRD 1.1 statuses; there is no `stage` field). A missing value leaves its line out of the totals: `result.provisional` and `result.leftOut` (FQ9, S06c). `result.totals` and `result.governing` are null only for a development flagged `no_default_manual` or with no emirate found. Keep, reopen and choice return `{ review, nextFlagId }`; a conflict pick also closes its flag. Backend: B13a, B13b.

## Mock data
An invented RFP shaped like the design example ("Example Tower", `RFP-0000-151`, Dubai, RTA, Governing PM 527, Level 2, R0; totals AM 312, LT 401, PM 527, PHG 540) with flags of these kinds: governing within the review band of the 500 threshold; an assumed quantity with no source (Plan B); a quantity two documents disagree on (600 vs 650 sqm); a judgement-call class (116 or 112); a superseded client class (711 replaced by 701); and automatic low-confidence flags. Values for S06.1 (stated, 97), S06.2 (conflict, score 55, agreement 30) and S06.3 (assumed, score 30, capped at Low).

## States
- Loading: result and flag-card skeletons.
- No flags: "No flags on this RFP." and the counter "0 of 0 reviewed" (ok).
- RFP not in "Flags to review": redirect to the right screen (S02a status table).
- Error: `ErrorState`.
- Keep, Undo and conflict pick: busy buttons; errors as a toast or in the panel (C01).

## Validation
None in this session.

## Accessibility
- Each flag card is an `article` with its title as heading; the buttons' accessible names include the flag title ("Keep: Retail GFA has no source").
- Keep and Undo announce the new state through `role="status"`; focus stays on the card.
- The totals are a definition list or table with labels; "governing" and "never governs" are text, not colour.
- DOM order: header → result → flags → source panel.

## Tests
- Result: PHG 540 above PM 527 does not change governing; "PM (governing)" is marked.
- Flags render in server order with source lines; a low-confidence flagged value shows " · Low confidence ({score})".
- Keep → "Kept" and Undo → open again with the toast; the counter and header badge update.
- S06.1, S06.2, S06.3: `?source=` opens the panel on that value with the right kind.
- S06.2: "Use 650 sqm" posts the choice and shows the toast.
- Redirect when the status is not "Flags to review".

## Out of scope
Fix in the chat (S06b), missing information and the assumption email (S06c), proceed gate and banners (S06d).

## Build decisions (G4)
- Built from the design version `1797419624-7080`, which has the same S06 layout and texts as this file.
- The page reads the B13a payload as written in "Backend contract" above, with no change of shape. Keep, Undo and a conflict pick store the `review` they return; a 409 reloads it and shows the server message as a toast until S06d adds the S06.8 banner.
- Keep announces "Kept: {title}" in a `role="status"` region and focus goes to the flag card (an `article` with `tabIndex=-1`). Undo shows the toast.
- A card shows Source only when its flag has a value, Fix only when it has `fixField`, and Keep only when `canKeep`.
- The conflict toast takes its step from `recalculatedFromStep` in the response.
- Mock: six flags in the order of B13a rule 4, with flag 5 already Kept. The values reuse the C01 mock values (stated 97, conflict 55 with agreement 30, assumed 30).

## Done
- [x] README §5 checklist
- [x] Review payload shape agreed with the backend and written here
