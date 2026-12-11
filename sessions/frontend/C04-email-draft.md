# C04 Email draft

**Branch:** `feature/fe-c04-email-draft` · **Depends on:** F02, F03 · **Status:** see [README](README.md) §2

## Goal
Show an email the platform drafted so the engineer can edit it and copy it into their own mail client. **The platform never sends email.**

## Design
- `project/C03-ChatAndRules.dc.html` (C03 to C06 board), email draft section.
- In use: S04 step 1 (`NeedsInput.dc.html`), S06 section 9 assumption email (`Review-Flags.dc.html`, S06.6), S08 cover email (`Output-Email.dc.html`, S08.2).

## Route
None.

## Build
`src/components/EmailDraft/`, a controlled component:
- Props: `heading`, `subject`, `body`, `onChange({ subject, body })`, `outOfDate` (boolean), `onRedraft()`, `readOnly`, `copiedMessage`.
- Fields "Subject" (input) and "Body" (textarea, tall), both labelled.
- Button "Copy email": copies `Subject: {subject}` + blank line + body to the clipboard, then shows the toast given by the host (default "Email copied. Send it from your mail client."; S06 uses "Clarification email copied. Send it from your mail client.").
- Out-of-date banner, `role="status"`, when `outOfDate`: "The assumptions changed after you edited this draft. Your edits are kept until you redraft." with a "Redraft" button. Redraft asks for confirmation if the user has edits ("Replace your edits with a new draft?"), then calls `onRedraft`.
- **No Send button, no `mailto:` link.** The design has an unused "Opening your mail client…" message; do not build it.

Saving edits is the host screen's job (it knows the endpoint); C04 only reports changes.

## API and mock data
None in C04. Mock subject "Example Tower (RFP-0000-001): please confirm one assumed value" and a short invented body.

## States
- Clipboard unavailable or refused: `Alert` "Copy failed. Select the text and copy it with your keyboard." and select the body text.
- Redraft running: button busy.

## Validation
None. An empty subject or body is allowed but "Copy email" is disabled when both are empty.

## Accessibility
- Labels on both fields; the banner is `role="status"`.
- After copy, focus stays on the button; the toast announces the result.

## Tests
- Copy writes the expected text (mock `navigator.clipboard.writeText`) and shows the toast.
- Clipboard rejection shows the alert.
- `outOfDate` shows the banner; Redraft with edits asks first.
- No element with the name "Send".

## Out of scope
- Sending email, mail-client handoff, attachments.
- Drafting the text (backend).

## Done
- [ ] README §5 checklist
