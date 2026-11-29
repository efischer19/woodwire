# Issues

A to-do list in plain markdown, kept next to the code it's about. It follows the same pattern across repositories:

```text
issues/
  todo/<slug>.md    open
  done/<slug>.md    finished (moved here with `git mv`, in the same commit as the work)
```

- **One file per issue, named by a short slug** (`read-visibility-timeout-from-env.md`), not a number, so two contributors writing issues at once cannot collide.
- **The repo the issue lives in is the one whose code or docs change when it's done.** Machine-level chores live elsewhere.
- **Anyone can write one:** the maintainer or any coding agent. Noticing something is not the same as being asked to fix it, so write it down and move on.

## Priority

Each issue has a `Priority:` line with one of three values:

| Priority | Means | Limit |
| :--- | :--- | :--- |
| `now` | Being worked on, or next up. If an agent asks "what should I do?", it is one of these. | **At most 3 per repo.** To add one, demote one. |
| `next` | Wanted soon; the pool `now` is refilled from. | none |
| `later` | Real but not soon. Also where new, untriaged issues land. | none |

- **Only the maintainer promotes to `now`.** Agents file new issues as `later` and may suggest a priority in `## Notes`.
- **Order inside a tier does not matter**, except for `Blocked by:`. If A needs B first, A lists `Blocked by: [b](b.md)`. That is the only ordering kept.
- **No separate list files** (`nextup.md`, `backlog.md`). The priority lives in the issue, so closing, renaming, or reprioritizing an issue cannot leave a stale list behind.
- **Re-rank whenever you sit down to plan**, not on a schedule: `now` empty or stale -> pull from `next`; `next` long -> push some to `later`; `later` stale for months -> delete it (git remembers).

### Seeing it

```sh
for p in now next later; do echo "== $p"; grep -l "^Priority: $p" issues/todo/*.md; done   # the board
grep -l '^Priority: now' issues/todo/*.md                                                  # what's on
grep -l '^Who: you' issues/todo/*.md                                                       # only a human can do these
grep -L '^Blocked by:' $(grep -l '^Priority: now' issues/todo/*.md)                        # on and unblocked
```

## Template

Plain `Key: value` header lines right below `# Title` (no YAML `---` fence; grep-friendly):

```markdown
# <Title in plain words>

Opened: 2026-11-29
Priority: now | next | later
Status: todo | in-progress (YYYY-MM-DD, branch) | waiting-on-you (note) | deferred (reason)
Who: agent | you | either
Size: local | frontier | hands | unsized
Blocked by: [other-issue](other-issue.md)        <- optional

## Why

What is wrong or missing, and what it costs if left alone.

## Done when

- A checkable outcome.
- Another.

## Notes

Steps, options, findings, links. Append as you go.

Resolved: <date, commit or one line on what was done>   <- only once it is in done/
```

`Who: you` (or `Size: hands`) means it requires something an agent cannot do (accounts and credentials, GitHub, AWS, or Cloudflare settings, a decision). Blocked state is computed from `Blocked by:` — never write `Status: blocked`. Issues are public in this repo, so keep names, hosts, account IDs, and secrets out of them.
