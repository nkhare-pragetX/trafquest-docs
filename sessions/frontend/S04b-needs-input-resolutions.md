# S04b Needs input: no reply and no manual

**Branch:** `feature/fe-s04b-needs-input-resolutions` · **Depends on:** S04a · **Status:** see [README](README.md) §2

## Goal
Finish the Needs input screen: what to do when the client does not reply, and what to do when the plot's emirate has no default manual.

## Design
| Case | File | State |
|---|---|---|
| S04.2 | `project/NeedsInput-ProfFigure.dc.html` | No reply: professional figure |
| S04.3 | `project/NeedsInput-Wait.dc.html` | No reply: keep waiting |
| S04.4 | `project/NeedsInput-Close.dc.html` | No reply: close as not quotable |
| S04.5 | `project/NeedsInput-NoManual.dc.html` | No default manual: correct the emirate |
| S04.6 | `project/NeedsInput-NoManualAdmin.dc.html` | No default manual: change reference data |
| S04.7 | `project/NeedsInput-NoManualClose.dc.html` | No default manual: close |

## Route
`/rfps/:rfpId/needs-input` (same page as S04a). The chosen path can be in the URL (`?path=professional-figure`).

## Build
**Missing data, step 3 (no reply):**
- S04.2 **Professional figure**: per missing item, a value the engineer sets with a required reason (audited). Submitting resumes the calculation.
- S04.3 **Keep waiting**: "Remind me on" date; the RFP stays in Needs input and shows the date in S02a.
- S04.4 **Close as not quotable**: required reason; confirm dialog; then go to S05.

**No default manual** (the API says `kind: 'no-manual'`; the page shows this variant instead of the gaps table):
- S04.5 **Correct the emirate**: pick the right emirate and add a source note; the RFP restarts from Step 1.
- S04.6 **Change reference data**: "Onboard" (link to S11 for that emirate) or "Force manual" (pick a manual from another emirate) with a required reason.
- S04.7 **Close**: required reason; confirm; go to S05.

Copy exact labels and texts from each case file.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/needs-input/professional-figures` | `{ values: [{ gapId, value, reason }], baseVersion }` |
| POST | `/rfps/{id}/needs-input/wait` | `{ remindOn }` |
| POST | `/rfps/{id}/close` | `{ reason, baseVersion }` |
| POST | `/rfps/{id}/emirate` | `{ emirate, sourceNote, baseVersion }` |
| POST | `/rfps/{id}/manual-override` | `{ manualId, reason, baseVersion }` |
| GET | `/manuals` | Manuals for Force manual (shared with C03c) |

## Mock data
Invented: one gap for professional figure; an RFP whose plot is in an emirate with no default manual (the FRD names Ajman, Umm Al Quwain and Fujairah; use "Example Emirate" in mocks).

## States
- Each submit: busy button; error `Alert` in its panel; `VERSION_CONFLICT` reloads with a banner.
- Manuals loading and error in the Force manual select.

## Validation
- Professional figure: value and reason required for each item; value type per gap.
- Remind-me date: required, today or later.
- Close: reason required (at least 10 characters, to keep the audit useful; confirm with the user).
- Correct emirate: emirate and source note required.
- Force manual: manual and reason required.

## Accessibility
- The three no-reply paths are a radio group (pills); the panel for the chosen path follows it in the DOM.
- Confirm dialogs follow F03.
- Date input labelled, with the format in the hint.

## Tests
One test per case S04.2–S04.7: right inputs, validation messages, request body, and where the user goes after.

## Out of scope
The emirate onboarding itself (S11).

## Done
- [ ] README §5 checklist
