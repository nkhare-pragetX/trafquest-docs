# S06e Review: proceed gate, refused saves, reopened revision, chat cases

**Branch:** `feature/fe-s06e-review-gate` · **Depends on:** S06d · **Status:** see [README](README.md) §2

## Goal
Engineers can proceed to output only when the review is complete, and the server checks again. Saves that clash with someone else's change are refused clearly. A reopened study shows that it is a new revision.

## Design
| Case | File | State |
|---|---|---|
| S06.7 | `project/Review-Ready.dc.html` | All flags acknowledged: ready to proceed |
| S06.8 | `project/Review-VersionRefused.dc.html` | Save refused: newer version |
| S06.9 | `project/Review-GateFailed.dc.html` | Server gate failed |
| S06.10 | `project/Review-Reopened.dc.html` | Reopened as revision R1 |
| S06.11 | `project/Review-ChatSlash.dc.html` | Chat slash menu (check C03b on this screen) |
| S06.12 | `project/Review-ChatTeach.dc.html` | Chat teach mode (check C03c on this screen) |
| S06.13 | `project/Review-ChatConflict.dc.html` | Chat rule conflict (**Blocked, Q2**; see C05) |

## Route
`/rfps/:rfpId/review`. Proceeding goes to `/rfps/:rfpId/generating` (S07).

## Build
1. **Proceed gate** in the `PageHeader` actions slot:
   - Button "Proceed to output", enabled when no early stop is open and every flag is acknowledged (FRD readiness gate; sections are not confirmed, README §4). The server sends `canProceed` and the reasons; the browser does not decide alone.
   - Hint under it: ready "Ready: the server re-checks before output is generated."; not ready "Acknowledge all flags."; gate failed "Blocked by the server gate."
   - Click posts the proceed request. Success → S07. Gate refusal → S06.9.
2. **S06.8 refused save** (any 409 `VERSION_CONFLICT` on this screen): reload the review and show the banner (`role="alert"`) "Refused: someone else changed this section. It has been reloaded with their version; make your change again." Keep the user on the same section.
3. **S06.9 gate failed**: banner (`role="alert"`) with the server's reason, for example "The server gate did not pass: class 116 has no rate row. You are back in section 8. Add the rate in Admin, Rates, then proceed." **Actually move** to the section the server names (the mock does not). Link "Admin, Rates" to `/admin/rates`.
4. **S06.10 reopened**: when the review is a reopened revision, banner (`role="status"`) "Reopened from the output screen. Revision R{n}: the R{n-1} drafts are marked out of date and stay available on the output screen." Meta line shows "Revision R{n}".
5. **Autosave**: the meta line says "Changes autosave". Every action already saves; add a status "All changes saved" / "Saving…" / "Not saved: {reason}" next to it.
6. S06.11–S06.13 are the chat on this screen: verify the chat context from S06a works with C03b/C03c (tests only). S06.13 waits on Q2.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/review/proceed` | `{ baseVersion }` → 202 (generation started) or 422 `GATE_FAILED` `{ reason, section }` |
| GET | `/rfps/{id}/review` | Includes `canProceed`, `blockers`, `revision`, `reopenedFrom` |

## Mock data
Variants of the S06a mock: all flags acknowledged (S06.7); a 409 on the next save (S06.8); proceed returns `GATE_FAILED` for section 8 (S06.9); revision R1 reopened (S06.10).

## States
- Proceed running: button busy; "Checking…" in the hint.
- Network error on proceed: `Alert`; stay.

## Validation
Server-driven (see the gate).

## Accessibility
- The disabled proceed button has its reason as visible text (the hint) and `aria-describedby` to it.
- Banners: refused and gate failed are alerts; reopened is a status.
- After the gate fails and the section changes, focus moves to the banner.

## Tests
- S06.7: enabled proceed with the ready hint; click → S07.
- Not ready: disabled with hint.
- S06.8: 409 on a save → banner and reload.
- S06.9: gate failure → banner, section 8 active, rates link.
- S06.10: reopened banner and "Revision R1".
- S06.11, S06.12: slash menu shows /correct and /source on this screen; /teach stage default follows the section.

## Out of scope
S06.13 until Q2 is answered (then C05).

## Done
- [ ] README §5 checklist
