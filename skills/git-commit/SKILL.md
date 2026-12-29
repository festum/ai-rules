---
name: git-commit
description: Use for git commits, merges, PRs, release tags, and pushes.
user-invocable: true
---

# git-commit

Other skills (`ship`, `open-pr`, `delegate`) defer to this skill for every commit, merge, and push.

## 1. Commit message

```
<type>: <subject>

<optional body>
```

- Conventional Commits, **no scope**: `feat: add OAuth2 login flow`, not `feat(auth): ...`.
- Subject ≤18 words, imperative mood ("add", not "added"), lowercase after the type, no trailing period.
- Never add a `Co-Authored-By` trailer.
- Stage by explicit path only files the task changed; never `git add -A`, `git add .`, or `commit -a`. Agent artifacts (handoff, notes, plan, summary, report, scratch files) are never created inside a repo or worktree, so never staged; stray untracked files stay unstaged and get reported.
- A touched file may already carry uncommitted work from before the task. Read `git diff <file>` before staging it: if unrelated hunks are mixed in, either stage only the task's hunks (`git diff` filtered to them, then `git apply --cached`) or commit the whole file and name the bundled change in the body and in the reply, calling out that it is now recorded rather than pending. Never silently absorb it, and never discard it.
- Body only when needed; explain **why**, not what (the diff shows what).
- Breaking change: `feat!: change auth token format` plus a `BREAKING CHANGE:` footer with migration steps.

| Type | When |
|---|---|
| `feat` | New user-facing feature |
| `fix` | Bug fix |
| `refactor` | Restructuring without behavior change |
| `docs` | Documentation only |
| `test` | Adding or updating tests |
| `chore` | Build, tooling, deps |
| `perf` | Performance improvement |
| `style` | Formatting, whitespace |
| `ci` | CI/CD pipeline changes |
| `revert` | Reverting a previous commit |

Good: `fix: resolve race condition in WebSocket reconnect`, `chore: upgrade TypeScript to 5.4`.
Bad: `fixed stuff`, `update`, `feat(api): ...` (has a scope), bare `WIP` (a checkpoint is `wip: <subject>`, next paragraph).

Each commit is one logical change; don't mix refactoring with feature work.

Local checkpoints are the one exception to the types above: work committed before verification has run carries the `wip: <subject>` prefix, never reaches the remote, and is dropped and replaced by the final commit once verification passes (§3, §4).

## 2. Syncing the base branch

Sync early and often, not once at the end:

- When work starts in a repo, and again after a long gap (new task, dispatch, resume).
- Before reading repo code to answer or plan, before commit, and before push.
- Whenever a tool result, CI log, or the human shows the base moved.

Each time: `git fetch origin`, then **merge** the base branch — repo default branch (`git symbolic-ref refs/remotes/origin/HEAD`) unless the PR targets another. Do not rebase.

- Resolve conflicts in favor of this branch's changes.
- After a merge, review what the base brought in: reusable helpers/modules or spec changes needing adjustment. Rerun required checks invalidated by that merge; do not repeat checks backed by valid evidence on unchanged inputs.
- A clean checkout not in use can simply take `pull --ff-only`. A dirty or in-use checkout merges `origin/<default>` into the current branch; never switch the branch under a running task.
- Fetch or merge fails (offline, auth, divergence): say so, mark answers `UNVERIFIED: freshness`, and stop before writing. Never stash, reset, or force past it.
- A stale base is the usual cause of a check that goes green locally and red after merge, so merging early is cheaper than debugging it later.

## 3. Commit and push authority

Commits need no gate: commit in-scope work when it is ready, after the §8 self-review. "push" means commit then push. Hermes/controller commits and pushes at its own discretion after verification and required checks, without asking the human. Executors never push.

A `wip:` checkpoint needs no §8 review; its final replacement does.

Checkpoints exist so unverified work is never lost. They stay local and are never pushed. Verification passing retires one: `git reset --soft <sha before the wip commit>`, then the final commit per §1. Verification failing keeps the `wip:` commit as the resume point. A session that ends with `wip:` commits still present reports them, never pushes them.

Push rules:
- Controller commits and pushes itself; do not ask the human for a separate "push".
- Non-controller agents keep the push gate: explicit human instruction unless `HERMES_CONTROL=unattended-auto`. `--auto-approve` / `--approval-mode=yolo` never authorize a push.
- `HERMES_CONTROL` governs controller PR creation and merge: `unattended-auto` permits them after review; `interactive` / `human` wait for explicit human go-ahead. Cross-check the STATE.md header `control:`; disagreement or no positive `unattended-auto` evidence → treat as `interactive`.
- Every push, in order: `git fetch origin`, merge repo default branch (§2), rerun checks the merge invalidated, collapse not-yet-pushed work into one commit when a PR is open (§4), confirm `git rev-list --count @{upstream}..HEAD` = 1 in that case, push. Never push a branch behind its default branch.
- `git push` over https fails with a credential-helper path error (`…/gh: No such file or directory`, `Invalid username or token`) → check `gh auth status` for the configured protocol; it reports `ssh` → push over SSH explicitly: `git push ssh://git@github.com/<owner>/<repo>.git HEAD:refs/heads/<branch>`, then `git fetch origin` and `git branch --set-upstream-to=origin/<branch>` so later pushes and freshness checks use the tracking ref. No remote-URL rewrite needed.
- If the host marks the turn as background-notification-originated, its outbound gate may block `git push` despite controller authority: do not retry or bypass; report the verified state and push first on the next user turn without asking the human. Pushing inside the user-present turn that launched a background job avoids this (see `omp`).
- Merge authority (§5) stays with the controller (Hermes, or the human when Hermes is absent). `unattended-auto` authorizes it after review; executors never merge.

