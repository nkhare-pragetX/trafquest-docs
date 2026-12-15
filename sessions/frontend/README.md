# Frontend build sessions: TrafQuest platform

**Repo:** `Trafquest-frontend` · **Last updated:** 15 December 2026

One session = one PR into `develop`. Do the sessions in the order below. Start a session only when every session it depends on is **Done**. Update the status here in the same PR.

## 1. Sources

| Source | Use it for |
|---|---|
| Design: "TrafQuest Platform Screens" artifact, https://claude.ai/artifact/ADYK55XTPHeHtSc8xo9S79 | Layout, text, states. **Read-only: never edit or comment on it.** Start at S00 (screen map). |
| `../../Business_documents/TrafQuest Trip-Gen FRD.docx` | Behaviour and rules (FR-/AC- IDs, CR-01 and CR-02). |
| `../../Business_documents/TG Rule Book (1).md.pdf` | Domain words: manual, class, unit, Plan B, level, flags. |

**How to read the design**
- S01–S17 are screens. Build each screen **once**.
- A row titled "S06.3 Case of S06: …" is the **same screen in one state**. It is not a new page and not a new route. Build it as a state of its screen and use it as a test case.
- C01–C06 are shared components. They are built once and used inside screens. The chat (C03) is on every signed-in screen except S01.
- The design file for each screen and case is named in each session (for example `Review-SourceConflict.dc.html`).
- The design is a mock: its sample data, mock-only logic and missing loading states are not requirements. The FRD and the session file decide behaviour.

## 2. Order, dependencies and status

Status values: Not started · In progress · Done · **Blocked** (waits on an open question in §4).

