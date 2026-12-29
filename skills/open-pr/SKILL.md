---
name: open-pr
description: Create a clean, review-ready pull request with a good title, structured description, linked issues, and appropriate reviewers.
user-invocable: true
---

# Creating a PR

Package work into a pull request that's easy to review and merge.

## Workflow

### 1. Prepare the Branch

Sync the base branch, commit, and squash per `git-commit` (merge, not rebase; controller commit/push rules: `git-commit` §3).

```bash
# Check what will be in the PR
git log origin/main..HEAD --oneline
git diff origin/main --stat
```

### 2. Write the Title

Format: `<ticket_id_if_exists> <type>: <short description>`

| Type | When |
|------|------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `docs` | Documentation only |
| `test` | Adding or fixing tests |
| `chore` | Build, tooling, deps |
| `perf` | Performance improvement |
| `style` | Formatting, whitespace |
| `ci` | CI/CD pipeline changes |
| `revert` | Reverting a previous commit |

Examples:
- `feat: add dark mode toggle to settings page`
- `fix: prevent duplicate form submissions on checkout`
- `refactor: extract auth middleware into shared module`

### 3. Write the Description

If the repo has `.github/pull_request_template.md`, use only that template's content — no extra sections, no implementation notes. Keep the description very brief. Fill in the template's required fields (e.g. owner, ticket ID) from the repo's `AGENTS.md`/`CLAUDE.md` or the branch name; ask if still unknown.

Some templates carry an approval or sign-off field (e.g. "tested by", "reviewed by"). Leave it empty when opening the PR — it records who verified the change, so it belongs to the approver, not the author. After creation, the agent edits it only when a human explicitly asks, with that approver's username, and never before an approval exists.

When the change removes, replaces, or reverses existing behavior, the description gives the reason for the change — what the old behavior was for, and why the new one is better — in one or two lines. The author states it; the reviewer weighs it against the code's history.

### 4. Self-Review

Before requesting review:
- Review every line of the diff
- Remove debug code (`console.log`, `TODO`, commented-out code, comments)
- Verify tests pass
- Verify types
- Verify lint
- Check for files that shouldn't be committed (`.env`, lockfile conflicts)
- For each hunk that removes, replaces, or reverses existing behavior, confirm the description gives the reason for the change

Personal convention: before committing, also run coverage checks.

### 5. Create the PR

```bash
git push -u origin HEAD
gh pr create --title "<title>" --body "$(cat <<'EOF'
<.github/pull_request_template.md>

<very_brief_summary>

EOF
)"
```

Personal convention: use the `gh` CLI exclusively for all PR interactions (create, review, comment, merge).

### 6. Request Review

- Tag the appropriate reviewers (code owners, domain experts)
- If the PR is large (>400 lines), add a comment explaining the best order to review files
- If the PR depends on another PR, note it in the description
- Label the PR appropriately (feature, bug, breaking change, etc.)

## Tips

- Small PRs get reviewed faster — aim for <300 lines changed
- If a PR is too big, split it into stacked PRs
- Screenshots/recordings for UI changes make review much faster
- Draft PRs are useful for early feedback before the work is complete

## CI Notes (personal)

- A failing approval-gate job (change-record or sign-off check) means the PR has no approval yet, or its approval field is still empty — do not treat it as a CI failure.
- Read a finished job's log before the whole run completes: `gh api --allow-escape-sequences repos/<owner>/<repo>/actions/jobs/<job-id>/logs | sed 's/\x1b\[[0-9;]*m//g'` (job id is the trailing number of the URL in `gh pr checks`). Plain `gh api` refuses the log for terminal escapes; `gh run view --log` waits for the whole run.
- Later commits that change what the PR description lists (asset list, targets, env vars) go with a `gh pr edit <n> --body ...` in the same push so the description never contradicts the diff.