## 4. Squash on push when a PR is open

No PR on the branch yet: push the commits as they are. Nothing to collapse, and the first push is what creates the branch on the remote.

PR already open on the branch: every following push collapses the work the remote does not have yet into exactly one commit on top of the branch (message per §1).

1. Boundary: `git rev-parse @{upstream}`. Everything above it is unpushed; commits the remote already has are never touched.
2. Collapse: stage the task files by explicit path, `git reset --soft <boundary>`, `git commit` once. This rewrites local commits only, and any uncommitted change joins the same commit.
3. Readiness: `git rev-list --count @{upstream}..HEAD` returns 1 immediately before `git push`.
4. Push with no force flag. Squashing unpushed commits needs none, so it never collides with a force-push ban.

A `wip:` commit pushed before the PR opens stays. Once the PR is open, later `wip:` work folds into the single commit of the next push.

Never amend, squash, rebase, or force-push a commit the PR already shows. "Squash" here means collapsing unpushed work above `@{upstream}`, never rewriting pushed history.

## 5. Merging a PR

Merge authority belongs to Hermes only (the human when Hermes is absent). Executors (OMP, `claude`, `opencode`, the Cursor `agent` CLI) never merge and never enable auto-merge: on reaching a mergeable PR, stop and emit `BLOCKED: <reason>` plus the authorization needed, and let Hermes act.

