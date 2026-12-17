# S15a Settings: calculation, confidence bands, deployment

**Branch:** `feature/fe-s15a-settings` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Users set the values the platform calculates with (review band, Plan B Abu Dhabi apartment mix, confidence bands) and see how the platform is deployed and whether its services are healthy. Each save is versioned with the user.

## Design
| Case | File | State |
|---|---|---|
| S15 | `project/AdminSettings.dc.html` | Settings sections (users are S15b) |
| S15.1 | `project/AdminSettings-MixError.dc.html` | Mix not 100 percent |
| S15.2 | `project/AdminSettings-Local.dc.html` | Local mode |

## Route
`/admin/settings` (users section below, S15b).

## Build
`src/pages/admin/settings/SettingsPage.jsx`. `<h1>` "Settings" and the intro "Review band, Plan B ratios, confidence bands, users and deployment. Saving band or ratios marks affected RFPs for recalculation." Three sections:
1. **Calculation** (one form, one Save):
   - `<h2>` "Review band": "Flag governing totals within this percent of a threshold" and the help text "A total exactly on a threshold goes to the upper band in every manual, and is still flagged because it is within the band." Used by S06 section 8.
   - `<h2>` "Plan B ratios: Abu Dhabi apartment mix": "Used only when units are missing (GFA / 107, split by this mix)." Fields "Studio and 1-bed (%)", "2-bed (%)", "3-bed and above (%)" and the running "Mix total {n} percent".
   - "Save settings". S15.1: alert "Save blocked: the mix must total 100 percent." Success toast "Saved. Affected RFPs marked for recalculation."
2. **Confidence bands**: `<h2>` "Confidence bands" and "Every value gets a score from 0 to 100. A Low value raises a flag on the flags page. Changing a band relabels open RFPs; it does not recalculate them." Fields "High from score" and "Low below score"; preview "High {high} to 100", "Medium {low} to {high − 1}", "Low below {low}". Error "Low must be below High, and both between 1 and 99." "Save bands"; toast "Bands saved. Open RFPs relabelled." Used by C06.
3. **Deployment** (read-only): `<h2>` "Deployment" with a mode badge, and "Set when the platform is installed. Read-only here: moving between cloud and local is a migration run by the implementation team."
   - Table rows "Mode", "Inference engine", "Model version", "Document storage".
   - Table "Health check | Status | Detail" for "Database", "Document storage", "Inference".
   - "Run health checks" with "Last run {time}"; toast "Health checks passed."
   - S15.2: local values (mode "Local, on TrafQuest servers"); the header shows the "Local mode" badge (F04 reads the same deployment call).

The FRD also names a page confidence threshold "in Admin, Settings" (E3 open question); the design has no field for it. Not built here (README §4, proposed question).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET/PUT | `/settings/calculation` | `{ reviewBandPercent, abuDhabiMix: { studio1Bed, twoBed, threePlus }, baseVersion }`; 422 when the mix is not 100 |
| GET/PUT | `/settings/confidence-bands` | `{ highFrom, lowBelow, baseVersion }`; shared with C06 |
| GET | `/settings/deployment` | Mode, inference engine, model version, document storage, health checks with detail and last run |
| POST | `/settings/deployment/health-checks` | Run health checks |

## Mock data
Invented values in the design's shape: review band 10, mix 50 / 40 / 10, bands 85 / 60; a cloud and a local deployment with invented engine, model and storage texts; three health checks with a detail each.

## States
Per section loading, error and saving; health check running, failed (status not "OK", with its detail) and unknown.

## Validation
- Mix: each value 0–100, total exactly 100 (FRD: the save is blocked with the total shown).
- Bands: whole numbers 1–99, Low < High.
- Review band: number within the range the backend allows.
- Validate in the browser **and** show server 422 messages.

## Accessibility
- The running mix total is in a `role="status"` element; save errors are `role="alert"`.
- Each section is a `form` (or region) with a heading; errors linked to fields.

## Tests
S15.1 total ≠ 100 blocks save with the message and shows the total; valid save shows the toast; bands validation and preview; S15.2 shows local values; health checks render and "Run health checks" updates "Last run".

## Built (G9)
- Each section loads and fails on its own. A save that gets 409 `VERSION_CONFLICT` reloads the section, restarts the form from the saved values and keeps the server message above it.
- Review band: "Review band must be more than 0 and at most 50 percent." (backend B20 text) under the field. Each mix value must be a whole number from 0 to 100 ("Enter a whole number from 0 to 100.").
- Bands: on "Low must be below High, and both between 1 and 99." both fields are marked invalid. A save updates the bands that C06 reads, so badges relabel at once.
- Deployment: the badge and the Mode row show "Cloud, TrafQuest tenant" or "Local, on TrafQuest servers". Health status labels (ours except OK): ok "OK", degraded "Slow", down "Down", unknown "Not run yet"; a missing detail shows "-". "Last run {date, time}". If a check is not OK after a run, the toast names it ("Health checks finished: {checks} not OK.").

## Out of scope
Users (S15b). Changing the deployment mode from the UI. The page confidence threshold (not in the design).

## Done
- [ ] README §5 checklist
