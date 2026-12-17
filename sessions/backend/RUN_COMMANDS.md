# Backend sessions: commands to run

Repo: `d:\trafquest-tg-automation\Trafquest-backend`. The 30 sessions are built in **11 groups** (G1 to G11), grouped by function and in dependency order. Each group is one branch and one PR into `develop`, with one commit per session inside it. Never push to `main` or `develop`. Use Conventional Commit PR titles (the `pr-rules` check needs them). Merge a group before starting the next. Every group is built to production grade (see the prompts).

## One-time setup

```powershell
# 1. On GitHub: create develop from main (branch dropdown → "Create branch: develop from main"). The pre-push hook blocks pushing it locally.
# 2. Merge the scaffold: open a PR chore/project-setup → develop titled "chore: project setup", then merge it.
# 3. Local virtual environment (Python 3.15):
cd D:\trafquest-tg-automation\Trafquest-backend
py -3.15 -m venv .venv
.venv\Scripts\pip install -r requirements-dev.txt
.venv\Scripts\pre-commit install
# 4. .env from .env.example if the repo has one. B01 adds the local PostgreSQL 18 + pgvector; follow what it says (for example Docker).
```

## Every group (same steps)

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull   # after the previous group's PR is merged
git checkout -b <branch>
claude
# paste the group prompt
# checks (each session runs them too):
.venv\Scripts\ruff check . ; .venv\Scripts\ruff format --check . ; .venv\Scripts\pytest ; .venv\Scripts\pip-audit -r requirements-dev.txt
git push -u origin <branch>
gh pr create --base develop --title "<title>" --body "Sessions: <ids>"
```

## Groups

### G1. B01, B02a, B03: Foundation and auth: setup, core schema, sign-in, users, audit

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-auth
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B01-project-setup.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B02a-schema-core.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B03-auth-users-audit.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Shared API models (do this in B01, before any endpoint): in app/api/schemas.py create ApiModel (response base, camelCase output through a Pydantic alias generator, populate by name), make StrictModel camelCase on input too, add Page[T] (generic { items, total, page, pageSize }), VersionedBody (a request base carrying baseVersion) and one shared dependency for the page and pageSize query parameters (page default 1, pageSize default 50, max 200). Add unit tests for them, and use them in every endpoint you build. Success responses are returned directly, with no { data, meta } wrapper (the frontend reads them that way); errors keep the README shape through AppError. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-auth
gh pr create --base develop --title "feat(auth): foundation and auth: setup, core schema, sign-in, users, aud" --body "Sessions: B01, B02a, B03"
```

### G2. B02b, B04, B05: Pipeline schema, reference data and rates, calculation engine

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-rates-calc
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B02b-schema-pipeline.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B04-reference-data-rates.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B05-calculation-engine.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-rates-calc
gh pr create --base develop --title "feat(rates-calc): pipeline schema, reference data and rates, calculation" --body "Sessions: B02b, B04, B05"
```

### G3. B06a, B06b: Storage, upload, ZIP, job queue and processing pipeline

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-intake
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B06a-storage-upload.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B06b-jobs-pipeline.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-intake
gh pr create --base develop --title "feat(intake): storage, upload, ZIP, job queue and processing pipeline" --body "Sessions: B06a, B06b"
```

### G4. B07, B08: Read PDF, DOCX, OCR and XLSX

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-reading
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B07-read-pdf-docx-ocr.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B08-read-xlsx.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-reading
gh pr create --base develop --title "feat(reading): read PDF, DOCX, OCR and XLSX" --body "Sessions: B07, B08"
```

### G5. B09, B10a, B10b, B11: AI client, fact extraction, checks, merge into lines

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-extraction
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B09-inference-client.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B10a-extract-facts.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B10b-check-and-score.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B11-merge-lines.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-extraction
gh pr create --base develop --title "feat(extraction): aI client, fact extraction, checks, merge into lines" --body "Sessions: B09, B10a, B10b, B11"
```

### G6. B12a, B12b: Rule book: jurisdiction, structure, class, quantity

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-rule-book
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B12a-jurisdiction-structure.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B12b-class-quantity.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-rule-book
gh pr create --base develop --title "feat(rule-book): rule book: jurisdiction, structure, class, quantity" --body "Sessions: B12a, B12b"
```

### G7. B13a, B13b, B14: Flags, review payload, corrections, missing information emails

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-review
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B13a-flags-review.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B13b-corrections-recalc.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B14-missing-info-emails.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-review
gh pr create --base develop --title "feat(review): flags, review payload, corrections, missing information em" --body "Sessions: B13a, B13b, B14"
```

### G8. B16, B17a, B17b: Rules store, chat threads, chat commands and teach

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-rules-chat
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B16-rules-store.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B17a-chat-search.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B17b-chat-commands-teach.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-rules-chat
gh pr create --base develop --title "feat(rules-chat): rules store, chat threads, chat commands and teach" --body "Sessions: B16, B17a, B17b"
```

### G9. B18, B19, B20: Admin: rates, onboarding, dictionary, templates, settings

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-admin
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B18-rates-admin.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B19-onboarding-locations-dictionary.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B20-templates-settings-health.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-admin
gh pr create --base develop --title "feat(admin): admin: rates, onboarding, dictionary, templates, settings" --body "Sessions: B18, B19, B20"
```

### G10. B15, B21a, B21b, B22: Output, approval, workspace, audit export, proposal

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-output-workspace
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B15-snapshot-output-approval.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B21a-workspace-revisions.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B21b-audit-export.md, d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B22-proposal-ai-edit.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-output-workspace
gh pr create --base develop --title "feat(output-workspace): output, approval, workspace, audit export, propo" --body "Sessions: B15, B21a, B21b, B22"
```

### G11. B23: Test set and quality report

```powershell
cd D:\trafquest-tg-automation\Trafquest-backend
git checkout develop; git pull
git checkout -b feature/be-quality
claude
# paste:
# Build these backend sessions in order, one commit per session (Conventional Commit, scope = session id): d:\trafquest-tg-automation\trafquest-docs\sessions\backend\B23-test-set-quality.md. Follow the README.md in that folder (rules, order and the §7 checklist). Read only the files each session names. Keep every API path, request and response exactly as in README §6 and the session's API section, because the frontend is already built against it; if a shape must change, update §6 and the frontend session in the same PR. Use invented data only, never real RFP or client data. Build it production grade, not a prototype: implement every section of each session file in full (rules, data, API, errors, security and audit, scale and performance, observability, tests, Done checklist), with no TODOs, stubs or placeholder logic left in the code. Validate all input at the API boundary; use parameterised SQL, transactions and row locks where the session says; keep secrets in settings, never in code or logs; return the README error shapes; make every background job idempotent and safe to retry. Add the session's indexes and migrations with a working downgrade. Use structured logs with the request ID, and no personal or client data in logs. Write the unit, integration and acceptance tests the session lists, against a real PostgreSQL (not SQLite or mocks of the database); new code must be covered by tests. Reuse the shared API models in app/api/schemas.py (ApiModel, StrictModel, Page[T], VersionedBody, the paging dependency); do not define your own paging, camelCase or version models, and add no { data, meta } wrapper to success responses. Do not add a dependency without asking me first. Run ruff check, ruff format --check, pytest and pip-audit after each session. Do not push to main or develop.
git push -u origin feature/be-quality
gh pr create --base develop --title "feat(quality): test set and quality report" --body "Sessions: B23"
```
