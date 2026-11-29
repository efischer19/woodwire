# Add Copy and Retry actions to chat messages

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

Assistant replies cannot be copied in one click, and user messages that hit the 5-minute `POLL_TIMEOUT_MS` or fail with a non-retryable Worker error currently require manual retyping to resend.

## Done when

- Assistant messages include a Copy `<button type="button">` that copies the raw reply text (Markdown source) via `navigator.clipboard.writeText()`, briefly changes to "Copied", announces through `announce()`, and handles clipboard rejection with a flash message.
- User messages in an error state (`isError = true` in `updateMessageStatus()`) show a Retry `<button type="button">` that creates a new local message with the same text and `conversationId` and sends it through `sendMessage()` (including offline queueing).
- Retry does not resend attachments; if the original message had attachments, the label or tooltip indicates text-only retry.
- Buttons are keyboard-reachable, visible on focus (not hover-only, so touch works), rendered on messages restored from `localStorage`, and styled cleanly in both light and dark themes.
- Event delegation is used on `#message-history` keyed by `data-action` and `data-local-id`.

## Notes

- Suggested priority: `later`.
- `updateMessageStatus()` changes message status in place, so it must show or hide the Retry button when a message enters or leaves an error state.
- Migrated from draft `meta/plans/epic-pwa-polish/03-message-copy-and-retry.md`.
