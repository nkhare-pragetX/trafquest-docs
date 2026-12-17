# B03 Sign-in, sessions, users, audit log

**Branch:** `feature/be-b03-auth-users-audit` · **Depends on:** B02a · **Status:** see [README](README.md) §2

## Goal
Engineers sign in with email and password and get a server-side session in an `HttpOnly` cookie. Any signed-in user manages colleagues' accounts, with no roles and no email. Every later session gets three things from here: the `current_user` dependency, the shared `AppError` subclasses, and the one `audit.record(...)` service that writes `audit_entry`.

## FRD IDs and workflow sections
- E1: FR-AL-01 to FR-AL-06, AC-AL-01 to AC-AL-06.
- A3 users: FR-ST-02 to FR-ST-05 and FR-ST-07, AC-ST-02 to AC-ST-05 and AC-ST-07. FR-ST-01 and FR-ST-06 are B20.
- NFR-04 (actions traced to a user), NFR-05 (salted hashes, no secret in logs, unauthenticated requests denied), NFR-11 (no email).
- W §13.1 to §13.5, W §16.8, W §18.2. README §5: W10, W11, FQ15.

## Depends on
- B02a:
  - `app_user` (with `lock_version` and the partial unique `ix_app_user_email_lower`, plus `ix_app_user_full_name_lower`)
  - `auth_session`, `sign_in_attempt`, `audit_entry`
  - `setting` (keys `session_idle_minutes`, `session_keep_signed_in_days`, `sign_in_rate_limit`)
- B01: test layout and fixtures, `request_id_var`/`job_context`, `tq.failures`.
- New dependency, approved first: `argon2-cffi`. README §3 also lists `python-multipart` for B03, but login is JSON, so B06a adds it instead.

## Inputs and outputs
- `app/api/routes/auth.py`, `app/api/routes/users.py`
- `app/api/deps.py`: `current_user`, `CurrentUser`
- `app/schemas/auth.py`, `app/schemas/users.py`
- `app/services/auth/`: `passwords.py`, `sessions.py`, `sign_in.py`
- `app/services/users/`: `accounts.py`
- `app/services/audit.py`: `record`, `record_changes`
- `app/services/settings/store.py`: `get_current_setting(db, key, default)`. Read only: B04 seeds the rows, B20 writes them.
- `app/cli.py`: `create-first-account`
- `app/core/errors.py`: shared subclasses, see Errors
- `app/core/security.py`: origin check
- `app/api/router.py`: protected router

## Rules
**Sign-in** (`POST /auth/login`, W §13.1)
1. Normalise the email: trim, then compare in lower case. Read the rate limit from setting `sign_in_rate_limit` (default `{ "maxFailures": 5, "windowMinutes": 15 }`, W11).
2. Count rows in `sign_in_attempt` with `succeeded = false`, `failure_reason <> 'throttled'`, the same email and the same IP, inside the window (W §13.1 "this account and IP address").
   - If the count is at the limit, insert an attempt with `throttled` and return 429 `TOO_MANY_ATTEMPTS`.
   - `Retry-After` is the seconds until the oldest counted failure leaves the window. `Retry-After` is already an exposed CORS header.
   - Throttled tries do not extend the wait.
3. Find the account by `lower(email)` with `status <> 'deleted'`. Verify the password with argon2id (`argon2-cffi` `PasswordHasher` defaults) against the account's hash.
   - For an unknown email, verify against a dummy hash made once at start-up with the same parameters (W §13.1). Every case does one verify, so the answer time does not show which emails exist.
4. Refuse with one answer, 401 `INVALID_CREDENTIALS` "Invalid email or password", in four cases (FR-AL-02):
   - wrong password: reason `bad_credentials`
   - unknown email: reason `bad_credentials`
   - an `inactive` account: reason `account_inactive`, after a correct password only
   - only a deleted account has this email: reason `account_deleted`

   The reason goes only to `sign_in_attempt`.
5. On success, in one transaction:
   - A token from `secrets.token_urlsafe(32)`. `auth_session.token_hash` is its SHA-256 hex (W §13.1 step 4).
   - `idle_expires_at = now + session_idle_minutes` (default 60).
   - `absolute_expires_at = now + session_keep_signed_in_days` (default 14).
   - With `keepSignedIn`, `idle_expires_at = absolute_expires_at`: the session lasts to the limit across browser restarts (FR-AL-06, W §13.2).
   - Store `ip_address` and `user_agent` (cut to 400).
   - Set `app_user.last_sign_in_at`.
   - Insert an attempt with `auth_session_id`.
   - `audit.record(action='sign_in', entity_table='auth_session')`.
   - If the request carried a valid old session cookie, revoke it with `sign_out`.
   - If `check_needs_rehash` is true, re-hash the password.
