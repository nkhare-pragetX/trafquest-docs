# S09 Admin home

**Branch:** `feature/fe-s09-admin-home` · **Depends on:** F05, C03a · **Status:** see [README](README.md) §2

## Goal
One page that leads to every admin area and shows a short status line for each (for example open rule conflicts). Admin is open to every signed-in user; there are no roles.

## Design
| Case | File | State |
|---|---|---|
| S09 | `project/AdminHome.dc.html` | Eight cards |

## Route
`/admin`.

## Build
`src/pages/admin/AdminHomePage.jsx` inside `AdminLayout` (F04):
- `<h1>` "Admin area" and the intro "Reference data and rules that every calculation reads. Open to every user. Each save is versioned and marks the RFPs it affects."
- Eight cards in this order, each one link with a title and a one-line description (copy from the design):
  | Card title | Target | Description in the design |
  |---|---|---|
  | Rates | `/admin/rates` | "Weekday and weekend rates per class, In and Out splits. Rate table v12." |
  | Onboard an emirate | `/admin/emirates` | "Live: Dubai, Abu Dhabi. Same calculation method only." |
  | Location exceptions | `/admin/locations` | "2 active exceptions." |
  | Land-use dictionary | `/admin/dictionary` | "Wording and exclusion rules used in matching." |
  | Templates | `/admin/templates` | "TG sheet, proposal, cover email and client emails. 1 unmapped placeholder." |
  | Settings and users | `/admin/settings` | "Review band, confidence bands, Plan B ratios, users, deployment." |
  | Rules | `/admin/rules` | "Taught in the chat. 6 active, 1 open conflict." |
  | Rule history | `/admin/rules/history` | "Every rule change, version by version. Compare and restore." |
- The live parts (rate-table version, live emirates, active exceptions, unmapped placeholders, active rules, open conflicts) come from one summary call; a card renders its fixed text without the live part if the call fails.
- Register chat context (C03a) "Admin" with no RFP (so /correct is not offered).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/admin/summary` | `{ rateTableVersion, liveEmirates: string[], activeExceptions, unmappedPlaceholders, activeRules, openConflicts }` |

## Mock data
Invented values in the design's shape: rate table v12, live Dubai and Abu Dhabi, 2 active exceptions, 1 unmapped placeholder, 6 active rules, 1 open conflict.

## States
- Summary loading: placeholders for the live parts; cards are usable at once.
- Summary error: cards with their fixed text only, plus a small note "Counts could not be loaded."

## Validation
None.

## Accessibility
- Each card is one link (no nested interactive elements); title and description are the link text ("Rules. Taught in the chat. 6 active, 1 open conflict.").
- Card grid is a list.

## Tests
Eight links with the right titles, order and targets; live parts from the mock; summary error still shows cards.

## Built (G7)
- The live part sits where the design shows it: before the fixed text on "Onboard an emirate", after it on the others. Without the summary, "Location exceptions" shows its title only (it has no fixed text).
- Counts use the singular for 1 ("1 open conflict", "2 open conflicts").
- The title and description are read as "Rules. Taught in the chat. �" (a hidden full stop after the title).

## Out of scope
The areas themselves. The header "Local mode" badge (F04, driven by S15a's deployment mode).

## Done
- [ ] README §5 checklist
