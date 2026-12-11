# S06b Review: sections 1–3

**Branch:** `feature/fe-s06b-review-sections-1-3` · **Depends on:** S06a · **Status:** see [README](README.md) §2

## Goal
Engineers confirm the jurisdiction and the development structure, the two judgements every later step depends on, and read the existing-development result.

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | Sections 1, 2, 3 |
| S06.1 | `project/Review-SourceStated.dc.html` | Section 1 with the Emirate source open |

## Route
`/rfps/:rfpId/review?section=1|2|3`.

## Build
1. **Section 1 Jurisdiction**. Subtitle "Step 1. The emirate comes from the plot, not the letterhead." Four fields, each with a C02 source line: Emirate of the plot; Manual and authority; Rate variant; Location exceptions. Action "Change emirate" (dialog). "Confirm section" → badge "Confirmed".
2. **Section 2 Development structure**. Subtitle "Step 2. Signals found in the documents and what they point to." Table Signal | Found | Source (C02). Result line, for example "Regular TIS, one plot: one TIS, one TG sheet". Action "Change development type" (dialog). "Confirm section".
3. **Section 3 Existing development and phasing**. Subtitle "Step 2 order: phase filter, add existing, sum subplots." Result text and source line. Read-only.
4. **Change dialog** (F03 `Modal`), shared with S06c, built here with two variants:

   | Dialog | Warning | Field |
   |---|---|---|
   | Change emirate | "This resets all confirmations from Step 1 and recalculates from Step 1." | New emirate (**select** from published emirates, not free text) |
   | Change development type | "This resets confirmations from Step 2 and recalculates from Step 2." | Development type (**select** from the allowed types) |

   Buttons "Cancel" and "Apply change". On success, toast: the warning rewritten as done, for example "Done: reset all confirmations from Step 1 and recalculated from Step 1."
5. Reset rules come from the server response. Expected: change emirate resets sections 1 and 2; change development type resets section 2.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/review/sections/{n}/confirm` | `{ baseVersion }` |
| POST | `/rfps/{id}/corrections` | `{ fieldId: 'emirate' \| 'developmentType', value, baseVersion }` (shared with C03b) |
| GET | `/manuals`, `/development-types` | Select options |

## Mock data
Design-shaped, invented: Emirate Dubai from `Affection_Plan.pdf` p1 (97); manual "Dubai manual, RTA" (derived); rate variant "Non-CBD" (derived); location exceptions "No match" (derived); signals table with three rows; section 3 "No phases and no existing building on the plot."

## States
- Confirm and change running: busy buttons.
- Error in the dialog: `Alert` in the dialog; dialog stays open.
- 409: S06.8 banner (S06e) and reload.

## Validation
The dialog field is required; the new value must differ from the current one ("Pick a different emirate.").

## Accessibility
- "Confirm section" changes to a status "Confirmed" announced through `role="status"`; focus moves to the next section link in the nav (or stays, if the user prefers; keep it predictable).
- Dialog follows F03.

## Tests
- Section 1 shows four fields with source lines; confirm posts and updates the nav badge.
- Change emirate: dialog, warning text, posts, toast, sections 1 and 2 back to "Confirm".
- Section 2 table, confirm, change development type.
- Section 3 read-only (no buttons).

## Out of scope
Change class and quantity dialogs (S06c).

## Done
- [ ] README §5 checklist
