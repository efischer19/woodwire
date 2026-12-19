# Document and template persistent background service setup for the local bot

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why

`bot/README.md` only shows running `python main.py` interactively in a terminal. If the host reboots or the shell closes, the SQS consumer silently stops and messages pile up in the queue without replies.

## Done when

- `bot/README.md` includes a "Running as a Background Service" section covering macOS (`launchd` user LaunchAgent with `KeepAlive` and stdout/stderr log paths) and Linux (`systemd` user service).
- Sanitized example service templates (no hardcoded usernames, paths, or secrets) live in `bot/` or `bot/README.md`, invoking `uv run` with `PYTHONPATH=..` and reading `.env`.
- Troubleshooting covers checking whether the service is running, tailing logs, and restarting cleanly on `SIGTERM`.
- Markdown linting passes cleanly.

## Notes

- Suggested priority: `next` (needed alongside [revive-channel-without-openclaw](revive-channel-without-openclaw.md) so the revived bot survives reboots).
- `bot/main.py` already installs `SIGINT` and `SIGTERM` handlers (`install_signal_handlers`) for graceful shutdown.
