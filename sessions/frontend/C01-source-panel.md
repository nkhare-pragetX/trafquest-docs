# C01 Source panel

**Branch:** `feature/fe-c01-source-panel` · **Depends on:** C02, F03 · **Status:** see [README](README.md) §2

## Goal
Show the evidence behind one value: the document page and quote it was read from, how it was calculated, which documents disagree, or why it has no source. Engineers check flagged values here during the review.

## Design
- `project/C01-SourcePanel.dc.html` (four states: Stated, Conflict, Derived, No source).
- Inline column on S06 `Review.dc.html`, opened by a flag's "Source" button: `Review-SourceStated.dc.html` (S06.1 Source opened on a stated value), `Review-SourceConflict.dc.html` (S06.2 Source: two documents disagree), `Review-SourceNone.dc.html` (S06.3 Source: assumed value, no source).
- Drawer (460px, right) on S08: `Output-RowSource.dc.html` (S08.6 TG sheet row opened to its source). S08 is the only drawer host in the design now.

## Route
None. The open value can be kept in the URL by the host screen (`?source=<valueId>`) so a link can open it; the host decides.

## Build
`src/components/SourcePanel/`, one content component used in two hosts:
- **Inline** (`<aside aria-label="Source panel">`) for S06.
- **Drawer** (F03 `Drawer`, heading "Source") for S08. On narrow screens the panel always opens as a drawer (design behaviour note).

Content:
1. Header "Source". "Close" button, `aria-label="Close source panel"`, shown when a value is open.
2. Empty state (inline only): "Select any source line under a value to open the document at the page it was read from."
3. "Value" and the label; "Confidence" with `ConfidenceParts` (C06): score "{score} ({Band})", the four part bars, and the backend's note ("Takes the score of its lowest input: {name}" or "Assumed values are capped at Low.").
4. "Set by rule {ruleId} v{version}" link to `/admin/rules/history?rule={ruleId}` when `setByRule` is present.
5. By kind:
   - **stated**: document viewer: file name; "Prev" / "Page {n} of {m}" / "Next" (`aria-label` "Previous page" / "Next page"); page preview with the quote highlighted, or "The referenced text is on page {n}." when the user pages away. Below: Quote, Section, Model reading, Basis. Button "Open full file" opens the file at that page in a new tab.
   - **derived**: "Derived. {explanation}", then "Calculated from" with one button per input, labelled "{input label}: {C02 line text}" (for example "Total GFA: Area_Sheet.pdf · p2 · Area schedule, row Total"); activating one opens that input in the same panel (keep a Back button to the previous value; the design has none, this is ours).
   - **conflict**: "Two documents give different values. Pick the one to use." (`role="status"`). One tab per option, "{fileName}: {value}" (F02 `Tabs`); viewer for the active tab; buttons "Open full file" and "Use {value}". The panel calls `onUseOption(valueId, optionIndex)`; the **screen** runs the change (it recalculates from Step 6) and shows its result.
   - **none**: "No source. {text}" (`role="status"`) and a host sentence passed in as a prop. Design texts: S06 inline "Untraceable values are raised as flags. Use Fix to correct it in the chat, or Keep."; S08 drawer "Untraceable values are raised as flags and must be acknowledged before you proceed."
6. **Workbook and zip sources** (FRD CR-01, CR-02; not in the design): a value read from an XLSX shows file, sheet name and cell or row reference instead of a page (no page preview, no paging; "Open full file" downloads the workbook). A file that came from a zip shows its folder path under the file name, so two files with the same name stay distinguishable.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/rfps/{rfpId}/values/{valueId}` | One value in the C02 shape (if the screen did not already load it) |
| GET | `/rfps/{rfpId}/documents/{documentId}/pages/{page}` | Page image plus highlight boxes for the quote |
| GET | `/rfps/{rfpId}/documents/{documentId}/file` | Original file, opened in a new tab (`#page={n}` for PDF) |

Security: open files with `rel="noopener noreferrer"`. If page images are served from the API origin, add that origin to `img-src` in the CSP in `vite.config.js` and in the production server config.

**Backend contract (backend README §6):** `GET …/pages/{page}?valueId=` returns `{ imageUrl, boxes }`, with boxes as fractions of the page (0–1); `?format=png` returns the image. `GET …/file?copy=pdf` returns the PDF copy of a DOCX. Backend: B07, B06a, B13a.

## Mock data
Invented, in the shape of the design: `Affection_Plan.pdf`, 3 pages, quote "Plot No. 0000000, Community: Example Marina, Emirate: Dubai", section "Plot details", model reading "97 percent", basis "Stated", 97 (parts 100/99/100/100). A derived value "Residential GFA: 50,000 sqm" from three inputs (one stated, one conflict, one assumed). A stated value from `Area_Statement.xlsx`, sheet "Areas", cell C7, folder path `Pack/Schedules/`. A conflict between `Area_Sheet.pdf` (600 sqm, p2 of 3) and "RFP email body" (650 sqm, p1 of 1), score 55, agreement 30. An assumed value, score 30, all parts 0. Use a plain grey placeholder image for page previews.

## States
- Loading value or page: skeleton in the viewer; the rest of the panel stays usable.
- Page image error: show the quote as text and "The page preview could not be loaded." with "Try again".
- "Use {value}" running: button busy; on error an `Alert` inside the panel.

## Validation
Page buttons disabled at the first and last page.

## Accessibility
- Inline panel is a labelled `aside`; drawer follows F03 focus rules.
- When a value opens in the inline panel, move focus to the panel heading; Close returns focus to the source line that opened it.
- The highlighted quote is also given as text (the image is `alt`-described as "Page {n} of {fileName}").
- Conflict tabs follow the tabs pattern.

## Tests
- S06.1: stated value shows file, "Page 1 of 3", quote, section, model reading, basis; Next/Prev change the page and show "The referenced text is on page 1." away from it.
- S06.2: two tabs; switching tabs changes the viewer; "Use 650 sqm" calls `onUseOption` with index 1.
- S06.3: no viewer, "No source. …" text, the S06 sentence "… Use Fix to correct it in the chat, or Keep.", score "30 (Low)" and "Assumed values are capped at Low."
- S08.6 (`Output-RowSource`): drawer opens on the row's value; the none sentence is the S08 one.
- Derived: input buttons open the input; Back returns.
- XLSX value: shows sheet and cell, no paging; zip file shows its folder path.
- Drawer host: focus trap and return.
- Empty state text; Close.

## Out of scope
- Running the conflict pick or any change (the screen does it).
- Editing documents. Annotating documents.

## Built (decisions made in the PR)
- Highlight boxes are read as `{ x, y, width, height }` page fractions (design data table). Confirm the field names with B07.
- Narrow screen means `max-width: 900px`: the inline host then renders the drawer.
- The highlight uses the warn tokens, not the design's yellow, to keep to tokens only.
- CSP `img-src` now includes the API origin (page images come from `?format=png`). The production server must send the same.
- After Back or opening a derived input, focus moves to the "Value" block so it is not lost.
- `describeSource` (C02 line text) moved to `src/features/sources/describe.js` so C01 can label the input buttons.

## Done
- [ ] README §5 checklist
- [ ] Page image endpoint agreed with the backend; CSP updated if needed
