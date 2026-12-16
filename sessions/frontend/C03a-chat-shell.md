# C03a Chat shell

**Branch:** `feature/fe-c03a-chat-shell` · **Depends on:** F05 · **Status:** see [README](README.md) §2

## Goal
A chat on every signed-in screen where the engineer can ask about what is on that screen. Free chat **only answers; it never changes data.** Commands (C03b, C03c) are the only way the chat changes anything.

## Design
- `project/C03-ChatAndRules.dc.html` (C03 to C06 board, chat section: Minimized and Open).
- In use on every signed-in screen (S02 to S17). Open popup: `Review-ChatSlash.dc.html` (S06.11 Chat slash menu). Context line with a flag: `Review-FixChat.dc.html` (S06.4 Fix opens the chat with the flag context).

## Route
None. Mounted once in the F04 layout slot, so it is on every route except `/login`.

## Build
1. `src/components/Chat/ChatLauncher`: fixed button at the bottom right, text "Chat", `aria-label="Open chat"`, badge "{n} new" counting agent messages not yet seen. It moves left of the C01 drawer when the drawer is open (S08) and is hidden while a modal dialog is open (F03 exposes this state). It is also hidden while the S08 "Edit with AI" panel is open (S08.8 `Output-ProposalEdit`); the screen sets this through the chat context.
2. `src/components/Chat/ChatPanel`: popup about 400 × 600, `aria-label="Chat"`. **Not a modal**: the page stays usable.
   - Header "Chat", context line from the screen, "Minimize" (`aria-label="Minimize chat"`). Context line patterns in the design: RFP review "{RFP name} ({RFP id}) · development {development}, plot {plot}", plus " · fixing: {flag title}" while a flag is being fixed (C03b); other RFP screens "{RFP name} ({RFP id}): {stage}" (for example "uploaded", "processing", "output", "closed"); workspace "RFP workspace: all RFPs"; admin "Admin" or "Admin: {screen}" (for example "Admin: Rules").
   - Message list, newest at the bottom, with `aria-live="polite"`; each message shows who wrote it (you or TrafQuest).
   - Input labelled "Ask about this screen, or type / for commands", placeholder "Message", "Send" button. Enter sends; Shift+Enter adds a line.
3. `ChatContext` provider and `useChatContext(context)` hook. Each screen registers what the chat needs: `label` (the context line), `rfpId` (if any), the values with sources on screen (for /source), the correctable fields (for /correct), the default teach stage (C03c) and `hidden`. The provider also exposes `open()` so a screen can open the chat (C03b uses it for Fix). C03b and C03c read this.
4. **Message text is plain text.** Never render model output as HTML or Markdown-to-HTML. Links and buttons inside replies come as structured actions from the API, not parsed from text.
5. Threads (Q3 decided: design and FRD FR-CL-01 agree, "One thread per RFP plus one general thread"): RFP screens load that RFP's thread; every other screen loads the general thread. Clarifying questions from the run (E15) arrive in the RFP thread and count as unread.

## API (proposed)
| Method | Path | Use |
|---|---|---|
| GET | `/chat/threads?rfpId={id}` (or no `rfpId` for the general thread) | `{ threadId, unreadCount }` |
| GET | `/chat/threads/{threadId}/messages` | Messages, oldest first, paged |
| POST | `/chat/threads/{threadId}/messages` | `{ text, context }` → the reply message |
| POST | `/chat/threads/{threadId}/read` | Clears the unread count |

**Backend contract (backend README §6):** `context` is only `{ rfpId, screen, flagId? }` (FQ14). Replies carry `actions`, `sources` and `card`. A model failure returns 503 `AI_UNAVAILABLE`. Backend: B17a.

## Mock data
Invented, in the design's shape:
- General thread: one TrafQuest message "Ask me anything about this screen. Type / for commands such as /teach.", unread 0. Canned reply: "Here is what I can see on this screen. I only answer here; to change a value use /correct, and to teach a rule use /teach."
- RFP thread (review): one clarifying question about an assumed value (E15; invented use and figure), then "You can also ask me about any other value on this RFP.", unread 1. Canned reply ends "To change it on this RFP, type /correct."

## States
- Loading messages: skeleton lines in the list.
- Empty thread: "Ask me anything about this screen. Type / for commands such as /teach." (the design's greeting).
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
- Launcher shows "1 new" from the RFP mock, and the badge clears after opening; the general thread shows no badge.
- Context line: review mock shows "… · development …, plot …"; an admin screen shows "Admin: Rules".
- Open, type, Enter sends; Shift+Enter adds a line.
- Send failure keeps the text and offers "Try again".
- Hidden while a modal is open or the screen sets `hidden`; moves left when the drawer is open.
- A reply containing `<b>` shows the characters, not bold text.
- Not rendered on `/login`.

## Out of scope
- Slash commands (C03b), teach mode (C03c), conflict card (C05).
- Streaming replies. Attachments.

## Built (decisions made in the PR)
- Message shape follows backend B17a: `author` is `user` | `trafquest` | `system`; messages are paged `{ items, total, page, pageSize }` and the chat reads the last page (200 at most; no "Show older" yet).
- `503 AI_UNAVAILABLE`: the server keeps the message as failed, so the chat reloads the list and shows that message as "Not sent" with "Try again" (which sends a new message). A network failure marks the local message the same way.
- `context` sent is `{ rfpId, screen, flagId }`. `screen` falls back to the URL path when a screen registers none.
- `useChatContext(context)` registers the context and returns `{ open, minimize }`; `useChat()` gives the same without registering. Files: `src/components/Chat/chatContext.js`, `ChatProvider.jsx`.
- F03 now reports open overlays: `useOverlay(open, onEscape, kind)` with `kind` `'modal'` or `'drawer'`, read by `useOpenOverlays()`. The chat is hidden (not unmounted, so a half-typed message survives) while a modal is open, and the launcher moves left while a drawer is open. The F03 drawer makes the page inert, so the chat cannot be used beside it.
- Launcher name is "Open chat, {n} new" when there are unread messages, so the count is read out.
- Shadow tokens `--shadow-fab` and `--shadow-pop` added from the design.
- Reply `actions` and `sources` are not drawn yet (C03b).

## Done
- [ ] README §5 checklist
- [x] Thread model (Q3, one per RFP plus one general) confirmed with the backend (B17a)
