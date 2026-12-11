# S09 Admin home

**Branch:** `feature/fe-s09-admin-home` · **Depends on:** F05, C03a · **Status:** see [README](README.md) §2

## Goal
One page that leads to every admin area and shows what needs attention (for example open rule conflicts). Admin is open to every signed-in user; there are no roles.

## Design
| Case | File | State |
|---|---|---|
| S09 | `project/AdminHome.dc.html` | Eight cards |

## Route
`/admin`.

## Build
`src/pages/admin/AdminHomePage.jsx` inside `AdminLayout` (F04):
- `<h1>` and intro text from the design.
- Eight cards, one per area, each a link with its title, one-line description and any count the design shows (copy titles and descriptions from the file): Rates, Onboarding, Location exceptions, Dictionary, Templates, Rules, Rule history, Settings.
- Counts come from one summary call; a card renders without its count if the count fails.
- Register chat context (C03a) "Admin" with no RFP (so /correct is not offered).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/admin/summary` | Counts for the cards, for example `{ openConflicts, draftRates, publishedManuals }` |

## Mock data
Invented counts: 2 open conflicts, 1 draft rate table, 2 published manuals.

## States
- Summary loading: count placeholders; cards are usable at once.
- Summary error: cards without counts, plus a small note "Counts could not be loaded."

## Validation
None.

## Accessibility
- Each card is one link (no nested interactive elements); the count is part of the link text ("Rules, 2 open conflicts").
- Card grid is a list.

## Tests
Eight links with the right targets; counts from the mock; summary error still shows cards.

## Out of scope
The areas themselves.

## Done
- [ ] README §5 checklist
