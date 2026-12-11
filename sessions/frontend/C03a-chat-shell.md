# C03a Chat shell

**Branch:** `feature/fe-c03a-chat-shell` · **Depends on:** F05 · **Status:** see [README](README.md) §2

## Goal
A chat on every signed-in screen where the engineer can ask about what is on that screen. Free chat **only answers; it never changes data.** Commands (C03b, C03c) are the only way the chat changes anything.

## Design
- `project/C03-ChatAndRules.dc.html` (chat section).
- In use on every signed-in screen; see `Review-ChatSlash.dc.html` (S06.11) for the open popup.

## Route
None. Mounted once in the F04 layout slot, so it is on every route except `/login`.

## Build
1. `src/components/Chat/ChatLauncher`: fixed button at the bottom right, text "Chat", `aria-label="Open chat"`, badge "{n} new" for unread replies. It moves left when a drawer is open and is hidden while a modal is open (F03 exposes this state).
2. `src/components/Chat/ChatPanel`: popup about 400 × 600, `aria-label="Chat"`. **Not a modal**: the page stays usable.
   - Header "Chat", context line from the screen (for example "Example Tower (RFP-0000-001), section 4"), "Minimize" (`aria-label="Minimize chat"`).
   - Message list with `aria-live="polite"`; each message shows who wrote it (you or TrafQuest).
   - Input labelled "Ask about this screen, or type / for commands", placeholder "Message", "Send" button. Enter sends; Shift+Enter adds a line.
3. `ChatContext` provider and `useChatContext(context)` hook. Each screen registers what the chat needs: `label`, `rfpId` (if any), `section` (if any), the values with sources on screen (for /source), the correctable fields (for /correct). C03b and C03c read this.
4. **Message text is plain text.** Never render model output as HTML or Markdown-to-HTML. Links and buttons inside replies come as structured actions from the API, not parsed from text.
5. Threads (Q3 is open): the panel loads whatever thread the API returns for the context. Until Q3 is answered, use the FRD model: one thread per RFP on RFP screens, one general thread elsewhere. The UI is the same either way.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/chat/threads?rfpId={id}` (or no `rfpId` for the general thread) | `{ threadId, unreadCount }` |
| GET | `/chat/threads/{threadId}/messages` | Messages, oldest first, paged |
| POST | `/chat/threads/{threadId}/messages` | `{ text, context }` → the reply message |
| POST | `/chat/threads/{threadId}/read` | Clears the unread count |

## Mock data
One TrafQuest message about the current screen and one canned reply, invented. **Do not copy the design's first message about a "beach club"**: it belongs to a different RFP than the screen it appears on.

## States
- Loading messages: skeleton lines in the list.
- Empty thread: "Ask about this screen, or type / for commands."
- Send running: the user's message shows at once with "Sending…"; the reply shows a typing indicator with the text "TrafQuest is replying" for screen readers.
- Send error: the message is marked "Not sent" with "Try again"; the text is kept.
- Thread load error: `ErrorState` inside the panel.

## Validation
Empty or whitespace-only messages are not sent. Limit 4,000 characters, with a counter near the limit.

## Accessibility
- Opening moves focus to the input; Minimize returns focus to the launcher.
- Escape minimizes the panel (the design has no keyboard handling; this is ours).
- New replies are announced through the live region, not by moving focus.
- The launcher does not cover page content at 200% zoom (leave bottom padding in `main`).

## Tests
- Launcher shows "1 new" from the mock, and the badge clears after opening.
- Open, type, Enter sends; Shift+Enter adds a line.
- Send failure keeps the text and offers "Try again".
- Hidden while a modal is open; moves when a drawer is open.
- A reply containing `<b>` shows the characters, not bold text.
- Not rendered on `/login`.

## Out of scope
- Slash commands (C03b), teach mode (C03c), conflict card (C05).
- Streaming replies. Attachments.

## Done
- [ ] README §5 checklist
- [ ] Q3 answer (or the FRD default) written into this file
