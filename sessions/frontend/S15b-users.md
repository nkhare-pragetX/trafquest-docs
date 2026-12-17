# S15b Settings: users

**Branch:** `feature/fe-s15b-users` · **Depends on:** S15a · **Status:** see [README](README.md) §2

## Goal
Any signed-in user can create, edit, deactivate, reactivate and delete accounts for colleagues. There are **no roles**. This is also where a colleague sets a new password for someone (FRD; see Q1).

## Design
| Case | File | State |
|---|---|---|
| S15 | `project/AdminSettings.dc.html` | Users table |
| S15.3 | `project/AdminSettings-Create.dc.html` | Create account |
| S15.4 | `project/AdminSettings-Edit.dc.html` | Edit account |
| S15.5 | `project/AdminSettings-Delete.dc.html` | Delete account |

## Route
`/admin/settings` (users section). Dialogs on the same page.

## Build
- Section `<h2>` "Users", text "Everyone has the same access. The email is the user ID for sign-in." and the button "Create account".
- Users table "Full name | User ID (email) | Status | Last sign-in | Actions". Status "Active" or "Inactive"; a new account shows "Not signed in yet". Actions: "Edit", "Deactivate" (active) or "Reactivate" (inactive), "Delete account". No password column.
  - Deactivate toast: "{email} can no longer sign in. Their work and audit records stay."
  - Reactivate toast: "{email} can sign in again."
- S15.3 **Create** `Modal` "Create account": "Full name", "Email (user ID)" (placeholder "name@trafquest.ae"), "Password (at least 10 characters)", "Confirm password"; buttons "Cancel" and "Create account". Toast: "Account created. {email} can sign in now with this password."
- S15.4 **Edit** `Modal` "Edit account": same fields, the password labelled "New password (leave empty to keep the current one)"; buttons "Cancel" and "Save changes". Toast "Account updated." or "Account updated, password changed."
- S15.5 **Delete** `ConfirmDialog`: title "Delete {email}?", text "The account is removed and can no longer sign in. RFPs, studies and audit records keep the name of who did the work. To stop access but keep the account, use Deactivate instead."; buttons "Cancel" and "Delete account". Toast "Account {email} deleted."
- Guards: the last active account cannot be deactivated ("The last active user cannot be deactivated.") or deleted ("The last active user cannot be deleted.").
- **Do not build a role field.** The design's mock state still has leftover `role` and `inv` keys; ignore them.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/users` | List `{ id, fullName, email, status, lastSignIn }` (never a password) |
| POST | `/users` | Create; 409 `EMAIL_TAKEN` |
| PATCH | `/users/{id}` | Edit name, email, password (optional) or `status`; 409 `EMAIL_TAKEN`, 409 `LAST_ACTIVE_USER` |
| DELETE | `/users/{id}` | Delete; 409 `LAST_ACTIVE_USER` |

**Backend contract (backend README §6):** `GET /users` returns `{ items, total, page, pageSize }`, items with `lockVersion`. Create needs `passwordConfirm`. PATCH sends `baseVersion`; DELETE sends `?baseVersion=`; a stale one gets 409 `VERSION_CONFLICT`. Backend: B03.

## Mock data
Three invented users at `example.test` (two active, one inactive), plus a fourth for S15.3/S15.4 with "Not signed in yet".

## States
Table loading, error; dialog saving and server errors in the dialog.

## Validation (design texts, shown one at a time in a `role="alert"` box in the dialog)
- "Enter the full name."
- "Enter a valid email address."
- "An account with this email already exists." (also from the server)
- "The password must be at least 10 characters." (on edit only when a new password is typed)
- "The passwords do not match."

## Accessibility
- Password fields use `type="password"` and `autocomplete="new-password"`.
- Dialogs follow F03; the error is linked to its field; focus goes to it.
- Row buttons name the user ("Edit {email}", "Delete account {email}").

## Tests
One test per validation message; create, edit with and without a new password, deactivate, reactivate, delete; both last-active guards; no role field and no password column anywhere.

## Built (G9)
- The users table is a section on `/admin/settings` under Deployment. "Last sign-in" shows date and time, or "Not signed in yet".
- The create and edit dialogs check in the design's order and show one message in a `role="alert"` box; the field it is about gets `aria-invalid`, is described by the box and receives focus. Server 422 field errors and 409 `EMAIL_TAKEN` show the same way; other errors show in the box with no field.
- The last-active guards are checked in the browser and by the server (409 `LAST_ACTIVE_USER`); the message shows in an alert under the table. Every write reloads the table, also after an error.
- Each row button names the user: "Edit {email}", "Deactivate {email}", "Reactivate {email}", "Delete account {email}".

## Out of scope
Roles and permissions. Email invitations or reset emails (the platform sends no email).

## Done
- [ ] README §5 checklist
