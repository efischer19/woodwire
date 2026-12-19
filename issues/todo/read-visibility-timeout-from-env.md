# Read VISIBILITY_TIMEOUT_SECONDS from the environment in bot/main.py

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why

`bot/main.py` hardcodes `VISIBILITY_TIMEOUT_SECONDS = 120` as a module constant and never reads `VISIBILITY_TIMEOUT_SECONDS` from the environment or `.env`. When `OPENCLAW_TIMEOUT_SECONDS` is set higher (for example `300` seconds for slow local model reloads or reasoning turns), SQS can release and redeliver an in-flight message before the backend responds, producing duplicate replies or wasted inference.

## Done when

- `BotConfig` (or `WoodwireBot`) reads `VISIBILITY_TIMEOUT_SECONDS` from the environment with a default of `120` and validates it as a positive integer within SQS bounds (`1`–`43200`).
- `handle_message()` passes the configured visibility timeout to `change_message_visibility()`.
- `bot/README.md` documents `VISIBILITY_TIMEOUT_SECONDS` in the Optional Variables table, noting that it should be at least as large as `OPENCLAW_TIMEOUT_SECONDS`.
- Unit tests in `bot/tests/test_main.py` cover the default, valid custom env value, and invalid values (non-integer, `<= 0`, `> 43200`).
- Existing bot unit tests pass (`cd bot && PYTHONPATH=.. uv run -- python -m unittest discover -s tests -v`).

## Notes

- Suggested priority: `later` (mainly matters for slow LLM/OpenClaw turns; fast local handlers like [local-markdown-list-backend](local-markdown-list-backend.md) complete well within the 120-second default).
- Touches `ADR-004` (`meta/adr/ADR-004-sqs_visibility_timeout_before_deletion.md`), which specifies a 120-second default visibility timeout; keep `120` as the default so ADR-004 still holds.
- Check `bot/main.py` around line 68 and line 238.
