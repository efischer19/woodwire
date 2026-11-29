# Add hold-to-talk voice messages and allow attachment-only sends

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

Sending a voice memo currently requires opening the attachment drawer, recording, stopping, attaching, typing dummy text, and pressing Send. Both the PWA composer submit handler and the Worker's `/api/message` validator reject empty `text` even when an audio attachment is present, even though the bot already supports attachment-only messages.

## Done when

- A mic button appears in `.composer-primary-actions` when `supportsVoiceMemoRecording()` is true.
- Press-and-hold (Pointer Events with `setPointerCapture`, `touch-action: none`, `user-select: none`) records while held and stops/uploads/sends on release; dragging off the button cancels with a visible hint; recordings under ~0.5 s are discarded as accidental taps.
- Keyboard users can toggle record -> stop-and-send with Space/Enter.
- Visible elapsed-time recording indicator and `#voice-memo-status` live region announcements work, `MAX_VOICE_MEMO_DURATION_MS` still auto-sends, and mic permission denial reuses `handleVoiceMemoPermissionError()`.
- The memo uploads through the existing encrypted upload path before sending, and the existing drawer record/preview/attach flow keeps working.
- The PWA allows sending with empty text when at least one attachment is present (removing `required` from the textarea and validating in the submit handler).
- `worker/index.js` accepts an empty or missing `text` field when `attachments` is non-empty, with Worker unit tests in `worker/index.test.js` covering both allowed attachment-only payloads and still-rejected empty payloads.

## Notes

- Suggested priority: `next` (after `split-app-js-into-es-modules`, as this unblocks true voice-only messaging).
- Under schema v2, agree cleanly across PWA, Worker, and bot on omitting `text` vs encrypting empty text (`bot/main.py` `read_message_text(payload, required=False)` already handles missing `text`).
- Migrated from draft `meta/plans/epic-voice-ux/01-hold-to-talk.md`.
