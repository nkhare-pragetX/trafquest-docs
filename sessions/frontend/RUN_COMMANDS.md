# Frontend sessions: commands to run

Repo: `d:\trafquest-tg-automation\Trafquest-frontend`. One session = one branch = one PR into `develop`. Never push to `main` or `develop`. Use Conventional Commit PR titles (the `pr-rules` check needs them). Start a session only when the sessions it depends on are merged.

## Every session (same steps)

```bash
# 1. Start from the latest develop
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b <branch>

# Mocks in dev: .env.local needs VITE_USE_MOCKS=true (sign in: engineer@example.test, any password)
# Node 26 (PowerShell): $env:PATH = "$env:LOCALAPPDATA\nvm\v26.15.0;" + $env:PATH

# 2. Open Claude Code in this repo and paste the session prompt (below)
claude

# 3. Before committing: checks
npm run lint
npm run format:check
npm test
npm run build

# 4. Commit, push the branch, open the PR into develop
git add -A && git commit -m "feat(<session id>): <title>"
git push -u origin <branch>
gh pr create --base develop --title "feat(<session id>): <title>" --body "Session: trafquest-docs/sessions/frontend/<file>"
```

Session prompt (replace `<file>`):

```text
Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\<file>. Follow the README.md in that folder (rules and section 7 checklist). Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
```

## Sessions in order

### 1. F01 Design tokens and base styles
Depends on: project setup

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-f01-design-tokens
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\F01-design-tokens.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(f01): design tokens and base styles"
git push -u origin feature/fe-f01-design-tokens
gh pr create --base develop --title "feat(f01): design tokens and base styles" --body "Session: trafquest-docs/sessions/frontend/F01-design-tokens.md"
```

### 2. F02 UI primitives
Depends on: F01

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-f02-ui-primitives
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\F02-ui-primitives.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(f02): UI primitives"
git push -u origin feature/fe-f02-ui-primitives
gh pr create --base develop --title "feat(f02): UI primitives" --body "Session: trafquest-docs/sessions/frontend/F02-ui-primitives.md"
```

### 3. F03 Overlays and feedback
Depends on: F02

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-f03-overlays-feedback
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\F03-overlays-feedback.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(f03): overlays and feedback"
git push -u origin feature/fe-f03-overlays-feedback
gh pr create --base develop --title "feat(f03): overlays and feedback" --body "Session: trafquest-docs/sessions/frontend/F03-overlays-feedback.md"
```

### 4. F04 App layout and navigation
Depends on: F02, F03

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-f04-app-layout
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\F04-app-layout-navigation.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(f04): app layout and navigation"
git push -u origin feature/fe-f04-app-layout
gh pr create --base develop --title "feat(f04): app layout and navigation" --body "Session: trafquest-docs/sessions/frontend/F04-app-layout-navigation.md"
```

### 5. F05 Routing, auth shell and data layer
Depends on: F04

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-f05-routing-auth-data
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\F05-routing-auth-data.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(f05): routing, auth shell and data layer"
git push -u origin feature/fe-f05-routing-auth-data
gh pr create --base develop --title "feat(f05): routing, auth shell and data layer" --body "Session: trafquest-docs/sessions/frontend/F05-routing-auth-data.md"
```

### 6. C06 Confidence badge
Depends on: F02

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-c06-confidence-badge
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C06-confidence-badge.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(c06): confidence badge"
git push -u origin feature/fe-c06-confidence-badge
gh pr create --base develop --title "feat(c06): confidence badge" --body "Session: trafquest-docs/sessions/frontend/C06-confidence-badge.md"
```

### 7. C02 Source line
Depends on: C06

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-c02-source-line
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C02-source-line.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(c02): source line"
git push -u origin feature/fe-c02-source-line
gh pr create --base develop --title "feat(c02): source line" --body "Session: trafquest-docs/sessions/frontend/C02-source-line.md"
```

### 8. C01 Source panel
Depends on: C02, F03

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-c01-source-panel
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C01-source-panel.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(c01): source panel"
git push -u origin feature/fe-c01-source-panel
gh pr create --base develop --title "feat(c01): source panel" --body "Session: trafquest-docs/sessions/frontend/C01-source-panel.md"
```

