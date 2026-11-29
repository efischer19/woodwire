# Encrypt all PWA attachment uploads, not just audio

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why

The setup screen and `README.md` advertise client-side AES-256-GCM end-to-end encryption, but only `audio/*` uploads are actually encrypted. Images, PDFs, and text attachments are uploaded to S3 in plaintext (`src/scripts/app.js` only sets `encrypted` for `audio/*`, and `bot/main.py` `download_attachments()` only decrypts supported audio types).

## Done when

- All PWA attachment uploads (images, PDFs, text, and audio) use the same AES-256-GCM encryption when E2EE is enabled.
- `bot/main.py` decrypts all encrypted attachments regardless of content type.
- PWA attachment preview and download paths (`hydrateAttachmentLink()`, `getDecryptedAttachmentAudioUrl()`, `decryptBinaryDownload()`, and image previews of sent messages) decrypt non-audio attachments cleanly.
- Backward compatibility is preserved for in-flight unencrypted attachments (within the 48-hour S3 lifecycle window), either via a per-attachment `encrypted` flag in the payload or an explicit schema version check.
- Bot unit tests, Worker tests (if payload shape changes), and PWA status tests cover encrypted non-audio attachments and legacy unencrypted fallback.
- `README.md` and setup copy accurately describe attachment encryption behavior.

## Notes

- Suggested priority: `next` (security promise gap).
- Key locations to inspect:
  - `src/scripts/app.js` (`startAttachmentUpload()` around line 494, `hydrateAttachmentLink()`, `decryptBinaryDownload()`).
  - `bot/main.py` (`download_attachments()` around line 447).
- Migrated from local `.claude/TASKS.md` item 1.
