# S06d Review: sections 7–9, flags and assumption email

**Branch:** `feature/fe-s06d-review-sections-7-9` · **Depends on:** S06c, C04 · **Status:** see [README](README.md) §2

## Goal
Engineers see the options and the TG sheet with the study level, decide the level when the result is close to a threshold, acknowledge every flag, and handle an assumption sent to the client.

## Design
| Case | File | State |
|---|---|---|
| S06 | `project/Review.dc.html` | Sections 7, 8, 9 |
| S06.6 | `project/Review-Flags.dc.html` | Flags and client assumption email (draft out of date) |

## Route
`/rfps/:rfpId/review?section=7|8|9`.

## Build
1. **Section 7 Options in the RFP**. Subtitle "Governing is worked out per option before an option is chosen." Text, for example "One option in this RFP. Governing PM 527 trips." with a source line. Read-only. If there are several options, list each with its governing figure.
2. **Section 8 TG sheet and study level**. Subtitle "Step 6. Weekday rates; PHG is shown and never governs."
   - Totals table: AM | LT | PM | PHG, with a derived source line. Mark the governing period (the highest of AM, LT and PM) in text, for example "PM (governing)". **PHG is never marked governing.**
   - Study level, for example "Level 2 (calculated)". A governing figure exactly on a threshold is already in the upper band (server-decided, every manual) and still shows the review band box below.
   - Review band box, only when the server says governing is inside the review band: heading "Governing is within the review band of the {threshold} threshold"; text with the swing inputs; "Keep Level {n}" → "Level {n} (calculated, kept)" and toast "Calculated level kept."; or "Set level" select + "Reason (audited)" + "Set level" → "Level set by engineer, reason audited" and toast "Level set. Reason saved to the audit log."
3. **Section 9 Flags**. Subtitle "Step 7. Every flag must be acknowledged before you proceed."
   - Flag cards: title, detail, source line, "Open section {n}" (goes to that section), "Acknowledge" → badge "Acknowledged".
   - Flags come from the server, including automatic low-confidence flags. **Do not compute flags in the browser** (the design's mock adds one itself).
   - Assumption block when the server reports an assumption sent to the client: heading "Assumption sent to the client: {text}"; explanation "The calculation already ran on this assumption. The client is asked to confirm it, unlike Needs input, where nothing could be calculated."; C04 email draft "Clarification email, drafted from the clarification email template" (Copy only; out-of-date banner and Redraft, S06.6); "Client reply (paste text)" textarea; "Apply reply as a change" → "Reply applied as a quantity change. Recalculated from Step 6."; "No answer: keep assumption, add fee-basis clause" → "Assumption kept. The fee-basis clause will be added to the proposal."
4. Ask the backend whether a change resets flag acknowledgements; the design never resets them. Show what the server returns.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/review/level` | `{ action: 'keep' } \| { action: 'set', level, reason }`, with `baseVersion` |
| POST | `/rfps/{id}/flags/{flagId}/acknowledge` | `{ baseVersion }` |
| PUT | `/rfps/{id}/assumptions/{assumptionId}/email` | Save draft edits |
| POST | `/rfps/{id}/assumptions/{assumptionId}/redraft` | New draft |
| POST | `/rfps/{id}/assumptions/{assumptionId}/reply` | `{ text, baseVersion }` → applied change |
| POST | `/rfps/{id}/assumptions/{assumptionId}/keep` | Keep the assumption and add the fee-basis clause |

## Mock data
Design-shaped, invented: totals AM 312, LT 401, PM 527, PHG 540 (PHG higher than PM but not governing); Level 2; review band at the 500 threshold; six flags (no source, documents disagree, nearest class, superseded class, review band, automatic low confidence); one assumption with a draft marked out of date.

## States
- Each action busy and error as S06b.
- No flags: "No flags on this RFP." and the nav badge "0 of 0" (ok).
- Reply that the server cannot apply: `Alert` with its message; text kept.

## Validation
- Set level: level required and different from the calculated one; reason required (at least 10 characters; the design has no check, the audit needs one).
- Client reply: text required.

## Accessibility
- The totals table has a caption and header cells; "governing" is text.
- Acknowledge updates are announced; focus stays on the card (now showing "Acknowledged").
- "Open section {n}" moves focus to that section's heading.

## Tests
- Section 8: PHG 540 above PM 527 does not change governing; review band keep and set (reason required); governing exactly 500 shows Level 2 and the review band box.
- Section 9: six flags; acknowledging updates "x of 6" in the nav; "Open section 6" switches section.
- S06.6: out-of-date banner, Redraft, Copy (no Send); apply reply and keep assumption messages.
- No flags state.

## Out of scope
The proceed gate and banners (S06e). Fee calculation (not in scope at all; the clause text comes from the template).

## Done
- [ ] README §5 checklist
