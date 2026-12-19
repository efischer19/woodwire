# Add a local Markdown-backed list backend (no OpenClaw required)

Opened: 2026-12-19
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [revive-channel-without-openclaw](revive-channel-without-openclaw.md)

## Why

Woodwire currently delegates all message handling to an external LLM backend (OpenClaw) or a stateless `mock` echo, and S3 outbox replies expire after 48 hours. For a shared grocery list conversation, durable state should live outside ephemeral chat history in a plain local `.md` file on the bot host, with no OpenClaw or LLM required.

## Done when

- `bot/` includes a built-in local Markdown list backend (or conversation router) configurable via environment variables (for example, a data directory path such as `WOODWIRE_LISTS_DIR` and backend/routing configuration) that requires no OpenClaw or external model server.
- Each list conversation persists its state to a plain local Markdown file on disk (outside the repo, e.g. `<WOODWIRE_LISTS_DIR>/<conversation_id>.md`) using atomic writes so restarts and S3's 48-hour lifecycle never lose items.
- Plain inbound messages append one or more items (supporting newline- or comma-separated entries, trimming whitespace, and ignoring blank lines) to the local `.md` file and reply with the full updated Markdown list.
- Basic slash commands work deterministically without an LLM: `/list` (return current list without modifying it), `/remove <item or index>`, `/clear`, and `/help` (with a clean dispatch hook for `/print`).
- Unit tests in `bot/tests/` cover creating, appending, deduplicating/normalizing, removing, clearing, atomic persistence across restarts, and path-traversal safety for `conversation_id`.
- `bot/README.md` documents the backend configuration, `.md` file format, and commands.

## Notes

- Suggested priority: `now` (core feature once the channel is revived).
- Keep the on-disk `.md` file human-readable and editable directly on the bot host (for example, a heading plus standard Markdown checklist items `- [ ] ...`).
- Returning the entire current list on every append ensures any client immediately sees the canonical state even if another user added items earlier.
- Pairs well with [render-assistant-markdown](render-assistant-markdown.md) in the PWA, though plain text remains readable without it.
