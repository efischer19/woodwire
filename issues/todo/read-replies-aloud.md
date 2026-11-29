# Add client-side Read Aloud for text-only assistant replies

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

The bot only generates Piper TTS audio when the user's incoming message contained an audio attachment, leaving replies to typed messages text-only. Adding browser-native Web Speech API playback (`window.speechSynthesis`) gives on-demand spoken replies with zero backend, Worker, or S3 changes and keeps speech synthesis completely on-device.

## Done when

- Assistant messages without `voiceResponse.hasAudio` show a "Read aloud" button when `"speechSynthesis" in window`.
- Clicking it speaks the reply via `SpeechSynthesisUtterance` (splitting long text into sentence-sized utterances to avoid Chrome's ~15 s cutoff); while speaking, the button toggles to "Stop" and cancels playback on click.
- Starting a new read-aloud cancels any utterance already playing (`speechSynthesis.cancel()`).
- Markdown syntax is stripped before speaking, and fenced code blocks are skipped or replaced with `"code block omitted"`.
- Messages that already have a Piper voice reply keep their audio player and do not show the button.
- The button is keyboard-accessible, reflects speaking state via `aria-pressed`, works in light and dark themes, and `src/README.md` notes that speech synthesis runs locally on-device.

## Notes

- Suggested priority: `later`.
- If `message-copy-and-retry` has landed, place the Read Aloud button in the same `.message-actions` container.
- Optional enhancements: a voice picker in Connection settings (populated on `voiceschanged` and persisted in `localStorage`), and honoring the existing "Auto-play AI voice replies" toggle for text-only replies.
- Migrated from draft `meta/plans/epic-voice-ux/02-read-replies-aloud.md`.
