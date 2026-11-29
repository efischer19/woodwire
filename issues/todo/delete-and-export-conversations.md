# Delete and export saved conversations in the PWA

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

The "Saved conversations" sidebar only supports creating, selecting, and renaming conversations. Browser history in `localStorage` grows unbounded with no way to delete old threads or back them up.

## Done when

- Each conversation in `#conversation-list` has a Delete control with confirmation (`window.confirm()` is fine to start) that removes the conversation from `STORAGE_KEYS.conversations`, `STORAGE_KEYS.history`, `STORAGE_KEYS.queue`, and `STORAGE_KEYS.pendingConversations`.
- Deleting the active conversation switches to the most recent remaining conversation, or to a fresh empty state if none remain.
- Deletion is local-only (no Worker or S3 calls; S3 48-hour lifecycle already expires server-side objects).
- An Export action downloads the selected conversation as Markdown (`.md`) with author, timestamp, text, and attachment filenames (not attachment contents).
- An "Export all" action downloads every conversation as a single JSON file formatted cleanly for a future import feature (import itself is out of scope).
- Exports include decrypted text as shown in the UI and never include the passphrase or E2EE key.
- New controls are keyboard-accessible with descriptive `aria-label`s (for example `"Delete conversation: <name>"`), and Blob object URLs are revoked after download.

## Notes

- Suggested priority: `later`.
- Migrated from draft `meta/plans/epic-pwa-polish/04-delete-and-export-conversations.md`.
