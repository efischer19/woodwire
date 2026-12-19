# Update v1.1 documentation and Quick Start gaps

Opened: 2026-11-29
Priority: later
Status: todo
Who: either
Size: local

## Why

Before cutting a full v1.1 release, `QUICK_START.md`, `README.md`, `infra/README.md`, and `bot/README.md` have several onboarding gaps that block a fresh setup from succeeding without guesswork: creating the S3 PWA hosting bucket is never documented before it is referenced, the GitHub OIDC provider prerequisite is omitted, Cloudflare Access vs Worker passphrase vs E2EE boundaries are easy to conflate, and troubleshooting/command blocks are duplicated across files.

## Done when

- `infra/README.md` and `QUICK_START.md` Step 1 document creating the S3 PWA hosting bucket (public access / static website hosting or OAC config) before Step 4 references it.
- `infra/README.md` and `QUICK_START.md` document the one-time AWS CLI command to create the GitHub OIDC identity provider (`token.actions.githubusercontent.com`) required by `GitHubOidcProviderArn`, plus any missing CloudFormation parameters.
- `QUICK_START.md` and `worker/README.md` clearly document Cloudflare Zero Trust / Access setup and Cloudflare Worker secrets injection.
- `README.md` under "Encryption & Security" includes a clear comparison table separating the three security boundaries: Cloudflare Zero Trust (Access), Worker passphrase auth (`X-Woodwire-Auth`), and client-side E2EE payloads (`WOODWIRE_E2EE_KEY`).
- Command blocks stay minimal in `QUICK_START.md` with deep-dive parameter tables in `infra/README.md`, and troubleshooting is split cleanly (component deep dives in `bot/README.md` / `infra/README.md`; end-to-end connection failures in `QUICK_START.md`).
- `README.md`, `QUICK_START.md`, and `bot/README.md` frame OpenClaw as an optional backend rather than a requirement, documenting zero-dependency local/mock setup first.
- End-to-end screenshots (PWA -> Worker -> bot -> backend reply) are added once the bot is live (human step).
- Markdown linting passes cleanly.

## Notes

- Suggested priority: `later` (refresh docs alongside or after [revive-channel-without-openclaw](revive-channel-without-openclaw.md) and [multi-user-access-and-identity](multi-user-access-and-identity.md)).
- Migrated from GitHub Issue #96 (`Update documentation`). Close #96 when this issue moves to `issues/done/`.
- All text edits can be done by an agent (`local`); capturing live end-to-end screenshots requires the maintainer once the local bot is running.