| # | Session | Branch | Depends on | Status |
|---|---|---|---|---|
| 1 | [F01 Design tokens and base styles](F01-design-tokens.md) | `feature/fe-f01-design-tokens` | project setup | Not started |
| 2 | [F02 UI primitives](F02-ui-primitives.md) | `feature/fe-f02-ui-primitives` | F01 | Not started |
| 3 | [F03 Overlays and feedback](F03-overlays-feedback.md) | `feature/fe-f03-overlays-feedback` | F02 | Not started |
| 4 | [F04 App layout and navigation](F04-app-layout-navigation.md) | `feature/fe-f04-app-layout` | F02, F03 | Not started |
| 5 | [F05 Routing, auth shell and data layer](F05-routing-auth-data.md) | `feature/fe-f05-routing-auth-data` | F04 | Not started |
| 6 | [C06 Confidence badge](C06-confidence-badge.md) | `feature/fe-c06-confidence-badge` | F02 | Not started |
| 7 | [C02 Source line](C02-source-line.md) | `feature/fe-c02-source-line` | C06 | Not started |
| 8 | [C01 Source panel](C01-source-panel.md) | `feature/fe-c01-source-panel` | C02, F03 | Not started |
| 9 | [C04 Email draft](C04-email-draft.md) | `feature/fe-c04-email-draft` | F02, F03 | Not started |
| 10 | [C03a Chat shell](C03a-chat-shell.md) | `feature/fe-c03a-chat-shell` | F05 | Not started |
| 11 | [C03b Chat commands: /help, /correct, /source](C03b-chat-commands.md) | `feature/fe-c03b-chat-commands` | C03a, C02 | Not started |
| 12 | [C03c Chat teach mode](C03c-chat-teach-mode.md) | `feature/fe-c03c-chat-teach` | C03b | Not started |
| 13 | [C05 Conflict card](C05-conflict-card.md) | `feature/fe-c05-conflict-card` | C03c | Not started (use in the chat **Blocked**, Q2) |
| 14 | [S01 Login](S01-login.md) | `feature/fe-s01-login` | F05 | Not started (S01.2–S01.4 Blocked, Q1) |
| 15 | [S02a RFP workspace: list](S02a-workspace-list.md) | `feature/fe-s02a-workspace-list` | F05, C03a | Not started |
| 16 | [S02b RFP workspace: intake](S02b-workspace-intake.md) | `feature/fe-s02b-workspace-intake` | S02a | Not started |
| 17 | [S03 Extraction progress](S03-extraction-progress.md) | `feature/fe-s03-progress` | S02a | Not started |
| 18 | [S05 Closed record](S05-closed-record.md) | `feature/fe-s05-closed-record` | S02a | Not started |
| 19 | [S04a Needs input: missing data](S04a-needs-input-missing-data.md) | `feature/fe-s04a-needs-input` | C01, C04, S02a | Not started |
| 20 | [S04b Needs input: no reply and no manual](S04b-needs-input-resolutions.md) | `feature/fe-s04b-needs-input-resolutions` | S04a | Not started |
| 21 | [S06a Review: shell and section navigation](S06a-review-shell.md) | `feature/fe-s06a-review-shell` | C01, C03b | Not started |
| 22 | [S06b Review: sections 1–3](S06b-review-sections-1-3.md) | `feature/fe-s06b-review-sections-1-3` | S06a | Not started |
| 23 | [S06c Review: sections 4–6, change dialogs](S06c-review-sections-4-6.md) | `feature/fe-s06c-review-sections-4-6` | S06b | Not started |
| 24 | [S06d Review: sections 7–9, flags and email](S06d-review-sections-7-9.md) | `feature/fe-s06d-review-sections-7-9` | S06c, C04 | Not started |
| 25 | [S06e Review: proceed gate, versions, reopen](S06e-review-gate-versions.md) | `feature/fe-s06e-review-gate` | S06d | Not started |
| 26 | [S07 Generating outputs](S07-generating.md) | `feature/fe-s07-generating` | S06e | Not started |
| 27 | [S08a Output: TG sheet, fields, approve](S08a-output-tg-sheet-approve.md) | `feature/fe-s08a-output` | S07, C01 | Not started |
| 28 | [S08b Output: proposal and cover email](S08b-output-proposal.md) | `feature/fe-s08b-output-proposal` | S08a, C04 | Not started |
| 29 | [S08c Output: edit proposal with AI](S08c-output-proposal-ai-edit.md) | `feature/fe-s08c-proposal-ai-edit` | S08b | Not started |
| 30 | [S09 Admin home and admin navigation](S09-admin-home.md) | `feature/fe-s09-admin-home` | F05, C03a | Not started |
| 31 | [S10a Rates: class tree and editor](S10a-rates-tree-editor.md) | `feature/fe-s10a-rates-editor` | S09 | Not started |
| 32 | [S10b Rates: add class, draft, publish, import](S10b-rates-draft-publish.md) | `feature/fe-s10b-rates-publish` | S10a | Not started |
| 33 | [S11 Onboard an emirate](S11-onboard-emirate.md) | `feature/fe-s11-onboard-emirate` | S09 | Not started |
| 34 | [S12 Location exceptions](S12-location-exceptions.md) | `feature/fe-s12-location-exceptions` | S09 | Not started |
| 35 | [S13 Land-use dictionary](S13-land-use-dictionary.md) | `feature/fe-s13-dictionary` | S09 | Not started |
| 36 | [S14 Templates](S14-templates.md) | `feature/fe-s14-templates` | S09 | Not started |
| 37 | [S15a Settings: calculation, bands, deployment](S15a-settings.md) | `feature/fe-s15a-settings` | S09 | Not started |
| 38 | [S15b Settings: users](S15b-users.md) | `feature/fe-s15b-users` | S15a | Not started |
| 39 | [S16 Rules and open conflicts](S16-rules.md) | `feature/fe-s16-rules` | S09, C03c, C05 | Not started |
| 40 | [S17 Rule history](S17-rule-history.md) | `feature/fe-s17-rule-history` | S16 | Not started |

Sessions with the same dependencies can run in parallel (for example S11–S15 after S09).

## 3. Conventions for every session

- **Folders:** shared components in `src/components/<Name>/`; screen code in `src/pages/<area>/`; server calls in `src/features/<area>/api.js`; TanStack Query hooks in `src/features/<area>/queries.js`; invented mock data in `src/features/<area>/mocks.js`.
- **API:** the backend is not built yet. Each session lists the endpoints it **proposes**. They are not a contract until the matching backend session confirms them. Build against `apiClient` and mocks; never call Axios from a component.
- **Mock data:** invented values that match the design's examples in shape. **Never real RFP, client or person data.** F05 decides how mocks are served in dev.
- **States:** every data view handles loading, empty and error. The design rarely shows them; the session file defines them.
- **Errors:** show `ApiError.message`; keep `ApiError.requestId` visible in error states ("Reference: …") for support.
- **Text:** use the design's wording unless the FRD or §4 says otherwise.
- **Tests:** Vitest + React Testing Library. Query by role and label. Each design case of the session is at least one test.

## 4. Open questions (decide before the blocked parts start)

