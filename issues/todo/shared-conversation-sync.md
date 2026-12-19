# Share a conversation and its latest state across multiple users/devices

Opened: 2026-12-19
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [revive-channel-without-openclaw](revive-channel-without-openclaw.md)

## Why

Today, every conversation in the PWA gets a random client-generated UUID stored only in that browser's `localStorage`, and the PWA only polls `/api/status/{conversationId}` when *that* browser sent a message. Two users on different devices have no way to open the same shared conversation (such as a shared grocery list) or see updates added by the other user. In addition, the Worker lists at most 25 S3 keys under `outbox/{conversationId}/`, which can hide newer responses once a long-running shared conversation accumulates more than 25 replies within S3's 48-hour lifecycle window.

## Done when

- The PWA allows creating or joining a conversation with an explicit conversation ID (and/or opening one via a shareable URL parameter or hash) validated against the Worker's `[A-Za-z0-9_-]{1,128}` rule, alongside normal new conversations.
- Opening, focusing, or manually refreshing a shared conversation fetches the latest response from `/api/status/{conversationId}` and `/api/response/{conversationId}` (updating the thread if `latestResponseId` is newer than the last seen response), even when another device sent the triggering message.
- When the S3 outbox for a shared conversation has expired (>48 hours idle), the UI degrades gracefully and still lets either user send a message or `/list` to pull the bot's canonical local state.
- `worker/index.js` reliably locates the latest response under `outbox/{conversationId}/` even when more than 25 objects exist in the prefix (via pagination, `StartAfter`, or bot-side latest-state handling), covered by unit tests in `worker/index.test.js`.
- Frontend/Worker tests, HTML lint, and markdown lint pass with no regressions for single-device conversations.

## Notes

- Suggested priority: `now` (core feature alongside [local-markdown-list-backend](local-markdown-list-backend.md) when reviving Woodwire).
- `worker/index.js` already accepts human-readable IDs (`isValidConversationId` allows `[A-Za-z0-9_-]{1,128}`), so a shared slug like `grocery-list` works at the Worker today.
- Keep `src/scripts/app.js` changes focused (or build on [split-app-js-into-es-modules](split-app-js-into-es-modules.md) if that lands first).
- Coordinate with [multi-user-access-and-identity](multi-user-access-and-identity.md) so shared conversations remain supported when per-user identity is introduced.
