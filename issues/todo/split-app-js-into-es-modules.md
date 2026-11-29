# Split src/scripts/app.js into native ES modules

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why

`src/scripts/app.js` is ~2,900 lines in a single classic script. Almost every planned PWA polish and voice UX issue edits `app.js`, which makes changes hard to navigate, hard to unit-test in isolation, and prone to merge conflicts when multiple tasks are worked on.

## Done when

- `src/scripts/app.js` is split into cohesive native ES modules (no build step, vanilla JS), such as `storage.js`, `crypto.js`, `polling.js`, `render.js`, `voice.js`, and `conversations.js`, with `app.js` as the thin entry point.
- `src/index.html` loads the entry point with `<script type="module" src="...">`.
- `APP_SHELL_ASSETS` in `src/sw.js` lists every new module file and `APP_SHELL_CACHE` is bumped so existing installs pick up the new assets cleanly.
- Existing `worker/frontend-status.test.js` and `worker/sw.test.js` pass, and new focused Vitest unit tests cover at least the extracted pure helpers (crypto, storage, or polling).
- HTML lint, markdown lint, and Worker/frontend Vitest suites all pass with no behavioral regressions.

## Notes

- Suggested priority: `next` (land this before tackling the PWA polish and voice UX issues that all touch `app.js`).
- Migrated from local `.claude/TASKS.md` item 12.
