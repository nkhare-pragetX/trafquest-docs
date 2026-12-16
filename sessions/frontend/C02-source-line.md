# C02 Source line

**Branch:** `feature/fe-c02-source-line` · **Depends on:** C06 · **Status:** see [README](README.md) §2

## Goal
Under every extracted or calculated value, show in one short line where it came from and how sure we are. Activating the line opens the Source panel on that value.

## Design
- `project/C02-SourceLine.dc.html` (kinds Stated, Derived, Conflict, No source, and Open).
- In use: S08 TG sheet, the quantity of each row (`Output.dc.html`, `Output-RowSource.dc.html` S08.6).
- S06 (`Review.dc.html`): each flag card shows the same line text under the flag, and a separate "Source" button opens C01. The C02 board still says "every value in sections 1 to 8, and each flag in section 9"; the S06 screen no longer has sections. The S06 session decides whether its line is this button or plain text.

## Route
None.

## Build
1. **The shared value-source shape**, in `src/features/sources/shape.js` (JSDoc types). Used by C01, C02, S06, S08. Agree it with the backend:
   ```js
   {
     id, label, value,
     kind: 'stated' | 'derived' | 'conflict' | 'none',
     confidence: { score, parts: { ocr, model, grounding, agreement }, note },  // note: backend reason text
     stated:   { documentId, fileName, page, pageCount, section, quote, modelReading, basis },
     derived:  { explanation, inputIds: [] },
     conflict: { options: [{ documentId, fileName, page, pageCount, section, quote, modelReading, value }], chosenIndex },
     none:     { short, text },
     setByRule: { ruleId, version } | null,
   }
   ```
2. `src/components/SourceLine/`: a `<button>` whose label depends on the kind:
   - stated: "{fileName} · p{page} · {section}"
   - derived: "Derived from {n} values" (use "1 value" for one input; the design says "1 values")
   - conflict, not chosen: "{n} documents disagree"
   - conflict, chosen: "{fileName} · p{page} (chosen)"
   - none: "No source: {short}"
   - then the C06 badge.
   - Tone by kind (design `.srcl`): stated neutral, derived `info`, conflict `warn`, none `bad`.
   - `active` prop: outlined while this value is open in C01 (design row "Open").
3. Tooltip (F03) with the quote for stated values. The quote is also in the Source panel, so the tooltip is a shortcut, not the only place.
4. `onOpen(valueId)` prop. The screen decides whether that opens the inline panel (S06) or the drawer (S08).

## API and mock data
No calls. Mock one value of each kind, taken from the design's examples but invented: `Affection_Plan.pdf` p1 "Plot details" High 97; a derived value from 3 inputs; a conflict between `Area_Sheet.pdf` 600 sqm and an email 650 sqm (Low 55); an assumed value "No source: assumed" (Low 30).

**Backend contract (backend README §6):** Backend shape (B13a): values add optional `stated.folderPath`, `stated.sheetName`, `stated.cellRef` (the same on conflict options), `confidence.band` and `changedBy { userName, at, note, previousValue }`. `confidence` is null for a value an engineer set.

## States
Not applicable (pure display).

## Validation
Unknown `kind`: render "Source unavailable" with a neutral badge, and do not throw.

## Accessibility
- The button's accessible name includes the label and the badge text, for example "Source: Affection_Plan.pdf, page 1, Plot details. High 97". Read "p1" as "page 1" through a visually hidden expansion.
- 44px target height even though the text is small (pad the button).

## Tests
One test per kind for the label and tone; the plural rule; `active` shows the outline; `onOpen` is called with the value ID on click and on Enter; tooltip shows the quote on focus.

## Out of scope
The Source panel itself (C01).

## Done
- [x] README §5 checklist
- [ ] Value-source shape reviewed with the backend and recorded here
