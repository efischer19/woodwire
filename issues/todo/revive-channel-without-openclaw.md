# Revive the end-to-end channel without requiring OpenClaw

Opened: 2026-12-19
Priority: later
Status: todo
Who: either
Size: hands

## Why

Woodwire has been idle and is not currently working end-to-end, while the bot and documentation still treat OpenClaw as the default required backend. Getting the transport channel itself (PWA -> Cloudflare Access/Worker -> AWS SQS/S3 -> local bot -> PWA) healthy again with a zero-dependency backend (`mock` or a built-in local handler) unblocks building useful local workflows on top without tying the project to OpenClaw.

## Done when

- A test message sent from the deployed PWA passes through Cloudflare Access, the Cloudflare Worker, AWS SQS, the local Python bot running with `AI_BACKEND=mock` (no OpenClaw running), and returns an encrypted reply via S3 outbox to the PWA.
- Any broken configuration, expired credentials/sessions, or drift found during revival is fixed or filed as a focused follow-up issue.
- `bot/ai_backend.py` and `README.md` / `bot/README.md` / `QUICK_START.md` no longer assume OpenClaw is required to run Woodwire (OpenClaw remains an optional backend alongside built-in local backends and `mock`).
- Bot unit tests, Worker tests, and markdown linting pass.

## Notes

- Suggested priority: `now` (first step whenever work on Woodwire resumes).
- Pairs with [bot-background-service-setup](bot-background-service-setup.md) so the revived local bot survives reboots.
- Check both unencrypted (schema v1) and E2EE (schema v2) paths during smoke testing so existing clients do not silently fail.
