# F05 Routing, auth shell and data layer

**Branch:** `feature/fe-f05-routing-auth-data` · **Depends on:** F04 · **Status:** see [README](README.md) §2

## Goal
Signed-out users can reach only `/login`. Every screen session gets the same pattern for server data, mocks, version conflicts and errors.

## Design
- Links between screens: the top bar, back links and buttons in each screen file (no screen map file is in the current design set).
- `project/Main.dc.html` (S01): "After sign-in everyone opens the RFP workspace." `Main-Invalid.dc.html` (S01.1): "Invalid email or password". `Main-Reset.dc.html` (S01.2): "Ask a colleague to set a new password for you in Admin, Settings, Users. The platform sends no reset email or link."

## Route
- `/login` is public. Every other route needs a signed-in user.
- A signed-out user on a protected route goes to `/login?next=<path>`. After sign-in, go to `next` only if it is a relative path inside the app (starts with `/`, not `//`); otherwise `/rfps`.
- A signed-in user on `/login` goes to `/rfps`.

## Build
1. **Auth (confirmed against backend B03, 16 December 2026):**
   - Session cookie set by the backend: `HttpOnly`, `Secure`, `SameSite=Lax`. The frontend never sees or stores a token. `apiClient` uses `withCredentials: true`.
   - If the backend asks for a CSRF header on unsafe methods, add it in `apiClient`.
   - `useCurrentUser()` (query on `GET /auth/me`), `useSignIn()`, `useSignOut()`.
   - `RequireAuth` route element: shows a full-page spinner while `/auth/me` loads; redirects on 401.
   - Any 401 from any call: clear the query cache and go to `/login?next=…`.
   - Sign out: `POST /auth/logout`, clear the query cache, go to `/login`.
   - Connect the F04 layout hook to the real user and deployment mode.
2. **Data layer conventions** (write them into `src/features/README.md`):
   - `src/features/<area>/api.js`: plain functions that call `apiClient` and return data.
   - `src/features/<area>/queries.js`: TanStack Query hooks. Query keys are arrays starting with the area, for example `['rfps', rfpId, 'review']`.
   - Mutations invalidate the keys they change. No optimistic updates unless the session says so.
3. **Known error codes** in `src/lib/api/errors.js`, used by screens:
   - `UNAUTHENTICATED` (401): handled globally.
   - `VERSION_CONFLICT` (409): someone else saved first (S06.8, S08.5). The screen reloads the data and shows its banner.
   - `VALIDATION_ERROR` (422): field errors in `details`; `Field` shows them.
   - `GATE_FAILED`: the server gate refused (S06.9, S08 Approve).
   - Agree the codes with the backend error envelope `{ error: { code, message, details, request_id } }`.
4. **Mocks in development. Decided (16 December 2026): MSW** (`msw` dev dependency, approved by the user):
   - One handler set in `src/mocks/handlers.js` (each area adds its `mocks.js` handlers) for `npm run dev` and for tests (`src/test/server.js`).
   - Dev: mocks load only when `import.meta.env.DEV` and `VITE_USE_MOCKS=true`. The `msw/vite` plugin serves the worker script in dev; nothing is copied to `public/`.
   - `npm run build` runs `scripts/check-dist.js`, which fails if mock code or data is in `dist/`.
   - Tests: MSW 3 cannot patch jsdom's `XMLHttpRequest`, so `src/test/setup.js` sends Axios through its fetch adapter.
5. **Route code splitting:** each screen route uses the router's `lazy`, so admin code is not loaded on the workspace.
6. Route `errorElement` uses the `ErrorBoundary` fallback.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| POST | `/auth/login` | `{ email, password, keepSignedIn }` → user; sets the cookie. `keepSignedIn` is FR-AL-06; the S01 design shows no such checkbox (S01 session decides the control) |
| POST | `/auth/logout` | Ends the session |
| GET | `/auth/me` | Current user `{ id, fullName, email }` or 401 |
| GET | `/settings/deployment` | `{ mode: 'cloud' | 'local' }` for the top bar badge |

**Backend contract (backend README §6):** Login and `/auth/me` return `{ id, fullName, email }`. No CSRF header: the server checks the request origin (403 `ORIGIN_REJECTED`). Login failure is 401 `INVALID_CREDENTIALS`. Backend: B03.

**As built:** `GET /auth/me` 401 is read as "signed out" (`null`), not an error. Any other `UNAUTHENTICATED` response clears the query cache and the guard redirects with `?next`. Sign out clears the cache and goes to `/login` without `?next`, even if `POST /auth/logout` fails. `/settings/deployment` lives in `src/features/settings/` (S15a extends it).

## Mock data
One user: name "Test Engineer", email `engineer@example.test` (any password signs in). Deployment mode `cloud`; `VITE_MOCK_DEPLOYMENT_MODE=local` switches it to `local`.

## States
- Loading `/auth/me`: full-page spinner with the label "Loading".
- `/auth/me` network error: full-page `ErrorState` with "Try again".

## Validation
`next` must be a same-app relative path (see Route).

## Accessibility
The full-page spinner has a text label. Redirects do not trap focus; after redirect, focus is on the page `<h1>`.

## Tests
- Signed out on `/rfps/1/review` → `/login?next=%2Frfps%2F1%2Freview`.
- `next=https://evil.example` and `next=//evil.example` → `/rfps` after sign-in.
- A 401 on any query sends the user to `/login` and clears the cache.
- `VERSION_CONFLICT` maps from a 409 envelope.
- Production build has no mock files (a script or test checks `dist/`).

## Out of scope
- The sign-in form itself (S01).
- Password reset: there is none. A colleague sets a new password in Admin, Settings, Users (S01.2, S15).
- User roles: there are none.

## Done
- [x] README §5 checklist
- [x] Auth approach confirmed with the backend and written into this file
- [x] Mock approach approved by the user and written into this file
- [x] `src/features/README.md` written
