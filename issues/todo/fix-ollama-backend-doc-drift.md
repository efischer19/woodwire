# Reconcile Ollama backend documentation with bot/ai_backend.py

Opened: 2026-11-29
Priority: later
Status: todo
Who: either
Size: local

## Why

`README.md` and `bot/README.md` advertise `AI_BACKEND=ollama` (with `OLLAMA_URL` and `OLLAMA_MODEL`), but `build_ai_backend()` in `bot/ai_backend.py` only supports `openclaw` and `mock` and raises `ValueError` for `ollama`. Anyone following the docs to run Woodwire with Ollama hits an immediate startup failure.

## Done when

- Either `OllamaBackend` is implemented in `bot/ai_backend.py` with unit tests in `bot/tests/test_ai_backend.py`, or the unsupported `ollama` references are removed from `README.md`, `bot/README.md`, and `QUICK_START.md`.
- Bot unit tests and markdown lint pass.

## Notes

- Suggested priority: `later`.
- Recommendation: remove the unused `ollama` doc claims and frame OpenClaw as an optional backend rather than a requirement (see [revive-channel-without-openclaw](revive-channel-without-openclaw.md) and [local-markdown-list-backend](local-markdown-list-backend.md)). Keep `README.md`, `bot/README.md`, and `QUICK_START.md` aligned with the backends actually implemented in `bot/ai_backend.py`.
