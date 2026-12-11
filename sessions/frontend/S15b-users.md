# S15b Settings: users

**Branch:** `feature/fe-s15b-users` · **Depends on:** S15a · **Status:** see [README](README.md) §2

## Goal
Any signed-in user can create, edit and delete accounts for colleagues. There are **no roles**. This is also where a colleague sets a new password for someone (FRD; see Q1).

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
- Users table (columns from the file: name, email, status, last active, actions).
- S15.3 **Create** `Modal`: full name, email, password, confirm password.
- S15.4 **Edit** `Modal`: name, email, active status, and "Set a new password" (password + confirm).
- S15.5 **Delete** `ConfirmDialog`.
- Guards: you cannot deactivate or delete the last active user; show the design's message. Also block deleting yourself, unless the design allows it (check the file).
- **Do not build a role field.** The design's mock data has a leftover `role` key; ignore it.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/users` | List |
| POST | `/users` | Create; 409 `EMAIL_TAKEN` |
| PATCH | `/users/{id}` | Edit (password optional) |
| DELETE | `/users/{id}` | Delete; 409 `LAST_ACTIVE_USER` |

## Mock data
Three invented users at `example.test`.

## States
Table loading, error; dialog saving and server errors in the dialog.

## Validation (design texts)
- "Enter the full name."
- "Enter a valid email address."
- "An account with this email already exists." (server)
- "The password must be at least 10 characters."
- "The passwords do not match."

## Accessibility
- Password fields use `autocomplete="new-password"`; a "Show password" toggle is optional.
- Dialogs follow F03; errors linked to fields; focus to the first error.

## Tests
One test per validation message; create, edit with new password, delete; last-active-user guard; no role field anywhere.

## Out of scope
Roles and permissions. Email invitations or reset emails (the platform sends no email).

## Done
- [ ] README §5 checklist