### 9. C04 Email draft
Depends on: F02, F03

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-c04-email-draft
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C04-email-draft.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(c04): email draft"
git push -u origin feature/fe-c04-email-draft
gh pr create --base develop --title "feat(c04): email draft" --body "Session: trafquest-docs/sessions/frontend/C04-email-draft.md"
```

### 10. C03a Chat shell
Depends on: F05

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous PR is merged
git checkout -b feature/fe-c03a-chat-shell
claude
# paste:
# Build frontend session from d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C03a-chat-shell.md. Follow the README.md in that folder. Read only the files the session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR.
npm run lint && npm run format:check && npm test && npm run build
git add -A && git commit -m "feat(c03a): chat shell"
git push -u origin feature/fe-c03a-chat-shell
gh pr create --base develop --title "feat(c03a): chat shell" --body "Session: trafquest-docs/sessions/frontend/C03a-chat-shell.md"
```

---

## Remaining work in 10 grouped branches (sessions 11 to 38)

Each group is one branch and one PR, with one commit per session inside it, in the order listed. S07 is withdrawn (FRD 1.1). Merge a group before starting the next.

### G1. C03b, C03c, C05: Chat commands, teach mode, conflict card

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-chat
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C03b-chat-commands.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C03c-chat-teach-mode.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\C05-conflict-card.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-chat
gh pr create --base develop --title "feat(chat): chat commands, teach mode, conflict card" --body "Sessions: C03b, C03c, C05"
```

### G2. S01, S02a, S02b: Login and RFP workspace

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-login-workspace
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S01-login.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S02a-workspace-list.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S02b-workspace-intake.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-login-workspace
gh pr create --base develop --title "feat(login-workspace): login and RFP workspace" --body "Sessions: S01, S02a, S02b"
```

### G3. S03, S04, S05: Development page, processing, closed record

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-development
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S03-development.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S04-processing.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S05-closed-record.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-development
gh pr create --base develop --title "feat(development): development page, processing, closed record" --body "Sessions: S03, S04, S05"
```

### G4. S06a, S06b: Flags page and Fix in chat

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-flags-review
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S06a-flags-page.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S06b-flags-fix-in-chat.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-flags-review
gh pr create --base develop --title "feat(flags-review): flags page and Fix in chat" --body "Sessions: S06a, S06b"
```

### G5. S06c, S06d: Missing information, proceed gate, versions

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-flags-gate
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S06c-flags-missing-and-assumption.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S06d-flags-gate-versions.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-flags-gate
gh pr create --base develop --title "feat(flags-gate): missing information, proceed gate, versions" --body "Sessions: S06c, S06d"
```

### G6. S08a, S08b, S08c: Output: TG sheet, approve, proposal, AI edit

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-output
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S08a-output-tg-sheet-approve.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S08b-output-proposal.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S08c-output-proposal-ai-edit.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-output
gh pr create --base develop --title "feat(output): output: TG sheet, approve, proposal, AI edit" --body "Sessions: S08a, S08b, S08c"
```

### G7. S09, S10a, S10b: Admin home and rates

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-admin-rates
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S09-admin-home.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S10a-rates-tree-editor.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S10b-rates-draft-publish.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-admin-rates
gh pr create --base develop --title "feat(admin-rates): admin home and rates" --body "Sessions: S09, S10a, S10b"
```

### G8. S11, S12, S13: Onboarding, location exceptions, dictionary

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-admin-reference
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S11-onboard-emirate.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S12-location-exceptions.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S13-land-use-dictionary.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-admin-reference
gh pr create --base develop --title "feat(admin-reference): onboarding, location exceptions, dictionary" --body "Sessions: S11, S12, S13"
```

### G9. S14, S15a, S15b: Templates, settings, users

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-admin-settings
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S14-templates.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S15a-settings.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S15b-users.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-admin-settings
gh pr create --base develop --title "feat(admin-settings): templates, settings, users" --body "Sessions: S14, S15a, S15b"
```

### G10. S16, S17: Rules and rule history

```bash
cd /d/trafquest-tg-automation/Trafquest-frontend
git checkout develop && git pull  # after the previous group's PR is merged
git checkout -b feature/fe-rules
claude
# paste:
# Build these frontend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S16-rules.md, d:\trafquest-tg-automation\trafquest-docs\sessions\frontend\S17-rule-history.md. Follow the README.md in that folder. Read only the files each session names. Do not push to main or develop. Keep api.js and mocks.js exactly as in backend README §6 and the backend session's API section; if a shape must change, update §6 and the backend session in the same PR. Run lint, format check, tests and build after each session.
npm run lint && npm run format:check && npm test && npm run build
git push -u origin feature/fe-rules
gh pr create --base develop --title "feat(rules): rules and rule history" --body "Sessions: S16, S17"
```
