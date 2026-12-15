# C06 Confidence badge

**Branch:** `feature/fe-c06-confidence-badge` · **Depends on:** F02 · **Status:** see [README](README.md) §2

## Goal
Show how sure the platform is about an extracted value, the same way everywhere: band word plus score, and on request the four parts of the score.

## Design
- `project/C03-ChatAndRules.dc.html` (C03 to C06 board), confidence badge section.
- In use: end of every source line (`C02-SourceLine.dc.html`; S08 TG sheet rows in `Output.dc.html`), Source panel "Confidence" score with part bars (`Review-SourceStated.dc.html` S06.1, `Review-SourceNone.dc.html` S06.3, `Output-RowSource.dc.html` S08.6).
- Band settings: `AdminSettings.dc.html` (S15, "Confidence bands": "High from score", "Low below score").

## Route
None.

## Build
1. `src/components/ConfidenceBadge/`
   - Shows "{Band} {score}", for example "High 94". Tones: High `ok`, Medium `warn`, Low `bad`.
   - Text is always present; colour is never the only signal.
2. `src/components/ConfidenceParts/`
   - Score line "97 (High)" and four labelled bars: OCR, Model, Grounding, Agreement (0–100). Each bar is a `<meter>` or has `role="meter"` with `aria-valuenow`, plus the number as text.
   - Optional note line, passed in by the caller: "Takes the score of its lowest input: {name}" or "Assumed values are capped at Low."
3. `bandFor(score, bands)` in `src/features/sources/confidence.js`:
   - Defaults from the design: High at 85 or more, Medium at 60 or more, Low below 60.
   - Bands are an admin setting (S15a), so read them from the settings query and fall back to the defaults while loading.
4. **The frontend never computes the score.** Caps (conflict at 55, assumed at Low, derived takes its lowest input) are applied by the backend. The frontend only maps score to band and shows the reason the backend sends.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/settings/confidence-bands` | `{ highFrom: 85, lowBelow: 60 }` (S15 labels "High from score", "Low below score") |

## Mock data
Scores 97 (High), 72 (Medium), 55 (Low, conflict), 30 (Low, assumed, all parts 0).

## States
Bands loading: use defaults. Bands error: use defaults (the badge must still render).

## Validation
Score outside 0–100 or missing: show "No score" in neutral tone and log a console warning in dev only.

## Accessibility
Badge text is read as is. Bars expose value and label.

## Tests
- 85 → High, 84 → Medium, 60 → Medium, 59 → Low, with default bands.
- Custom bands from settings change the result.
- `ConfidenceParts` renders four labelled meters and the caller's note.

## Out of scope
Editing bands (S15a). Computing scores.

## Done
- [ ] README §5 checklist
