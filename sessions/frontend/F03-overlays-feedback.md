# F03 Overlays and feedback

**Branch:** `feature/fe-f03-overlays-feedback` · **Depends on:** F02 · **Status:** see [README](README.md) §2

## Goal
Build the parts that sit on top of a page: dialogs, a side drawer, toasts, menus and tooltips. The design shows them but has no focus handling; this session adds it.

## Design
- Modal: user dialogs in `AdminSettings-Create.dc.html` (S15.3), `AdminSettings-Edit.dc.html` (S15.4), `AdminSettings-Delete.dc.html` (S15.5); rate dialogs "Add class", "Review draft", "Import revised workbook" in `AdminRates-AddClass.dc.html` (S10.1), `AdminRates-Review.dc.html` (S10.3), `AdminRates-Import.dc.html` (S10.4); the change dialog in `Review.dc.html` (in the markup; no case draws it open).
- Drawer: source drawer (460px, right) in `Output-RowSource.dc.html` (S08.6).
- Toast: every screen (`.toast`, bottom centre, about 2.6 seconds).
- Menu: row "More" menu with "Export audit log" in `Workspace-Export.dc.html` (S02.5).
- Tooltip: the quote on a source line in `C02-SourceLine.dc.html` and the S08 TG sheet (`Output.dc.html`); "Runs on TrafQuest servers" on the "Local mode" badge (F04).

## Route
None.

## Build
| Component | Notes |
|---|---|
| `Modal` | `role="dialog"`, `aria-modal="true"`, labelled by its title, optional description. Focus moves into the dialog on open, is trapped while open, and returns to the opener on close. Escape and the Cancel button close it (a prop can block closing while a save is running). Backdrop `--backdrop`. Page behind is `inert`. Portal to `document.body`. |
| `ConfirmDialog` | `Modal` with a message, a confirm button (optionally destructive) and Cancel. |
| `Drawer` | Right side panel, 460px wide (full width on small screens), same focus rules as `Modal`, `aria-labelledby` its heading, "Close" button. |
| `ToastProvider` / `useToast()` | Bottom centre, `role="status"`, auto-hide after 2.6 seconds, pause on hover and focus, one at a time (newest replaces). Errors that need action are **not** toasts; they are `Alert`s on the page. |
| `Menu` | Menu button pattern: `aria-haspopup`, `aria-expanded`, arrow keys, Escape closes and returns focus. |
| `Tooltip` | Shows on hover **and** focus, `aria-describedby`, Escape hides it. Never the only place important text lives. |

Write it without new dependencies. Native `<dialog>` is allowed if jsdom tests can cover it; otherwise build the focus trap.

## API and mock data
None.

## States
- A modal that saves shows a busy primary button and keeps the dialog open on error with an `Alert` inside.

## Validation
Not applicable.

## Accessibility
This session is mostly accessibility. Follow the WAI-ARIA dialog, menu button and tooltip patterns. Only one modal at a time.

## Tests
- `Modal`: focus moves in, Tab cycles inside, Escape closes, focus returns to the opener, background is inert.
- `Drawer`: same as `Modal`.
- Toast: appears with `role="status"`, disappears after 2.6 seconds (fake timers), stays while focused.
- `Menu`: arrow keys, Escape, focus return.
- `Tooltip`: shows on focus, linked by `aria-describedby`.

## Out of scope
- The chat popup (C03a), which is not a modal.
- Source panel content (C01).

## Done
- [ ] README §5 checklist
- [ ] Focus handling tested for `Modal`, `Drawer` and `Menu`