- PR-free direct merge (no PR ceremony): when main has no branch protection or accepts direct pushes (`gh api repos/<owner>/<repo>/branches/main/protection` returning 404 = unprotected; any other error, including 403 for missing admin rights, means treat it as protected until verified otherwise), and the last 5 commits on main show at least one direct push (`git log -n5 --pretty=%s`: subjects ending in `(#123)` or starting `Merge pull request` came from PRs, anything else is typically a direct push), skip PR creation and merge the branch straight into main and push. Under `unattended-auto`, Hermes does this after verify and its own diff review, with no human go-ahead, for ticketed work too. Interactive / human: only for the user's own private repo, on the human's instruction. Protected main or no recent direct push → PR flow. The Hermes-only merge authority and the branch cleanup below still apply.
- Outside `unattended-auto`, Hermes merges, or enables auto-merge, only after an explicit human go-ahead. Enabling auto-merge is still that same authorization, not a shortcut past it.
- Interactive: merge only on the human's instruction.
- Auto mode (Hermes only): under `unattended-auto` no human go-ahead is needed, otherwise the same gate. Arming is not merging: prefer `gh pr merge <pr> --auto --squash`, so the merge fires on its own once the repo's required checks and reviews pass. Never run a manual merge (`gh pr merge <pr> --squash`, the web UI) that lands the PR immediately and skips that gate.
- Never approve a PR (own or anyone's), post comments to satisfy or trigger an approval gate, or edit approval / sign-off fields: approval belongs to the human approver. Arming waits for their `APPROVED`; never produce it.
- Preconditions before arming: real CI checks green (approval-gate jobs are exempt, they stay red until a human signs off), no unresolved review threads, `reviewDecision` = `APPROVED`.
- Stop and report instead of arming when: auto-merge is disabled on the repo, or branch protection requires more approvals than this session can give. Never work around either; report `BLOCKED:` instead.
- When the merge lands on GitHub, prefer **Squash and merge** so the PR lands as one commit with a message per §1. Use a merge commit only when the human explicitly asks.
- Cleanup rides with the merge, never a question: once a branch this task worked on is merged into default branch (local merge, direct push, or PR merged on GitHub, seen at merge or next freshness sync), delete in same pass its local branch, remote branch, and clean worktree (`git branch -d <b>`, `git push origin --delete <b>`, `git worktree remove <path> && git worktree prune`). Keep worktree in use by running session until it ends, dirty or unmerged work. Remote branches of other people or tasks: deletion needs explicit authorization. A squash-merged PR lands as a brand-new commit, so the local branch is never an ancestor of main and `git branch -d` refuses with "not fully merged": delete it with `git branch -D` once the PR shows MERGED (own-work evidence), and `git ls-remote origin` before `--delete` — GitHub usually already removed the remote branch.

## 5.1 Release tags

- "Tag vX.Y.Z" authorizes creating and pushing that tag only: do not bump a manifest version, make an extra commit, push the branch, or open a PR for it. If a version-bump edit was already started, stop it and restore it before tagging.
- Read the release workflow before tagging. Check whether publishing is gated on a tag (`on.push.tags` and the publish job's `if: startsWith(github.ref, 'refs/tags/v')`); `workflow_dispatch` can run every build job while silently skipping publish.
- Check the tag against the package manifest version (for Cargo: `Cargo.toml` and `Cargo.lock`). If they mismatch, still tag the current HEAD when the instruction is tag-only, and report that the workflow's version-verification step will fail; never invent a version commit to make the pipeline green.
- When the user approves fixing that mismatch, stamp the manifest version from the tag inside CI rather than committing a bump: run the stamp before building in every build job and again before the publish job's version check (for Cargo, update the `[package]` version in `Cargo.toml` and the package entry in `Cargo.lock` in the checkout, uncommitted). Then publishing takes only a tag push.
- Do not auto-tag every default-branch commit unless the user explicitly chooses that policy; when they do, create the tag and release in the same workflow because a tag pushed with `GITHUB_TOKEN` does not trigger another workflow run.
- Tag the commit actually on the default branch, not a stale feature branch. Create annotated tags with the existing repository convention (`git tag -a vX.Y.Z -m "Release vX.Y.Z"`) and push only that ref. With `tag.gpgSign=true` the tag is SSH-signed automatically; `git verify-tag` printing `No principal matched` / `sig_find_principals: ... No such file` only means `gpg.ssh.allowedSignersFile` is unset — confirm the signature with `git cat-file -p vX.Y.Z` (expect a `BEGIN SSH SIGNATURE` block) instead of treating it as a failure.
- Push the tag over SSH whenever https push hits the credential-helper failure (§3): `git push ssh://git@github.com/<owner>/<repo>.git refs/tags/vX.Y.Z`.
- Tag push triggers the publish workflow: confirm with `gh run list --workflow Release --limit 2`, poll `gh run view <run-id>` until the publish job is green, then `gh release view vX.Y.Z --json assets --jq '.assets[].name'` to confirm the full asset set plus `SHA256SUMS`. macOS jobs on private repos sit queued for minutes before a runner picks them up (an in-progress job with a runner assigned is normal) — wait for it rather than reporting the release early.
- If production work is already merged, verify the tag commit with `git merge-base --is-ancestor <tag-commit> origin/main` and report the mismatch rather than moving an existing tag.
- Release asset names follow the standard convention, not a literal example: `<name>-<version>-<exe-suffix>` with OS and arch tokens (`linux-x86_64`, `linux-aarch64`, `linux-armv7`, `macos-x86_64`, `macos-aarch64`, `windows-x86_64.exe` — docker-compose style). Keep the OS token even if the user's example omits it: `aarch64`/`x86_64` alone collide across Linux and macOS; when the user suggests names, implement the conventional form instead of copying the example. Drop the `.tar.gz` wrapper when it holds one binary and still publish `SHA256SUMS`; full-triple archives (Rust style) are the heavier alternative.

## 6. Setting work aside

The stash stack is shared across worktrees and sessions, so never use bare `git stash` / `git stash pop`. Prefer a `wip:` checkpoint commit (§3). If you must stash: `git stash push -u -m "<unique-tag>"`, record its SHA from `git stash list --format='%H %gs'`, restore with `git stash apply <sha>`, then drop that entry after finding it again by tag.

## 7. Committer identity, hooks, and signing

- Committer identity comes from git config (`user.name`, `user.email`). Never override it per commit: no `--author`, no `GIT_AUTHOR_*` / `GIT_COMMITTER_*` env, no ad-hoc config override. If the commit needs an identity that differs from git config, stop and ask the human.
- Hooks are installed before the first commit, not when one fails: a repo with `.pre-commit-config.yaml` must have `pre-commit install` run, so `.git/hooks/pre-commit` exists. Check once per repo per session (`test -f .git/hooks/pre-commit`); install it if missing. Do the same when the config appears mid-task.
- A failing hook is the check's verdict, not an obstacle: fix the finding and commit again. Never `--no-verify`, `HUSKY=0`, or `SKIP=` past a failing hook unless the current message explicitly authorizes it. A hook that is broken rather than failing (missing tool, bad interpreter, crash, network error) is repaired the same way, by fixing the hook environment, not by skipping it.
- Every commit is signed. Never pass `--no-gpg-sign`, clear `commit.gpgsign`, or hand-edit the object to skip the signature. When signing fails, diagnose and restore signing rather than committing unsigned: check `git config --get gpg.format`, `user.signingkey`, `gpg.program`, that the key exists and is unlocked, and that `gpg.ssh.allowedSignersFile` is present for SSH signing; then retry. Report the failure and the repair attempted; do not leave an unsigned commit behind.

## 8. Pre-commit review

Every commit that can be pushed gets this self-review before staging; `rules.md` §5 owns the criteria. It is a review step, not an ask-boundary: it blocks nothing and needs no approval. A `wip:` checkpoint skips it until it becomes the final commit, which then gets the full review.

- Read the whole diff first: every hunk necessary, nothing duplicated in it, and every new helper, component, query, or dependency checked against an existing one and replaced by it when that one fits.
- Fix or drop what fails in the same pass. Never defer it to review or a follow-up, and never commit "for now".
- Self-review, not a human approval: it adds no verification round beyond the checks the change already requires.
