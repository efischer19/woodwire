# Send with Enter, newline with Shift+Enter

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

The composer textarea (`#message-input`) has no `keydown` handling, so sending always requires clicking or tapping the Send button instead of using standard chat keyboard ergonomics.

## Done when

- Pressing Enter (without modifiers) in `#message-input` submits the composer form via `form.requestSubmit()` so native validation and the existing `submit` handler both run.
- `Shift+Enter` inserts a newline.
- Enter does nothing special during IME composition (`event.isComposing` or `event.keyCode === 229`).
- On touch devices without a hardware keyboard (`window.matchMedia("(pointer: coarse)").matches`), Enter keeps inserting a newline and Send remains a tap.
- Composer hint text or placeholder mentions the shortcut on devices where it applies.
- Existing button-based send flow has no regressions and frontend tests pass.

## Notes

- Suggested priority: `later` (quick win once `split-app-js-into-es-modules` lands).
- Migrated from draft `meta/plans/epic-pwa-polish/02-enter-to-send.md`.
