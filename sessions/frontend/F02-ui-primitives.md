# F02 UI primitives

**Branch:** `feature/fe-f02-ui-primitives` · **Depends on:** F01 · **Status:** see [README](README.md) §2

## Goal
Build the small parts every screen reuses, once, accessibly, so screen sessions only compose them.

## Design
The shared classes in any screen file, for example `project/Main.dc.html` and `project/Workspace.dc.html`. Examples of use:
- Tabs: intake tabs in `Workspace.dc.html`, output tabs in `Output.dc.html`, rule tabs in `AdminRules.dc.html`.
- Step list: `Progress.dc.html`, `Generating.dc.html`, `AdminOnboard.dc.html`.
- Drop zone: `Workspace.dc.html`, `NeedsInput.dc.html`, `AdminOnboard.dc.html`, `AdminTemplates.dc.html`.

## Route
None. Optional: a dev-only `/dev/ui` page that shows every primitive. It must not be in the production build.

## Build
In `src/components/<Name>/` (component, test, and CSS module or plain CSS file):

| Component | Notes |
|---|---|
| `Button` | Variants `primary` and `default`; sizes `default` (44px) and `sm` (36px); `disabled`; renders a router `Link` when given `to`. Loading prop shows a busy label and sets `aria-busy`. |
| `Pill` / `PillGroup` | Toggle pills (`aria-pressed`) and single-choice pills (radio group pattern). Used for filters, field pickers, stage types. |
| `Badge` | Tones `warn`, `bad`, `ok`, `info`, `neutral`. Text only, never colour alone. |
| `Card` | Surface with border and 12px radius. |
| `Field` | Label + input, select or textarea; hint text; error text linked by `aria-describedby`; `aria-invalid` on error; `required` shown in the label as the design does: "(required)". |
| `Checkbox` | 20px box, 44px row (`.chk`). |
| `Alert` | Tones `bad`, `warn`, `ok`, `info`. `role="alert"` for errors; `role="status"` for the rest. |
| `Note` | Muted info box. |
| `DataTable` | Wrapper with horizontal scroll (`.tbox`): the scroll region gets `tabIndex=0`, `role="region"` and a label. Uses real `<table>`, `<th scope>`. Includes an empty-row slot and a loading slot. |
| `Tabs` | ARIA tabs: arrow keys move between tabs, `aria-selected`, panels labelled by their tab. |
| `StepList` | Numbered steps (`.num`) with a status badge each (Done / Running / Waiting / Failed). |
| `DropZone` | File drop area **and** a "Choose files" button (keyboard users cannot drag). Props: accepted types, max size, multiple. Shows chosen files as removable chips. It only selects files; uploading is done by the screen. |
| `Spinner`, `Skeleton` | Loading indicators; spinner has a text label for screen readers. |
| `EmptyState` | Title, text and optional action. |
| `ErrorState` | Shows `ApiError.message`, "Reference: {requestId}" when present, and a "Try again" button. |

## API and mock data
None.

## States
`DataTable`, `EmptyState`, `ErrorState`, `Skeleton` are the building blocks for loading, empty and error states in every later session.

## Validation
`Field` shows the error text it is given. It does not decide rules. `DropZone` rejects wrong types and oversized files with a clear message and lists the accepted types.

## Accessibility
- Every control has a 44px target (36px for `sm`, used only beside other controls of the same size, as in the design).
- `Tabs` follows the WAI-ARIA tabs pattern; `PillGroup` single-choice follows the radio-group pattern.
- Disabled buttons that block an action get a visible reason next to them (screens supply the text).

## Tests
One test file per component, by role and label: keyboard on `Tabs` and `PillGroup`; `Field` error wiring (`aria-invalid`, `aria-describedby`); `DropZone` keyboard file pick and rejection message; `Button` as link; `ErrorState` shows the request ID.

## Out of scope
- Modal, drawer, toast, menu, tooltip (F03).
- Layout and navigation (F04).
- Any new UI dependency (no component library).

## Done
- [ ] README §5 checklist
- [ ] Every component has a test
