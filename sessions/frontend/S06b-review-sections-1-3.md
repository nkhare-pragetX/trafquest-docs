# S06b Review: sections 1–3

**Branch:** `feature/fe-s06b-review-sections-1-3` · **Depends on:** S06a · **Status:** see [README](README.md) §2

## Goal
Engineers see the jurisdiction and the development structure the platform applied, the two judgements every later step depends on, and override them with a reason when they are wrong. Nothing here is confirmed (FRD update, README §4): only flagged items need the engineer.

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | Sections 1, 2, 3 |
| S06.1 | `project/Review-SourceStated.dc.html` | Section 1 with the Emirate source open |

## Route
`/rfps/:rfpId/review?section=1|2|3`.

## Build
1. **Section 1 Jurisdiction**. Subtitle "Step 1. The emirate comes from the plot, not the letterhead." Four fields, each with a C02 source line: Emirate of the plot (with the region for Abu Dhabi, for example "Abu Dhabi, region Al Ain"); Manual and authority; Rate variant (with the sector that decided it, for example "Abu Dhabi CBD, sector RT6"; "Not applicable" for the Dubai manual); Location exceptions. Each field also shows what decided it: detection, location exception, taught rule or engineer override. Actions "Change emirate", "Change manual", "Change rate variant" (dialogs; the design shows only the first, the FRD allows all three). An unreadable sector or an applied location exception appears as a flag (section 9), not as a confirm step.
2. **Section 2 Development structure**. Subtitle "Step 2. Signals found in the documents and what they point to." Table Signal | Found | Source (C02). Result line, for example "Regular TIS, one plot: one TIS, one TG sheet". Action "Change development type" (dialog). Covers the grouping too (one master plan, several separate plots, existing plus proposed). Flagged only when the signals are mixed or weak.
3. **Section 3 Existing development and phasing**. Subtitle "Step 2 order: phase filter, add existing, sum subplots." Result text and source line. Read-only.
4. **Change dialog** (F03 `Modal`), shared with S06c, built here with four variants. Every variant here has "Reason (required, audited)":

   | Dialog | Warning | Field |
   |---|---|---|
   | Change emirate | "This recalculates from Step 1." | New emirate (**select** from published emirates, not free text) |
   | Change manual | "This recalculates from Step 1." | Manual (**select** from published manuals) |
   | Change rate variant | "This recalculates from Step 1." | Rate variant (**select** from the manual's variants; shown only for the Abu Dhabi manual) |
   | Change development type | "This recalculates from Step 2." | Development type (**select** from the allowed types) |

   Buttons "Cancel" and "Apply change". On success, toast: the warning rewritten as done, for example "Done: recalculated from Step 1."
5. What changed after a recalculation (new flags, new values) comes from the server response; reload the review.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/corrections` | `{ fieldId: 'emirate' \| 'manual' \| 'rateVariant' \| 'developmentType', value, reason, baseVersion }` (shared with C03b) |
| GET | `/manuals`, `/manuals/{id}/rate-variants`, `/development-types` | Select options |

## Mock data
Design-shaped, invented: Emirate Dubai from `Affection_Plan.pdf` p1 (97); manual "Dubai manual, RTA" (derived); rate variant "Not applicable" (Dubai manual); location exceptions "No match" (derived); signals table with three rows; section 3 "No phases and no existing building on the plot."

## States
- Change running: busy button.
- Error in the dialog: `Alert` in the dialog; dialog stays open.
- 409: S06.8 banner (S06e) and reload.

## Validation
The dialog field is required; the new value must differ from the current one ("Pick a different emirate."). Reason required, at least 10 characters (same rule as S06d).

## Accessibility
- Dialog follows F03.

## Tests
- Section 1 shows four fields with source lines and what decided each; no confirm button.
- Change emirate: dialog, warning text, reason required, posts, toast, review reloads.
- Change manual and change rate variant (rate variant hidden for the Dubai manual).
- Section 2 table and change development type (reason required).
- Section 3 read-only (no buttons).

## Out of scope
Change class and quantity dialogs (S06c).

## Done
- [ ] README §5 checklist
