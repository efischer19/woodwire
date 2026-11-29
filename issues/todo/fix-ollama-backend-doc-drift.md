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
- Recommendation: remove the unused `ollama` doc claims unless there is an active need for Ollama (Woodwire targets OpenClaw / OpenResponses-compatible endpoints; see `bot/ai_backend.py:170-184`). Confirm with the maintainer before deleting vs implementing.
