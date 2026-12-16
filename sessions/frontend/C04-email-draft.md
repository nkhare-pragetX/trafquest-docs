# C04 Email draft

**Branch:** `feature/fe-c04-email-draft` · **Depends on:** F02, F03 · **Status:** see [README](README.md) §2

## Goal
Show an email the platform drafted so the engineer can edit it and copy it into their own mail client. **The platform never sends email.**

## Design
- `project/C03-ChatAndRules.dc.html` (C03 to C06 board), C04 email draft section ("Drafted from the matching template in S14, editable.").
- In use: S06 client assumption email under the flags, heading "Clarification email, drafted from the clarification email template" (`Review.dc.html`; out-of-date banner in `Review-Flags.dc.html`, S06.6 Flags and client assumption email).
- S08.2 Cover email preview (`Output-Email.dc.html`) shows Subject and Body as read-only text with "Download cover email" and no copy button; if S08 reuses C04 there, it uses `readOnly`.

## Route
None.

## Build
`src/components/EmailDraft/`, a controlled component:
- Props: `heading`, `subject`, `body`, `onChange({ subject, body })`, `outOfDate` (boolean), `onRedraft()`, `readOnly`, `copiedMessage`.
- Fields "Subject" (input) and "Body" (textarea, tall), both labelled.
- Button "Copy email": copies `Subject: {subject}` + blank line + body to the clipboard, then shows the toast given by the host (default "Email copied. Send it from your mail client."; S06 uses "Clarification email copied. Send it from your mail client.").
- Out-of-date banner, `role="status"`, when `outOfDate`: "The assumptions changed after you edited this draft. Your edits are kept until you redraft." with a "Redraft" button. Redraft asks for confirmation if the user has edits ("Replace your edits with a new draft?"; ours, not in the design), then calls `onRedraft`. S06 toast after redraft: "Redrafted from the current assumptions."
- **No Send button, no `mailto:` link.** The design has an unused "Opening your mail client…" message; do not build it.

Saving edits is the host screen's job (it knows the endpoint); C04 only reports changes.

## API and mock data
None in C04. Mock subject "Example Tower (RFP-0000-001): please confirm one assumed value" and an invented body in the design's shape: "Dear client,", one paragraph saying one value was not stated so it was assumed, a numbered list of assumed values with the reason ("1. {value}: {figure}. Assumed at … ({step} ratio), because …") and any missing values (one email per RFP revision names every missing value and assumption; FRD 1.1, BQ22), a request to confirm or send the correct figure, the note that without a reply the study uses the assumption and the proposal states it in the fee basis, and "Kind regards," with the user's email.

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

## Built (decisions made in the PR)
- Redraft is shown only in the out-of-date banner. The C04 board also draws a standalone Redraft button; this session's banner rule wins.
- "Has edits" means the user typed in this draft since it was last drafted (tracked inside C04, reset after a redraft).
- A failed redraft shows an `Alert` with the error message and reference.
- `readOnly` hides Copy email and the banner (S08.2 has no copy button).
- Props add `redraftedMessage` (default "Redrafted from the current assumptions.") for the toast after a redraft.

## Done
- [ ] README §5 checklist