6. **Cookie:** `__Host-tq_session`, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, no `Domain`.
   - With `keepSignedIn`: `Max-Age` up to the absolute limit.
   - Without it: no `Max-Age`, so the cookie ends with the browser (AC-AL-06).
   - The token is never in a response body.
   - The SPA and the API must be on the same site (for example `app.` and `api.` of one domain, or `localhost` ports), because `Lax` cookies are not sent cross-site.
7. **Client IP:** `request.client.host`. Behind the load balancer, uvicorn runs with `--proxy-headers` and `--forwarded-allow-ips` set to the balancer, an installation setting.
8. **Request bodies:** `StrictModel` trims strings, so `password` fields are typed `Annotated[str, StringConstraints(strip_whitespace=False, max_length=1024)]`. A password is never trimmed, and the length cap keeps argon2 work bounded.

**Each request** (`current_user`, W §13.2, FR-AL-03)

9. Read the cookie and hash it. Load `auth_session` joined to `app_user` by `uq_auth_session_token_hash`, where `revoked_at IS NULL`. Missing → 401 `UNAUTHENTICATED`.
10. Revoke the session (`revoked_at`, `revoke_reason`) and return 401 when any of these holds:
    - `now > absolute_expires_at`: reason `absolute_timeout`
    - `now > idle_expires_at`: reason `idle_timeout`
    - the user's status is `inactive`: reason `account_deactivated`
    - the user's status is `deleted`: reason `account_deleted`
11. Sliding idle window: when `last_seen_at` is more than 60 seconds old, set `last_seen_at = now`. For sessions without keep-signed-in, also set `idle_expires_at = min(now + idle, absolute)`. This is at most one write a minute per session.
12. `current_user` returns the `AppUser` and puts nothing in the request body. Writes take the user from here, never from the body (W §13.5).
13. **Router wiring.** `api_router` includes `health.router` and `auth.router` as they are. Every other router is included through `protected = APIRouter(dependencies=[Depends(current_user)])`. Inside `auth.router`, `logout` and `me` take `CurrentUser`, and only `login` is public. A test walks `app.routes` and fails if any route other than `POST /auth/login`, `GET /health` and `GET /health/ready` lacks the dependency.

**Origin check** (W §13.1 CSRF, W §18.2)

14. Middleware in `security.py`. For `POST`, `PUT`, `PATCH` and `DELETE` under `/api/v1`:
    - the `Origin` header must be one of `CORS_ALLOWED_ORIGINS`
    - if `Origin` is absent, the origin of `Referer` must be one
    - if both are absent, refuse

    Refused → 403 `ORIGIN_REJECTED`. This covers `/auth/login` (login CSRF). It is the second guard after `SameSite=Lax`, and the frontend adds no header (F05 build step 1).

**Users** (W §16.8, FR-ST-02 to FR-ST-05)

15. **Content rules,** checked in the service. Each failure is 422 `VALIDATION_ERROR` with `details: [{ field, message }]`, using the S15b texts:
    - `fullName` empty after trim: "Enter the full name."
    - `email` fails the `ck_app_user_email_format` pattern or is over 254: "Enter a valid email address."
    - `password` under 10 characters: "The password must be at least 10 characters."
    - `passwordConfirm` differs: "The passwords do not match."

    All failures are returned together (AC-ST-02 "with the field named").
16. **Email taken.** Another non-deleted account with the same `lower(email)` → 409 `EMAIL_TAKEN` "An account with this email already exists." (FRD A3 edge case). The service checks first. The unique index catches a race, and its `IntegrityError` is turned into the same error.
17. **Create:** `status = 'active'`, `password_changed_at = now`, `must_change_password = false` (W10), `created_by` = the actor. The account can sign in at once.
18. **Edit** (`PATCH`):
    - `baseVersion` must equal `lock_version`, else 409 `VERSION_CONFLICT`, with `details: [{ field: 'baseVersion', currentVersion }]`.
    - An absent or empty `password` keeps the current one (FR-ST-04). A new password sets `password_hash` and `password_changed_at`, then revokes every open session of that account with `password_changed`, the actor's own included when they change their own.
    - `status: 'inactive'` sets `deactivated_at` and revokes every session (`account_deactivated`).
    - `status: 'active'` clears `deactivated_at`.
