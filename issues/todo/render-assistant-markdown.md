# Render assistant replies as sanitized Markdown

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

The bot writes replies as `text/markdown`, and LLM output regularly contains headings, lists, links, emphasis, and code blocks. Today `appendMessage()` sets `textContent` on a single `<p>`, so all Markdown renders as raw syntax characters.

## Done when

- Assistant messages (`variant: "assistant"`) render Markdown: paragraphs, headings, ordered/unordered lists, inline code, fenced code blocks, links, bold/italic, and blockquotes.
- User messages keep rendering as plain text via `textContent`.
- Rendered HTML is sanitized: no `<script>`, inline event handlers, `javascript:` URLs, `<iframe>`, `<style>`, or raw HTML passthrough from model output.
- Links open in a new tab with `rel="noopener noreferrer"`.
- Fenced code blocks use monospace styling and scroll horizontally rather than overflowing the message bubble in both light and dark themes.
- Any vendored third-party library lives under `src/` (no CDN, no build step) and is added to `APP_SHELL_ASSETS` in `src/sw.js` with `APP_SHELL_CACHE` bumped.
- Stored history in `localStorage` keeps raw Markdown text; rendering happens at display time.
- Tests verify that `<img src=x onerror=alert(1)>` and `[x](javascript:alert(1))` render inert.

## Notes

- Suggested priority: `later` (high priority within the PWA polish group once `split-app-js-into-es-modules` lands; pairs especially well with [local-markdown-list-backend](local-markdown-list-backend.md) for displaying checklists cleanly).
- Prefer a small DOM-node-building renderer (no HTML strings) if it stays under ~200 lines; otherwise vendor ESM builds of `marked` + `DOMPurify` under `src/scripts/vendor/` with their licenses.
- Migrated from draft `meta/plans/epic-pwa-polish/01-render-assistant-markdown.md`.
