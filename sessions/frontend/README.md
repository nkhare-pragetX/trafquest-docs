# Frontend build sessions: TrafQuest platform

**Repo:** `Trafquest-frontend` · **Last updated:** 15 December 2026

One session = one PR into `develop`. Do the sessions in the order below. Start a session only when every session it depends on is **Done**. Update the status here in the same PR.

## 1. Sources

| Source | Use it for |
|---|---|
| Design: "TrafQuest Platform Screens" artifact, https://claude.ai/artifact/ADYK55XTPHeHtSc8xo9S79 (sessions checked against version `1797332488-b4da`, 15 December 2026) | Layout, text, states. **Read-only: never edit or comment on it.** Start at S00 (screen map). |
| `../../Business_documents/TrafQuest Trip-Gen FRD.docx` | Behaviour and rules (FR-/AC- IDs, CR-01 and CR-02). |
| `../../Business_documents/TG Rule Book (1).md.pdf` | Domain words: manual, class, unit, Plan B, level, flags. |

**How to read the design**
- S01–S17 are screens. Build each screen **once**.
- A row titled "S06.3 Case of S06: …" is the **same screen in one state**. It is not a new page and not a new route. Build it as a state of its screen and use it as a test case.
- C01–C06 are shared components. They are built once and used inside screens. The chat (C03) is on every signed-in screen except S01.
- The design file for each screen and case is named in each session as `project/<File>.dc.html` (for example `project/Review-SourceConflict.dc.html`). Case names are the board titles on the canvas; where a file's own `<title>` differs, the board title wins.
- A case file is its base screen opened in a preset state. The base file holds all the markup and texts.
- The design is a mock: its sample data, mock-only logic and missing loading states are not requirements. Code in a design file that its page never renders (for example the nine review sections and change dialogs left in `Review.dc.html`) is not part of the design. The FRD and the session file decide behaviour.

**Screen numbers: design vs FRD.** The design (v3 single flow) renumbered the engineer flow; the FRD still uses the old numbers. Sessions use the design numbers.

| Design | FRD (old) |
|---|---|
| S02 Records dashboard and upload; S02.1 Uploading | S02 RFP workspace; S02.1 Add a late document |
| S03 Development: documents and Calculate trips; S03.1 Add document | S03 Extraction progress |
| S04 Processing: progress and each document checked; S04.1 Processing complete | S04 Needs input (S04.1–S04.7) |
| S06 Flags: result and every flag on one page (S06.1–S06.14) | S06 Review (nine sections) |
| No board (Q11) | S07 Generating (S07.1, S07.2) |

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
| 13 | [C05 Conflict card](C05-conflict-card.md) | `feature/fe-c05-conflict-card` | C03c | Not started |
| 14 | [S01 Login](S01-login.md) | `feature/fe-s01-login` | F05 | Not started |
| 15 | [S02a RFP workspace: records dashboard](S02a-workspace-list.md) | `feature/fe-s02a-workspace-list` | F05, C03a | Not started |
| 16 | [S02b RFP workspace: upload and revision](S02b-workspace-intake.md) | `feature/fe-s02b-workspace-intake` | S02a | Not started |
| 17 | [S03 Development: documents and Calculate trips](S03-development.md) | `feature/fe-s03-development` | S02a | Not started |
| 18 | [S04 Processing: progress and each document checked](S04-processing.md) | `feature/fe-s04-processing` | S03 | Not started |
| 19 | [S05 Closed record](S05-closed-record.md) | `feature/fe-s05-closed-record` | S02a | Not started |
| 20 | [S06a Flags: page, result and flag list](S06a-flags-page.md) | `feature/fe-s06a-flags-page` | C01, C02, C03b | Not started |
| 21 | [S06b Flags: Fix in the chat](S06b-flags-fix-in-chat.md) | `feature/fe-s06b-flags-fix` | S06a, C03b, C03c | Not started |
| 22 | [S06c Flags: missing information, skipped documents, assumption email](S06c-flags-missing-and-assumption.md) | `feature/fe-s06c-flags-missing` | S06b, C04 | Not started |
| 23 | [S06d Flags: proceed gate, versions, reopen, chat cases](S06d-flags-gate-versions.md) | `feature/fe-s06d-flags-gate` | S06c, C05 | Not started |
| 24 | [S07 Generating outputs](S07-generating.md) | `feature/fe-s07-generating` | S06d | **Blocked** (Q11) |
| 25 | [S08a Output: TG sheet, fields, approve](S08a-output-tg-sheet-approve.md) | `feature/fe-s08a-output` | S06d, C01 | Not started |
| 26 | [S08b Output: proposal and cover email](S08b-output-proposal.md) | `feature/fe-s08b-output-proposal` | S08a | Not started |
| 27 | [S08c Output: edit proposal with AI](S08c-output-proposal-ai-edit.md) | `feature/fe-s08c-proposal-ai-edit` | S08b | Not started |
| 28 | [S09 Admin home and admin navigation](S09-admin-home.md) | `feature/fe-s09-admin-home` | F05, C03a | Not started |
| 29 | [S10a Rates: class tree and editor](S10a-rates-tree-editor.md) | `feature/fe-s10a-rates-editor` | S09 | Not started |
| 30 | [S10b Rates: add class, draft, publish, import](S10b-rates-draft-publish.md) | `feature/fe-s10b-rates-publish` | S10a | Not started |
| 31 | [S11 Onboard an emirate](S11-onboard-emirate.md) | `feature/fe-s11-onboard-emirate` | S09 | Not started |
| 32 | [S12 Location exceptions](S12-location-exceptions.md) | `feature/fe-s12-location-exceptions` | S09 | Not started |
| 33 | [S13 Land-use dictionary](S13-land-use-dictionary.md) | `feature/fe-s13-dictionary` | S09 | Not started |
| 34 | [S14 Templates](S14-templates.md) | `feature/fe-s14-templates` | S09 | Not started |
| 35 | [S15a Settings: calculation, bands, deployment](S15a-settings.md) | `feature/fe-s15a-settings` | S09 | Not started |
| 36 | [S15b Settings: users](S15b-users.md) | `feature/fe-s15b-users` | S15a | Not started |
| 37 | [S16 Rules and open conflicts](S16-rules.md) | `feature/fe-s16-rules` | S09, C03c, C05 | Not started |
| 38 | [S17 Rule history](S17-rule-history.md) | `feature/fe-s17-rule-history` | S16 | Not started |

