# S06d Flags: proceed gate, refused saves, reopened revision, chat cases

**Branch:** `feature/fe-s06d-flags-gate` · **Depends on:** S06c · **Status:** see [README](README.md) §2

## Goal
Engineers can proceed to output only when every flag is reviewed, and the server checks again. Saves that clash with someone else's change are refused clearly. A reopened study shows that it is a new revision. The chat cases on this screen work.

## Design
| Case | File | State |
|---|---|---|
| S06.7 | `project/Review-Ready.dc.html` | Case of S06: All flags reviewed: ready to proceed |
| S06.8 | `project/Review-VersionRefused.dc.html` | Case of S06: Save refused: newer version |
| S06.9 | `project/Review-GateFailed.dc.html` | Case of S06: Server gate failed |
| S06.10 | `project/Review-Reopened.dc.html` | Case of S06: Reopened as revision R1 |
| S06.11 | `project/Review-ChatSlash.dc.html` | Case of S06: Chat slash menu (check C03b on this screen) |
| S06.12 | `project/Review-ChatTeach.dc.html` | Case of S06: Chat teach mode, two panes (check C03c on this screen) |
| S06.13 | `project/Review-ChatConflict.dc.html` | Case of S06: Chat rule conflict (check C05 on this screen) |

## Route
`/rfps/:rfpId/review`. Proceeding goes to S08 Output (`/rfps/:rfpId/output`), as the design links it.

## Build
1. **Proceed gate** in the `PageHeader` actions slot:
   - "Proceed to output", enabled only when every flag is reviewed and the gate has not failed. The server sends `canProceed` and the reasons; the browser does not decide alone. (FRD 1.1 E10/E14: every flag, blocking ones included, resolved with Fix or Keep; there is no separate confirmation of the governing figure.)
   - Hint under it: ready "Ready: the server re-checks before output is generated."; not ready "{open} of {total} flags left to review."; gate failed "Blocked by the server gate."
   - Click posts the proceed request. Gate refusal → S06.9. Success → S08 Output: the design links Proceed to `Output.dc.html`, and the workspace status becomes "Flags cleared: generate proposal" (S08.1). There is no Generating screen in between (FRD 1.1; S07 is withdrawn): TG sheet and cover email progress show on S08a.
2. **S06.8 refused save** (any 409 `VERSION_CONFLICT` on this screen, including Keep, Fix and the email): reload and show the banner (`role="alert"`) "Refused: someone else changed this section. It has been reloaded with their version; make your change again."
3. **S06.9 gate failed**: banner (`role="alert"`) with the server's reason, for example "The server gate did not pass: class 116 has no rate row. Add the rate in Admin, Rates, then proceed." Proceed stays disabled with "Blocked by the server gate."
4. **S06.10 reopened**: when the page is a reopened revision, banner (`role="status"`) "Reopened from the output screen. Revision R{n}: the R{n-1} drafts are marked out of date and stay available on the output screen." The meta line shows "Revision R{n}".
5. **Autosave**: the meta line says "Changes autosave". Every action already saves; add a status "All changes saved" / "Saving…" / "Not saved: {reason}" next to it.
6. S06.11–S06.13 are the chat on this screen (tests only): the slash menu shows /teach, /correct, /source and /help here; the rule builder opens beside the chat (two panes) with the stage defaulting from the flag being fixed; a conflicting rule shows the C05 card with "Saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." and the link "Open conflicts in Rules" (Q2 answered by the design: the chat does not decide the conflict).

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/rfps/{id}/review/proceed` | `{ baseVersion }` → 202 `{ next }` or 422 `GATE_FAILED` `{ reason }` |
| GET | `/rfps/{id}/review` | Includes `canProceed`, `blockers`, `revision`, `reopenedFrom` |

**Backend contract (backend README §6):** Proceed returns 202 `{ next, jobId, snapshotId }`. `GATE_FAILED` puts `{ reason, blockers }` in `details`; the message starts "The server gate did not pass: …". Backend: B15.

## Mock data
Variants of the S06a mock: all six flags reviewed and the conflict picked (S06.7); a 409 on the next save (S06.8); proceed returns `GATE_FAILED` with the class-without-rate reason (S06.9); revision R1 reopened (S06.10).

## States
- Proceed running: button busy; "Checking…" in the hint.
- Network error on proceed: `Alert`; stay.

## Validation
Server-driven (see the gate).

## Accessibility
- The disabled proceed button has its reason as visible text (the hint) and `aria-describedby` to it.
- Banners: refused and gate failed are alerts; reopened is a status.
- After the gate fails, focus moves to the banner.

## Tests
- S06.7: enabled proceed with the ready hint; click posts and navigates.
- Not ready: disabled with "{open} of {total} flags left to review."
- S06.8: 409 on Keep → banner and reload.
- S06.9: gate failure → banner, proceed disabled with "Blocked by the server gate."
- S06.10: reopened banner and "Revision R1".
- S06.11–S06.13: slash menu commands; teach mode two panes; conflict card links to Admin, Rules, Open conflicts and has no decide buttons.

## Out of scope
The Output screen and its generation progress (S08a, S08b).

## Built (G5)
- A 409 from any write on the screen, the chat's Fix included, is caught from the TanStack mutation cache: the banner shows and the review reloads. The banner clears on the next successful save.
- Autosave status counts the review writes (keep, undo, conflict pick, email, reply, keep assumption) under one mutation key; a chat correction is not counted as "Saving…".
- The rule builder's stage comes from the last flag opened with Fix: Step 1 jurisdiction reasons, Step 2 structure, Step 3 class, Steps 4 and 5 quantities and missing values, Step 7 borderline; otherwise Step 3.
- Mock variants `gateFailed` and `reopened` are chosen in tests with `setReviewVariant`.

## Done
- [ ] README §5 checklist
