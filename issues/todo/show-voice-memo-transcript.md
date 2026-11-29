# Show the voice memo transcript on the user's message bubble

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

When the bot transcribes a user's voice memo with `faster-whisper`, the transcript is merged into the AI prompt by `combine_message_text()` in `bot/main.py` and discarded. If the assistant replies strangely, the user has no way to see whether speech-to-text misheard them.

## Done when

- When `transcribe_audio_attachments()` returns a transcript, `bot/main.py` writes it to S3 beside the reply as `outbox/{conversationId}/{timestamp}-response.input.txt`, encrypted with `encrypt_payload_bytes()` whenever schema v2 E2EE is enabled.
- `worker/index.js` (`describeResponseFiles()` / `describeResponseFile()`) recognizes `.input.txt` as a separate `inputTranscript` kind (not mistaken for the `.md` reply or treated as completion on its own) and returns a presigned `inputTranscriptUrl` (or `null` when absent).
- The PWA fetches and decrypts `inputTranscriptUrl` in `appendAssistantReply()`, attaches it to the originating user message (matched by `localId` / `responseFor`), renders a muted `"Heard: ..."` line under the voice memo attachment, and persists it in `localStorage`.
- Backward compatibility holds when older bots do not write `.input.txt`.
- Bot unit tests cover writing and encrypting `.input.txt`, and Worker tests cover grouping `.input.txt` with its response and the `null` case.

## Notes

- Suggested priority: `later`.
- `describeResponseFile()` matches extensions with `endsWith`: check `.input.txt` before generic extensions so the extracted `responseId` matches `.md` / `.mp3` siblings.
- Migrated from draft `meta/plans/epic-voice-ux/03-show-voice-memo-transcript.md`.
