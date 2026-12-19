# Support multiple users across Cloudflare Access, Worker, PWA, and bot

Opened: 2026-12-19
Priority: later
Status: todo
Who: either
Size: frontier

## Why

Woodwire was originally built around a single-user assumption across every layer: Cloudflare Access is configured for one user, the Worker checks a single shared `X-Woodwire-Auth` passphrase and ignores Access identity, rate limits are keyed by IP, the PWA stores one shared passphrase and E2EE key in `localStorage`, and the bot has no concept of who sent a message. Supporting a second household user (for example, two people collaborating on a shared grocery list) requires removing that single-user assumption without breaking shared conversations.

## Done when

- Cloudflare Zero Trust / Access policy setup is documented (and updated for the live deployment as a human step) so multiple authorized users can sign in to the PWA and Worker.
- An explicit architecture decision (Proposed ADR in `meta/adr/`) defines how multi-user identity and E2EE keys work for **both** private conversations and **shared conversations** (so per-user isolation does not prevent two users from collaborating in the same conversation).
- The Cloudflare Worker verifies the authenticated Access identity (or maps requests to a user identity) and applies rate limiting per user rather than assuming a single user.
- The bot receives a verified sender identity on inbound messages and handles multi-user payloads cleanly in unit tests.
- Worker tests, bot tests, and docs (`worker/README.md`, `QUICK_START.md`) reflect multi-user setup without exposing personal emails, hosts, or account IDs.

## Notes

- Suggested priority: `next` (needed for clean multi-user support across Cloudflare and the app).
- Short-term unblock for a first two-user shared list prototype: adding a second allowed email in Cloudflare Access while sharing the existing passphrase and E2EE key works immediately with [shared-conversation-sync](shared-conversation-sync.md); full per-user identity and key separation can follow here as long as shared conversations remain a first-class requirement.
- Audit all single-user assumptions during design: Cloudflare Access policy, Worker auth/rate-limiting/cache keys, S3 prefix layout, E2EE key management in the PWA, and bot backend dispatch.
