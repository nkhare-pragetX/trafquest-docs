# S06c Review: sections 4–6 and the change dialogs

**Branch:** `feature/fe-s06c-review-sections-4-6` · **Depends on:** S06b · **Status:** see [README](README.md) §2

## Goal
Engineers check the client's TG table against the platform, the class chosen for each land use, and every quantity with its evidence, and correct them once or teach a rule.

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | Sections 4, 5, 6 |
| S06.2 | `project/Review-SourceConflict.dc.html` | Section 6 with a conflicting quantity |
| S06.3 | `project/Review-SourceNone.dc.html` | Section 6 with an assumed quantity |
| S06.4 | `project/Review-ChangeClass.dc.html` | Change class dialog, "Teach a rule" chosen |
| S06.5 | `project/Review-ChangeQty.dc.html` | Change quantity dialog |

## Route
`/rfps/:rfpId/review?section=4|5|6`.

## Build
1. **Section 4 Client TG table**. Subtitle "Used as a starting point only. Every class and number is re-checked." Table Client line | Client class | Platform class | Result | Source. Result badges: "Changed" (warn), "Same" (ok), "Added" (warn). Read-only.
2. **Section 5 Land-use matching**. Subtitle "Step 3. Each class shows what set it: RFP override, active rule, dictionary or manual baseline." Table Line | Class | Set by | Source | action.
   - Set by: "Dictionary", "Manual baseline, nearest class", "Your correction", or a link "Set by rule {id} v{n}" to S17. Clear matches are applied with no flag; only judgement calls, nearest-class and unreadable lines are flagged (FRD E8).
   - Action "Change class" (dialog).
   - Excluded lines (exclusion rule) show "Include if public" / "Exclude again". Ask the backend whether this toggle recalculates; the design shows no recalculation message.
3. **Section 6 Quantities and evidence**. Subtitle "Steps 4 and 5. Basis and ladder rung for every quantity." Table Line | Quantity | Basis (Stated / Derived / Assumed) | Rung | Source | "Change".
4. **Change dialog**, two more variants of the S06b dialog, with a learn choice:

   | Dialog | Warning | Field | Note |
   |---|---|---|---|
   | Change class | "This recalculates from Step 4." | New class code (**searchable select** from the manual's classes) | no |
   | Change quantity | "This recalculates from Step 6." | New quantity (number + unit) | "Note (required)" |

   Learn choice "How should this correction be used?": "Correct once (this RFP only)" (default) or "Teach a rule". Help: "Teach a rule applies this change here and opens the rule builder in the chat, prefilled. A confirmed rule applies from the next RFP."
   - Success toast adds " Applied to this RFP only." or " Applied to this RFP. Finish the rule in the chat rule builder."
   - "Teach a rule" calls `openTeach(prefill)` (C03c). S06.4 prefill: Step 3, "Wording maps to class", When 'Land use reads "{line text}"', Then "Class {code}". S06.5 prefill: Steps 4 and 5, "Preferred quantity source", When "Quantity is {line}", Then free text.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/corrections` | `{ fieldId, value, note?, baseVersion }` (shared) |
| POST | `/rfps/{id}/review/lines/{lineId}/inclusion` | `{ included, baseVersion }` |
| GET | `/manuals/{manualId}/classes?q=` | Class picker |

## Mock data
Design-shaped, invented: client table rows (superseded class changed, same class, added class with no source, score 30); land-use rows set by dictionary, nearest class, rule `R-900 v2`, exclusion; quantity rows Derived (ladder 1, 3 inputs), Assumed (ratio 5 percent, no source), Stated with two documents disagreeing.

## States
As S06b. Class picker loading and no-match ("No class matches '{q}'.").

## Validation
- Change class: a class must be picked and differ from the current one.
- Change quantity: number greater than 0; note required ("Enter a note: it is saved to the audit log."). The design labels the note "(required)" but does not check it; we do.

## Accessibility
- Learn choice is a radio group with a legend.
- After "Teach a rule", focus moves to the rule builder in the chat (C03c), with a toast explaining why.
- Badges are text.

## Tests
- Section 4 badges and the no-source row.
- Section 5: "Set by rule" link target; Change class dialog; inclusion toggle.
- S06.4: Teach a rule applies the change and opens the rule builder with the prefill.
- S06.5: Change quantity requires a note; correct-once toast text.
- Section 6 opens C01 for derived, assumed and conflict quantities.

## Out of scope
Sections 7–9 (S06d).

## Done
- [ ] README §5 checklist
