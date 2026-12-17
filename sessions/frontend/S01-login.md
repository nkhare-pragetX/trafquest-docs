# S01 Login

**Branch:** `feature/fe-s01-login` · **Depends on:** F05 · **Status:** see [README](README.md) §2

## Goal
Engineers sign in with email and password and land on the RFP workspace. A forgotten password is reset by a colleague; the platform sends no email.

## Design
| Case | File | State |
|---|---|---|
| S01 | `project/Main.dc.html` | S01 Login |
| S01.1 | `project/Main-Invalid.dc.html` | Case of S01: Invalid credentials |
| S01.2 | `project/Main-Reset.dc.html` | Case of S01: Forgot password |

The design has no other login cases (no reset link, no new-password or expired-link page). Q1 is answered: FRD and design agree.

## Route
`/login` (public). S01.2 is a state of this page (`/login?view=forgot`), not a separate route.

## Build
`src/pages/login/LoginPage.jsx`, no app layout, no chat:
- Centred card: brand "Traf**Quest**", subtitle "Trip Generation Intelligence Platform".
- S01: `<h1>` "Sign in"; "Email" (type email, placeholder "name@trafquest.ae"); "Password"; button "Sign in"; link "Forgot password?". Note under the form: "After sign-in everyone opens the RFP workspace. No account yet? Ask a colleague to create one in Admin, Settings."
- S01.1: `<h1>` "Sign in"; `Alert` (`role="alert"`) "Invalid email or password" above the fields; keep the email, clear the password; "Forgot password?" stays.
- S01.2: `<h1>` "Forgot your password?"; text "Ask a colleague to set a new password for you in Admin, Settings, Users. The platform sends no reset email or link."; link "Back to sign in".
- On success go to `next` (F05 rules) or `/rfps`.

## API (proposed)
`POST /auth/login` (F05). 401 `INVALID_CREDENTIALS` → S01.1. 429 → "Too many attempts. Wait a minute and try again." (the backend owns the rate limit).

## Mock data
`engineer@example.test` / `correct-horse-1` signs in; anything else returns 401.

## States
- Submitting: button busy ("Signing in…"), fields read-only.
- Network error: `Alert` with the message and request reference.

## Validation
- Email required and must look like an email: "Enter your email address." / "Enter a valid email address."
- Password required: "Enter your password."
- Never say which of email or password was wrong (S01.1 text covers both).

## Accessibility
- `autocomplete="username"` and `autocomplete="current-password"`.
- On error, focus moves to the alert or the first invalid field.
- Enter in either field submits.
- Opening S01.2 moves focus to its heading; "Back to sign in" returns focus to "Forgot password?".

## Tests
- S01: successful sign-in goes to `/rfps`; with `next` goes there.
- S01.1: wrong password shows the alert, keeps the email, clears the password.
- S01.2: "Forgot password?" shows the colleague text and no form; "Back to sign in" returns.
- Empty fields show field errors and do not call the API.

## Out of scope
- Any reset email, reset link or self-service password change (not in the FRD or the design).
- Sign-up (accounts are created in S15b).
- "Remember me", SSO, two-factor sign-in.

## Build decisions (G2)
- The mock signs in only `engineer@example.test` / `correct-horse-1` (`MOCK_PASSWORD` in `src/features/auth/mocks.js`); F05's auth tests use the real form.
- S01 sends `{ email, password }` only (Q15 open; the server default `keepSignedIn: false` applies).
- The 401 and 429 texts are the server's `message`; other errors add "Reference: …".

## Done
- [x] README §5 checklist
