# Add /print command to print the current Markdown list

Opened: 2026-12-19
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [local-markdown-list-backend](local-markdown-list-backend.md)

## Why

Once multiple users can append items to a shared local Markdown grocery list through Woodwire, the payoff for heading to the store is requesting a hard copy directly from the conversation with `/print`.

## Done when

- Sending `/print` in a list conversation reads the conversation's local `.md` list, formats a clean printable version (title/date header and readable checklist items, skipping empty lists with a helpful reply), and submits it via a configurable local print command (for example, `WOODWIRE_PRINT_COMMAND` or CUPS `lp` with optional `WOODWIRE_PRINTER_NAME`).
- Printing runs via `subprocess.run(..., shell=False)` with explicit arguments and a bounded timeout—never interpolating user text into a shell command.
- `/print` leaves the local `.md` list intact by default (so users clear it intentionally with `/clear` after shopping), and replies with a clear confirmation (such as item count and print job status) or an actionable error message if printing is unconfigured or fails.
- Unit tests in `bot/tests/` verify formatting, empty-list handling, command invocation with a faked print runner, timeout/non-zero exit handling, and disabled-by-default behavior when no printer command is configured.
- `bot/README.md` documents how to configure local printing (e.g. CUPS `lp` / AirPrint queue) without host-specific names or IP addresses.

## Notes

- Suggested priority: `next` (completes the first shared grocery list milestone).
- Start with formatted plain text (UTF-8 checklist with date header) or optional lightweight PDF generation via stdlib/system tools so no heavy Python dependencies are required.
- Wiring up the host printer queue itself is a one-time local setup step (`Who: you`) documented in `bot/README.md`.
