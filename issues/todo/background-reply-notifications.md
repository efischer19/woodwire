# Notify when a reply arrives while the tab is hidden

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: [split-app-js-into-es-modules](split-app-js-into-es-modules.md)

## Why

Replies are asynchronous and can take tens of seconds or minutes (especially voice replies), so users frequently switch tabs after sending. Today the PWA stops polling completely when `document.hidden` is true, so users have no signal when a reply lands in the background.

## Done when

- Connection settings include an opt-in "Notify me when replies arrive" checkbox (off by default, stored in `localStorage`), hidden when `Notification` or service workers are unsupported.
- Enabling it calls `Notification.requestPermission()`; on denial, the checkbox reverts and a flash message explains why.
- When enabled and granted, hidden tabs continue polling at a slower interval (e.g. `HIDDEN_POLL_INTERVAL_MS = 30000`) while pending conversations exist, and stop once none remain; when disabled, existing stop-while-hidden behavior is unchanged.
- When `pollConversation()` appends a reply while `document.hidden` is true, it shows a notification via `registration.showNotification()` with the conversation name; with E2EE enabled, the body stays generic (`"New reply in <conversation>"`) unless previews are opted into.
- Clicking the notification focuses or opens Woodwire and switches to that conversation via `notificationclick` in `src/sw.js`.
- No notification fires when the tab is visible, and `src/README.md` notes browser background timer throttling.

## Notes

- Suggested priority: `later`.
- Out of scope: real Web Push (would require a push service and a new ADR).
- Touches `ADR-005` (`meta/adr/ADR-005-edge_polling_mitigation.md`); keep hidden polling slow and stop when no replies are pending.
- Migrated from draft `meta/plans/epic-pwa-polish/05-background-reply-notifications.md`.
