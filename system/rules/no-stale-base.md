---
name: no-stale-base
description: "Sync the base branch before push, PR create, or PR merge"
condition: ["(?:^|[;&|]\\s*)\\s*git\\s+push\\b", "(?:^|[;&|]\\s*)\\s*gh\\s+pr\\s+(create|merge)\\b"]
scope: "tool:bash"
repeatMode: after-gap
repeatGap: 10
interruptMode: always
---

Outbound steps sync first (rules.md §2). In order: `git fetch --prune origin`, merge the base branch (`git-commit` §2, never rebase), re-run any check the merge invalidated, then drop branches/worktrees this repo already merged (`git-commit` §5). A commit made against a stale base gets squashed at push, so syncing before local work is work thrown away; syncing before the outbound step is what prevents a green local check that fails after merge. Fetch or merge fails → say so, mark the answer `UNVERIFIED: freshness`, stop.