19. **Delete:** `status = 'deleted'`, `deleted_at = now`. Sessions are revoked (`account_deleted`). The row, name and email stay, so records keep the name (FR-ST-05). A deleted account is `NOT_FOUND` to every user endpoint and cannot be reactivated.
20. **Last active account** (W §16.8). Deactivate and delete run, in their transaction, `SELECT id FROM app_user WHERE status = 'active' FOR UPDATE`.
    - If the target is active and is the only row, refuse with 409 `LAST_ACTIVE_USER`.
    - Two removals at the same time queue on the row locks. The second re-reads after the first commits and is refused.
21. A user may deactivate or delete their own account if another active account remains. Their session ends with it.

**First account** (W §13.4, W §18.5 step 3)

22. `python -m app.cli create-first-account --email <email> --full-name "<name>"`. The password is read with `getpass`, twice, or from standard input when it is not a terminal. Never from an argument (shell history).
    - It applies rules 15 and 16.
    - Under the same `FOR UPDATE` lock it refuses (exit 1, "An active account already exists.") when any active account exists.
    - It writes `audit_entry` `create` with `user_id = NULL` and `reason = 'first account'`.
    - It uses `argparse` (standard library).

**Audit service** (README §3 Data, FR-AL-05, NFR-04): conventions every session follows

