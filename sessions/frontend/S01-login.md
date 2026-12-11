# S01 Login

**Branch:** `feature/fe-s01-login` · **Depends on:** F05 · **Status:** see [README](README.md) §2

> **S01.2–S01.4 are blocked by Q1** (README §4). The design emails a reset link; the FRD says the platform sends no email and a colleague sets a new password in Admin, Settings, Users (S15b). Build S01 and S01.1 now.

## Goal
Engineers sign in with email and password and land on the RFP workspace.

## Design
| Case | File | State |
|---|---|---|
| S01 | `project/Main.dc.html` | Sign in |
| S01.1 | `project/Main-Invalid.dc.html` | Invalid credentials |
| S01.2 | `project/Main-Reset.dc.html` | Reset password (**Blocked, Q1**) |
| S01.3 | `project/Main-NewPassword.dc.html` | Set a new password (**Blocked, Q1**) |
| S01.4 | `project/Main-LinkExpired.dc.html` | Reset link expired (**Blocked, Q1**) |

## Route
`/login` (public). Cases are states of this page, not routes.

## Build
`src/pages/login/LoginPage.jsx`, no app layout, no chat:
- Centred card, max 440px: brand "Traf**Quest**", subtitle "Trip Generation Intelligence Platform".
- `<h1>` "Sign in"; "Email" (type email, placeholder "name@trafquest.ae"); "Password"; button "Sign in".
- Note: "After sign-in everyone opens the RFP workspace. No account yet? Ask a colleague to create one in Admin, Settings."
- "Forgot password?": until Q1 is answered, show the FRD behaviour as text, not a link to a reset form: "Ask a colleague to set a new password in Admin, Settings." (Confirm the wording with the user.)
- S01.1: `Alert` (`role="alert"`) "Invalid email or password" above the fields; keep the email, clear the password.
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

## Tests
- S01: successful sign-in goes to `/rfps`; with `next` goes there.
- S01.1: wrong password shows the alert, keeps the email, clears the password.
- Empty fields show field errors and do not call the API.
- No reset form is reachable while Q1 is open.

## Out of scope
- S01.2–S01.4 until Q1 is answered.
- Sign-up (accounts are created in S15b).
- "Remember me", SSO, two-factor sign-in.

## Done
- [ ] README §5 checklist
- [ ] Q1 status written into this file; S01.2–S01.4 either built (new PR) or removed