Sessions with the same dependencies can run in parallel (for example S11–S15 after S09).

## 3. Conventions for every session

- **Folders:** shared components in `src/components/<Name>/`; screen code in `src/pages/<area>/`; server calls in `src/features/<area>/api.js`; TanStack Query hooks in `src/features/<area>/queries.js`; invented mock data in `src/features/<area>/mocks.js`.
- **API:** the backend is not built yet. Each session lists the endpoints it **proposes**. The agreed contract is `../backend/README.md` §6; where the backend changed a shape, the session's API section has a "Backend contract" note. Build against `apiClient` and mocks; never call Axios from a component.
- **Mock data:** invented values that match the design's examples in shape. **Never real RFP, client or person data.** F05 decides how mocks are served in dev.
- **States:** every data view handles loading, empty and error. The design rarely shows them; the session file defines them.
- **Errors:** show `ApiError.message`; keep `ApiError.requestId` visible in error states ("Reference: …") for support.
- **Text:** use the design's wording unless the FRD or §4 says otherwise.
- **Tests:** Vitest + React Testing Library. Query by role and label. Each design case of the session is at least one test.

## 4. Open questions (decide before the blocked parts start)

| # | Question | Design says | FRD says | Affects |
|---|---|---|---|---|
| Q1 | Password reset | **Resolved:** S01.2 "Ask a colleague to set a new password for you in Admin, Settings, Users. The platform sends no reset email or link." | E1/A3: no email; a colleague sets a new password | S01 |
| Q2 | Where a rule conflict is decided | **Resolved:** S06.13 card says "Saved as Conflict open and not applied. Resolve it in Admin, Rules, Open conflicts." with "Open conflicts in Rules"; no decide buttons in the chat. (The S00 map row still says "decide in the chat"; the drawn case wins.) | E13/A2: the chat only reports the clash and links to Admin, Rules, Open conflicts | C05, C03c, S06d, S16 |
| Q3 | Chat threads | **Resolved:** the C03 board says "One thread per RFP plus one general thread." | One thread per RFP plus one general thread (FR-CL-01) | C03a |
| Q4 | Rate edits while an RFP is processing | Not shown | **Decided (FRD update):** while any RFP is processing, the rate edit and publish controls are disabled and "Rate change is blocked till the current process is completed" is shown; the controls return when processing ends | S10a, S10b |
| Q5 | Template assets | S14: front page, letterhead and footer uploads, and a "Template name" field | Not in the FRD | S14 |
| Q6 | "Notified" when an emirate goes live (S11.4) | **Resolved:** S11.4 says waiting RFPs "were recalculated" (in-app) | No email; in-app only | S11 |
| Q7 | Where the CBD sector list is edited | **Partly resolved:** S12 has a section "CBD sectors (Abu Dhabi manual)" with "View the full sector list" and "Edit the list"; the editor itself is not drawn | E5: the final CBD list (rule book Step 1 table, ITC Circular 2024-TIS-0078) is "held in Admin" | S12 |
| Q8 | Status names | S02: Uploaded, Processing, Processing failed, Flags to review, Flags cleared: generate proposal, Proposal generated: approval required, Proposal approved, Closed | Extracting, Extraction failed, Needs input, Awaiting review, Ready for approval, Generation failed, Drafted, Closed | S02a, S03, S04, S08a, backend |
| Q9 | Missing information and the no-manual stop | No Needs input screen. The run completes with a provisional result; missing values and skipped documents are flags (S06.14). No screen for an emirate with no default manual (only "Close as not quotable" on S03) | E5/E9: stop before any calculation for four missing-data cases and for Ajman, Umm Al Quwain, Fujairah; resolve on Needs input (client email, professional figure, wait, close; correct the emirate, change reference data, close) | S03, S04, S06c, backend |
| Q10 | Accepted upload types | **Resolved:** the design now lists "PDF, scanned PDF, DOCX, XLSX, or the whole pack as one ZIP up to 100 MB" (no Outlook MSG, no DWG hint). It adds one skip reason the FRD does not name: "Password protected" | E2, CR-01, CR-02: PDF, scanned PDF, DOCX, XLSX, ZIP; DWG refused alone, skipped in a ZIP | S02b, S03, S04, S06c (backend: confirm password-protected files are skipped and flagged) |
| Q11 | S07 Generating | No board; S00 calls S07 a status view of a back-end step; "Proceed to output" links straight to `Output.dc.html`; proposal generation progress is S08.7 | S07 Generating with S07.1 retrying and S07.2 failed | S07 (S06d goes to S08, as the design links it) |
| Q12 | Overrides outside flags | Only Fix on a flag, through `/correct` with "Note (required)". No change dialogs, no screen action for grouping, no grouping review on the workspace | The engineer can override emirate, manual, rate variant, classification and grouping with a reason; a grouping change is committed by an explicit screen action on S02 and S06 (E5–E7, E15) | S06a, S06b, S02a |
| Q13 | Admin details the design draws differently | S10b shows a count of affected RFPs and blocks publish only on empty rates; S12 has no blocked-save state; S16 and S17 show applied RFPs as text or a count; S15 has no page confidence threshold; S13 is add-only | FR-AD-03 lists affected RFPs and blocks an In share outside 0 to 1; FR-AD-06 blocks a conflicting save on S12 and S13; AC-RU-05 links applied RFPs; E3 page confidence threshold in Settings; dictionary edits and aliases | S10b, S12, S13, S15a, S16, S17 (sessions keep the FRD and note each difference) |
| Q14 | FRD text that assumes the old Review sections | S06 has no sections: the chat header reads "… · development …, plot …[ · fixing: …]"; no "n low" per section; the change dialog (with "Teach a rule") is left in `Review.dc.html` but nothing opens it | E13 "the RFP and section in view"; FR-EX-07 Low count per review section; FR-CM-06 teach from a class change; E13/FR-CL-04 "confirmations reset" (the Decided table says nothing resets) | C03a, C03b, C03c, C06, S06a |
| Q15 | Keep me signed in | S01 has no such control | FR-AL-06: the user can choose Keep me signed in | S01, F05 (F05 sends `keepSignedIn`; S01 keeps the design until decided) |

Until a question is answered, build the parts that do not depend on it, and mark the rest as **Blocked** in §2.

### Decided by the FRD update of 15 December 2026 (still apply)

The design now matches the FRD on section confirmation (none), "recalculated from Step n" texts, files not read (S04 and S06.14) and ZIP/XLSX upload. These still need the FRD rule:

| Topic | Build this (FRD) | Sessions |
|---|---|---|
| Lone DWG | A DWG uploaded on its own is refused with a message asking for a PDF export; inside a ZIP it is skipped and flagged. The design no longer draws DWG, so these texts are ours | S02b, S03, S04, S06c |
| Workbook sources | An XLSX value shows file, sheet and cell instead of a page; a file from a zip shows its folder path | C01 |
| Threshold edge | A governing figure exactly on a threshold goes to the upper band and is still flagged (review band) | S06a (server-decided) |
| Jurisdiction facts | Al Ain and Al Dhafra are regions of Abu Dhabi; five Abu Dhabi rate variants; Ras Al Khaimah uses Al Ain non-CBD rates with its own levels; Sharjah uses the Dubai manual | Mock data, C01 source texts, S10a |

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