23. `audit.record(db, *, action, entity_table, entity_id=None, user_id, rfp_id=None, field_key=None, old_value=None, new_value=None, driven_by=None, decision_level=None, rule_id=None, rule_version=None, land_use_alias_id=None, field_value_id=None, source_document_id=None, page_no=None, source_ref=None, confidence_score=None, reason=None) -> AuditEntry`
    - Adds the row to the caller's session. It never commits, so the entry and the change succeed or fail together.
    - `request_id` comes from `request_id_var` (or the job's, through `job_context`).
24. `audit.record_changes(db, *, before, after, fields, entity_table, entity_id, user_id, rfp_id=None, reason=None)` writes one `update` row per field that changed.
25. Conventions:

| Item | Rule |
|---|---|
| `user_id` | The signed-in user. In a job: `background_job.created_by`. `NULL` only for system work (seed, cleanup, first account) |
| `entity_table`, `entity_id` | The table and row changed. `field_key` is the column, or the domain key for values (`field_value.field_key`) |
| `action` | `create` (one row, `new_value` a short summary), `update` (one row per field), `delete`, `status_change` (`field_key = 'status'`), `gate_passed`/`gate_failed` (`field_key` `proceed` or `approve`, `reason` lists what is missing), `sign_in`, `sign_out`, `password_change`, `deactivate`, `reactivate`, and the others in `audit_action` |
| `old_value`, `new_value` | Text. `Decimal` as `str`. Objects as compact JSON with sorted keys. Never RFP document text beyond the quote the provenance needs |
| `rfp_id` | Set for anything that belongs to an RFP, so the audit export (B21b) is one indexed query (`ix_audit_entry_rfp_id_created_at`) |
| Provenance | Values set by rule, dictionary or document fill `rule_id`/`rule_version`, `land_use_alias_id`, `source_document_id`/`page_no`/`source_ref`, `driven_by`, `decision_level` |
| Forbidden | `field_key` in `{password, password_hash, token, token_hash}` raises `ValueError`. A password change is `action = 'password_change'` with both values null |
| Reads | Not audited |

## Data
- **Reads and writes:**
  - `app_user`: all columns except `must_change_password`, which is only read.
  - `auth_session`: all columns.
  - `sign_in_attempt`: insert only.
  - `audit_entry`: insert only.
  - `setting`: read the current rows of the three keys.
- **Migration:** none. The two `app_user` index changes are in B02a.
- **Indexes used:**
  - `uq_auth_session_token_hash` (every request)
  - `ix_auth_session_user_id` (revoke all)
  - `ix_sign_in_attempt_email_attempted_created_at` (rate limit)
  - `ix_app_user_email_lower` (sign-in, email taken)
  - `ix_app_user_full_name_lower` (list sort)
  - `ix_app_user_status` (last-active lock)
  - `ix_setting_setting_key`
- **Seed:** none. Code defaults match W11, until B04 seeds the setting rows.
- **Retention (BQ8):** the B06b cleanup job deletes old `auth_session` and `sign_in_attempt` rows. `sign_in_attempt.auth_session_id` references the session with `RESTRICT`. So the cleanup must delete attempts first, or delete only sessions no kept attempt points to (reported).

## API
| Method, path | Request | Response | Status |
|---|---|---|---|
| `POST /auth/login` | `{ email, password, keepSignedIn?: false }` | `{ id, fullName, email }` plus the cookie | 200, 401 `INVALID_CREDENTIALS`, 403, 422, 429 (`Retry-After`) |
| `POST /auth/logout` | none | empty. Revokes (`sign_out`), clears the cookie, audits `sign_out` | 204, 401 |
| `GET /auth/me` | none | `{ id, fullName, email }` | 200, 401 |
| `GET /users?page=1&pageSize=50` | none | `{ items: [{ id, fullName, email, status, lastSignIn, lockVersion }], total, page, pageSize }`. `status` is `active` or `inactive`. `lastSignIn` is ISO time or `null` (S15b "Not signed in yet"). Sorted by `lower(full_name)`, then `id`. Deleted accounts are left out. No filters | 200 |
| `POST /users` | `{ fullName, email, password, passwordConfirm }` | the user item | 201, 409 `EMAIL_TAKEN`, 422 |
| `PATCH /users/{id}` | `{ baseVersion, fullName?, email?, password?, passwordConfirm?, status?: 'active'\|'inactive' }` | the user item | 200, 404, 409 `EMAIL_TAKEN`, `LAST_ACTIVE_USER`, `VERSION_CONFLICT`, 422 |
| `DELETE /users/{id}?baseVersion=` | none | empty | 204, 404, 409 `LAST_ACTIVE_USER`, `VERSION_CONFLICT` |

No response contains a password, a hash or a token (AC-ST-03). No reset, forgot or invite route exists (FR-AL-04, NFR-11).

**Frontend match**
- **S01:** matches. 401 `INVALID_CREDENTIALS` gives S01.1 "Invalid email or password". 429 gives "Too many attempts. Wait a minute and try again.". S01 sends no `keepSignedIn`, and the default `false` applies.
- **F05:** `/auth/me` and the login response return `fullName`, not `name`. Unsafe requests need no CSRF header (the origin check is server-side). The cookie flags are as F05 proposes.
- **S15b:** shape changes.
  - The list is wrapped in `{ items, total, page, pageSize }`.
  - Items carry `lockVersion`.
  - `POST` needs `passwordConfirm`.
  - `PATCH` needs `baseVersion` (409 `VERSION_CONFLICT` reloads the table).
  - `DELETE` needs `?baseVersion=`.
  - The 409 `LAST_ACTIVE_USER` message is the S15b guard text for the action.

## Background jobs
None. Session and attempt cleanup is the B06b daily job.

## Errors
Shared subclasses added to `app/core/errors.py` and used by every session: `Unauthenticated`, `NotFound`, `VersionConflict`, `ValidationFailed`. A caller may pass a more specific message (for example "This document does not exist.").

| `AppError` subclass | HTTP | Code | Message |
|---|---|---|---|
| `Unauthenticated` | 401 | `UNAUTHENTICATED` | "Your session has ended. Sign in again." |
| `InvalidCredentials` | 401 | `INVALID_CREDENTIALS` | "Invalid email or password" |
| `OriginRejected` | 403 | `ORIGIN_REJECTED` | "This request was blocked. Reload the page and try again." |
| `NotFound` | 404 | `NOT_FOUND` | "This account does not exist." |
| `EmailTaken` | 409 | `EMAIL_TAKEN` | "An account with this email already exists." |
| `LastActiveUser` | 409 | `LAST_ACTIVE_USER` | "The last active user cannot be deactivated." / "The last active user cannot be deleted." |
| `VersionConflict` | 409 | `VERSION_CONFLICT` | "Someone else changed this. Reload to see the latest version." |
| `ValidationFailed` | 422 | `VALIDATION_ERROR` | "Check the highlighted fields." (details carry the rule 15 texts) |
| `TooManyAttempts` | 429 | `TOO_MANY_ATTEMPTS` | "Too many attempts. Wait a minute and try again." |

## Security and audit
- No roles. Every signed-in user may use every route (W §2 decision 10).
- Only hashes are stored: argon2id for passwords, SHA-256 for tokens.
- Audit rows:
  - `sign_in` and `sign_out`
  - `create`, `update` (per field), `password_change`, `deactivate`, `reactivate` and `delete` on `app_user`, each with the actor (AC-AL-05, AC-ST-07)
- Never logged or returned:
  - passwords, hashes, tokens, the cookie value
  - the typed email of a failed sign-in (it is kept in `sign_in_attempt` only)
- The redaction filter stays as a backstop.
- No mail library, mail setting or reset token exists anywhere (AC-AL-04).

## Scale and performance
- Tens of accounts and about 100 sign-ins a day (DB design).
- An argon2 verify costs about 50 ms of CPU. The routes are sync `def`, so they run in the thread pool.
- Each request makes one indexed session lookup, plus at most one write a minute.
- The last-active lock covers tens of rows.

## Observability
- **Logs:**
  - `auth.sign_in` (`user_id` or `-`, `outcome`)
  - `auth.session_ended` (`session_id`, `reason`)
  - `users.changed` (`user_id`, `actor_id`, `action`)
  - `auth.origin_rejected` (`method`, `path`)
- **Metrics:**
  - `tq.auth.sign_in`, counter, attribute `outcome`: `success`, `bad_credentials`, `account_inactive`, `account_deleted`, `throttled`
  - `tq.auth.session_ended`, counter, attribute `reason`
- **Request ID:** `audit_entry.request_id` comes from `request_id_var`.

## Tests
- **Unit**
  - Unknown email calls verify once against the dummy hash.
  - Password fields are not trimmed.
  - `audit.record` refuses forbidden field keys and fills `request_id`.
  - `record_changes` writes only changed fields.
  - The route walk (rule 13).
  - Origin check: allowed, absent, foreign, `Referer` fallback.
- **Integration**
  - Idle expiry: set `idle_expires_at` in the past, and the next request is 401 and revoked `idle_timeout`.
  - Absolute expiry.
  - Sliding update at most once a minute.
  - Two threads deactivating the last two active accounts: exactly one 409.
  - The email race gives `EMAIL_TAKEN`, not 500.
  - A deleted account's email can be reused.
  - CLI: refuses when an active account exists, creates one otherwise, and reads no password from argv.
- **Acceptance**

| AC ID | Test |
|---|---|
| AC-AL-01 | `test_ac_al_01_sign_in_sets_session_cookie`: 200, cookie flags, `/auth/me` works, no role field |
| AC-AL-02 | `test_ac_al_02_four_failures_one_message_and_throttle`: four cases give identical bodies apart from `request_id`; the sixth try is 429 with `Retry-After` |
| AC-AL-03 | `test_ac_al_03_idle_password_deactivation_end_sessions` |
| AC-AL-04 | `test_ac_al_04_no_reset_route_or_mail_setting` |
| AC-AL-05 | `test_ac_al_05_account_writes_carry_actor` |
| AC-AL-06 | `test_ac_al_06_keep_signed_in_cookie_and_window`: `Max-Age` set and the session survives 61 idle minutes; without it, no `Max-Age` and the idle limit applies |
| AC-ST-02 | `test_ac_st_02_create_validation_names_fields_and_signs_in` |
| AC-ST-03 | `test_ac_st_03_no_password_in_any_response` |
| AC-ST-04 | `test_ac_st_04_colleague_sets_password_and_it_works` |
| AC-ST-05 | `test_ac_st_05_next_request_effect_and_last_active_refused` |
| AC-ST-07 | `test_ac_st_07_account_changes_audited_with_user_and_time` |

- **Fixtures** (`tests/fixtures/users.py`, invented only):
  - `make_user(db, email="engineer@example.test", password="correct-horse-1", status="active")`
  - `signed_in_client` (`TestClient(base_url="https://testserver", headers={"Origin": "http://localhost:5173"})`, so the `Secure` cookie is sent)

## Out of scope
- `GET`/`PUT /settings/limits` and editing the three settings (B20). Seeding their defaults (B04).
- The cleanup job (B06b).
- `must_change_password` flow (W10: not now). SSO, two-factor sign-in, roles.
- Sign-in and users screens (F05, S01, S15b).

## As built (G1, 17 December 2026)
- Route walk (rule 13): FastAPI 0.167 keeps included routers nested, so the test reads every operation from the OpenAPI document and calls it without a cookie: each answers 401 except `POST /auth/login`, `GET /health` and `GET /health/ready`.
- Sign-in writes `last_sign_in_at` (and a re-hash) with a Core update, so a sign-in never changes `lockVersion` and S15b edits do not conflict with it.
- A client address that is not an IP (for example a test client) is stored as null; the rate limit then compares email and a null address.
- `create-first-account` also takes a transaction advisory lock, so two runs at once cannot both create an account.
- A user who ends their own session (own password change, deactivate or delete) gets the cookie cleared in the same response.
- No coverage tool is installed (`pytest-cov` would be a new dependency); tests cover every rule and AC above.

## Done
- [ ] README §7 checklist
- [ ] Every router except login and health is behind `current_user` (route-walk test)
- [ ] `audit.record` conventions in rule 25 are written in the module docstring, for later sessions
- [ ] First-account command documented in the repo README install steps
- [ ] F05 and S15b API sections updated for `fullName`, the list wrapper, `passwordConfirm` and `baseVersion`, in the same PR (README §3 API)