| # | Question | Design says | FRD says | Affects |
|---|---|---|---|---|
| Q1 | Password reset | S01.2–S01.4: emailed reset link (72 hours), expired-link page | E1/A3: no email; a colleague sets a new password in Admin, Settings, Users | S01 cases 2–4 |
| Q2 | Where a rule conflict is decided | S06.13: in the chat, on the conflict card (Keep / Replace / Narrow / Decide later) | E13/A2: the chat only reports the clash and links to Admin, Rules, Open conflicts | C05, C03c, S16 |
| Q3 | Chat threads | One message stream per screen | One thread per RFP plus one general thread (FR-CL-01) | C03a |
| Q4 | Rate edits while an RFP is processing | Not shown | **Decided (FRD update):** while any RFP is processing, the rate edit and publish controls are disabled and "Rate change is blocked till the current process is completed" is shown; the controls return when processing ends | S10a, S10b |
| Q5 | Template assets | S14: front page, letterhead and footer uploads | Not in the FRD | S14 |
| Q6 | "Notified" when an emirate goes live (S11.4) | Says waiting RFPs were notified | No email; in-app only | S11 |
| Q7 | Where the CBD sector list is edited | S12 treats a CBD as a location exception | E5: the final CBD list (rule book Step 1 table, ITC Circular 2024-TIS-0078) is "held in Admin"; no screen is named. Location exceptions resolve a location to an emirate (Al Marjan, Al Hamra → Ras Al Khaimah) | S12, S10 |

Until a question is answered, build the parts that do not depend on it, and mark the rest as **Blocked** in §2.

### Decided by the FRD update of 15 December 2026 (the design was drawn before it; follow the FRD)

| Topic | Design shows | Build this (FRD) | Sessions |
|---|---|---|---|
| Section confirmation | "Confirm section" on Review sections 1 and 2; gate needs them confirmed | No confirmation steps. Jurisdiction, development type, grouping and clear class matches are applied and shown; the engineer reviews only flags and can override. Gate: no early stop open and every flag reviewed (FR-OP) | S06a, S06b, S06e, C01, C03b |
| Override reason | Change emirate / development type without a reason | Overrides of emirate, manual, rate variant, classification or grouping need a reason (audited) | S06b |
| Manual and rate variant override | Only "Change emirate" | The engineer can also override the manual and the rate variant (E5) | S06b |
| "Resets confirmations" texts | Change dialogs and toasts say confirmations reset | Nothing to reset; a change recalculates from its step | S06a–S06d, C03b |
| Jurisdiction facts | Emirate, manual, variant, exceptions | Al Ain and Al Dhafra are regions of Abu Dhabi. Five Abu Dhabi rate variants (Abu Dhabi CBD / non-CBD, Al Ain CBD / non-CBD, Al Dhafra); Ras Al Khaimah uses Al Ain non-CBD rates with its own levels; Sharjah uses the Dubai manual. Show region and the sector that decided the variant | S06b |
| Upload types | PDF, DOCX, XLSX | PDF, scanned PDF, DOCX, XLSX (CR-02) and ZIP up to 100 MB (CR-01). A DWG on its own is refused with a message asking for a PDF export | S02b |
| Files not read | Not shown | Every file the platform cannot read (DWG in a zip, password protected, corrupt, hidden sheet, old .xls) is listed with its reason on Extraction progress and Review; never skipped silently | S03, S06a |
| Workbook sources | Page numbers only | An XLSX value shows file, sheet and cell instead of a page; a file from a zip shows its folder path | C01 |
| Threshold edge | Not shown | A governing figure exactly on a threshold goes to the upper band and is still flagged (review band) | S06d |
| Early stops | Missing data and no manual | Only four missing-data stops (no GFA or units at all, BUA with no parking shown, marina with no berth count, Dubai hotel given only as rooms or keys) and the no-manual stop (Ajman, Umm Al Quwain, Fujairah). Any other missing quantity is assumed from the Plan B ladder and flagged | S04a, S04b |

## 5. Standard done checklist (applies to every session)

- [ ] Branch cut from `develop` with the name in §2; PR into `develop` with the PR template filled in
- [ ] Every screen case listed in the session renders and has a test
- [ ] Loading, empty and error states built and tested
- [ ] Keyboard only: every action reachable, focus visible, dialogs trap and return focus, Escape closes overlays
- [ ] Labels on every control; status messages use `role="status"`, errors `role="alert"`
- [ ] Design tokens only (no new hard-coded colours)
- [ ] `npm run lint`, `npm run format:check`, `npm test`, `npm run build` pass; CI green
- [ ] No real data in mocks or tests; no secrets
- [ ] Status in §2 set to Done; any change to the plan written back into the session file
