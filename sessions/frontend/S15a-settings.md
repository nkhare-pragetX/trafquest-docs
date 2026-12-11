# S15a Settings: calculation, confidence bands, deployment

**Branch:** `feature/fe-s15a-settings` · **Depends on:** S09 · **Status:** see [README](README.md) §2

## Goal
Admins set the values the platform calculates with (review band, Abu Dhabi mix, confidence bands) and see how the platform is deployed and whether its services are healthy.

## Design
| Case | File | State |
|---|---|---|
| S15 | `project/AdminSettings.dc.html` | Settings sections (users are S15b) |
| S15.1 | `project/AdminSettings-MixError.dc.html` | Mix not 100 percent |
| S15.2 | `project/AdminSettings-Local.dc.html` | Local mode |

## Route
`/admin/settings` (users section below, S15b).

## Build
`src/pages/admin/settings/SettingsPage.jsx`, one form per section, each with its own Save. Copy labels and help texts from the file:
1. **Review band**: the band around level thresholds in which the engineer must decide (S06 section 8).
2. **Abu Dhabi mix**: percentages that must total 100. S15.1: "Save blocked: the mix must total 100 percent." Show the running total as you type.
3. **Confidence bands**: two thresholds. Error: "Low must be below High, and both between 1 and 99." Used by C06.
4. **Deployment** (read-only): mode (cloud or local) and service health checks with status and last checked time. S15.2 shows local mode.

Each change applies from the next calculation; say so under Save (confirm the wording with the backend).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET/PUT | `/settings/review-band` | |
| GET/PUT | `/settings/abu-dhabi-mix` | 422 when not 100 |
| GET/PUT | `/settings/confidence-bands` | Shared with C06 |
| GET | `/settings/deployment` | Mode and health checks |

## Mock data
Invented values; health checks "Database", "Document reader", "Language model" with OK / Degraded.

## States
Per section loading, error and saving; health check unknown state.

## Validation
- Mix: each value 0–100, total exactly 100.
- Bands: whole numbers 1–99, Low < High.
- Review band: number within the range the backend allows.
- Validate in the browser **and** show server 422 messages.

## Accessibility
- The running mix total is in a `role="status"` element.
- Each section is a `form` with a heading; errors linked to fields.

## Tests
S15.1 total ≠ 100 blocks save with the message; bands validation; S15.2 shows local mode; health checks render.

## Out of scope
Users (S15b). Changing the deployment mode from the UI.

## Done
- [ ] README §5 checklist
