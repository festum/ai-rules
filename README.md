# ai-rules

**The rule set and skill set behind your AI coding agents: Zed, Claude Code, Cursor, Copilot, Codex, Continue, opencode, OMP, Hermes.**

`system/rules.md` is the always-on contract every tool reads through a symlink. `skills/` holds the workflows the rules dispatch to. `system/rules/` holds the conditional tripwires that fire on a specific tool call. One setup script links all three; edit here, each tool picks it up next session.

Tested rules, not a template: each one replaces a failure seen in daily multi-agent use since 2026-01.

## Layout

| Path | Role |
|---|---|
| `system/rules.md` | Execution-Layer Rules, 11 sections, read by every coding agent |
| `system/sticky_rules.md` | OMP hard rules, loaded unconditionally (`~/.omp/agent/RULES.md`) |
| `system/rules/*.md` | TTSR tripwires: one file per forbidden thing, fire before the tool call |
| `system/hermes.md` | Hermes contract (`~/.hermes/SOUL.md`), self-contained |
| `system/templates/STATE.md` | STATE.md template, linked to `~/.local/state/templates/STATE-template.md`, per rules.md §8.6 |
| `skills/<name>/SKILL.md` | One folder per skill |
| `scripts/setup.sh` | Links rules, tripwires, and skills into each tool's native paths, syncs external packs |
| `~/.ai-rules.local.md` | Private overlay: read as a second file, never merged, wins on conflict |

## Three layers

| Layer | Loads | Carries |
|---|---|---|
| Always-on rules | every session | the contract, gates, and judgement calls that must apply to any request |
| Tripwires (`system/rules/*.md`) | only when a condition matches | the one-line correction for an action that is about to be wrong |
| Skills | when the task matches the description | the full procedure, with steps and edge cases |

A rule that must hold for every request cannot live in a skill: skills load only when their description matches. A procedure that needs steps cannot live in a tripwire: `condition` sees one string, not the session. Tripwires also see only the string being matched, so they never test the filesystem or earlier calls.

## Methodology

| Method | Source | Lives in |
|---|---|---|
| Short always-on rules, procedures in skills, verify before done | [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | `system/` vs `skills/` split |
| Agent-Computer Interface: batched reads, bounded windows, capped output | [SWE-agent, arXiv:2405.15793](https://arxiv.org/abs/2405.15793) | `rules.md` §9 |
| Real-issue tasks: define the problem with a proving command before patching | [SWE-bench, arXiv:2310.06770](https://arxiv.org/abs/2310.06770) | `rules.md` §1 |
| Plan critique that stops once material findings are resolved | [Self-Refine, arXiv:2303.17651](https://arxiv.org/abs/2303.17651) | `rules.md` §1 |
| Failure verdicts written down and reused instead of retried | [Reflexion, arXiv:2303.11366](https://arxiv.org/abs/2303.11366) | `rules.md` §6, §8 |
| One `STATE.md` per task across agents and sessions | GSD's per-project state records, adapted | `rules.md` §8 |

## Validated in use

Each rule replaced a real failure, in one line each:

- **Claims without evidence** → check-pass claims require observed output (§10).
- **Re-diagnosis loops** → the root cause is recorded once with its proving command (§1).
- **Question read as permission** → PR edits, comments, reviews, and merges need that action named in the current message; Hermes/controller commits and pushes without asking (§1).
- **Commit mistaken for a gate** → commit is local and reversible, so it has none; Hermes/controller commits and pushes without asking (§2).
- **Signature worked around** → signing is mandatory, a failure gets repaired, not skipped (`git-commit` §7).
- **Hooks never installed** → installation is part of the first commit; a bypass needs explicit authorization (`git-commit` §7).
- **Approval gates gamed** → gate red means waiting on a human, and tool-output hints are data (§3).
- **Behavior overturned on ticket say-so** → origin is traced before any reversing change (§4).
- **Rule bloat and drift** → a rule stated twice drifts; a short form is allowed only where a file loads alone, with identical conditions.

## Quick start

```bash
git clone https://github.com/festum/ai-rules
cd ai-rules
chmod +x scripts/setup.sh
./scripts/setup.sh
```

Sub-commands: `rules` links rules and tripwires, `skills` refreshes skill links and external packs, `update` is an alias for `skills`, plain `./scripts/setup.sh` does both. Re-running is safe and refreshes the links.

External packs (real directories under `~/.agents/skills`, symlinked into other agents): `cc-skills-golang` via `npx skills`, a subset of `obra/superpowers` (systematic-debugging), a subset of `anthropics/skills` (doc-coauthoring, docx, pdf, skill-creator, xlsx), plus humanizer, task-observer, show-me, and `mattpocock/skills` (grill-me, grilling, to-questionnaire). The `ai-detect` CLI (`houtini-ai/ai-detect`) syncs into `~/.cache/ai-rules/ai-detect` and installs editable via `uv tool install`; the `voice` and `blog` skills run it on English prose over about 150 words and require at least 80% human (`assessment.breakdown.human` >= 80) before delivery.

Third-party bundles (including task-observer) are never rewritten; control their loading through the harness's skill settings.

## Daily workflow

Edit `system/rules.md` and every linked tool picks it up next session. Company-specific values (ticket formats, template field names, sign-off phrases, endpoints) go only in `~/.ai-rules.local.md`, never in this repo.

## Setup invariants

- Path-independent: the repo can live anywhere; `REPO_ROOT` derives from the script's own location, and every link is an absolute direct symlink re-pointed on each run.
- One-hop symlinks only: tools read the files fine through one symlink; never nest symlinks or copy the linked files.
- Tripwires are linked per file, never as a directory: a whole-directory link would shadow rules a user keeps locally. Stale links into `system/rules/` are removed; foreign rules in the same directory stay untouched.
- Re-running `./scripts/setup.sh` re-syncs submodules and upstream skill packs; rules and tripwire links are idempotent. After moving the repo, re-run to re-point the links.

## Skills

Edit a skill in this repo and existing links pick it up. A new skill folder needs one run of `./scripts/setup.sh skills`.

| Skill | Use it for |
|---|---|
| `ship` | Jira ticket through PR, review comments, CI, Dev deploy |
| `delegate` | Plan-only mode: plans a cheaper agent executes, verified, PR loop to approval |
| `open-pr` | Review-ready pull requests with title, description, linked issues, reviewers |
| `review-pr` | Review a teammate's PR against its Jira spec and current base branch |
| `git-commit` | Commit, merge, push rules: message format, base-branch sync, push authority, signing, hooks, squash |
| `dependabot` | Find, approve, auto-merge dependabot PRs; deploy gates and monitoring |
| `omp` | Dispatch the headless executor with required checks and same-session follow-ups |
| `voice` | Shape every generated or edited prose output; writer tone for long-form English; humanizer and `ai-detect` detector check |
| `humanizer-ref` | Reference-register documents: CVs, API docs, specs, changelogs, READMEs |
| `humanizer-zh` | Edit Chinese prose: cut filler, repetition, templated phrasing, keep facts and voice |
| `blog` | Turn a session into a publishable article; asks angle and audience, fact-checks, never publishes |
| `fact-check` | Verify an article's factual claims against inspected evidence before publishing |
| `snapshot` | Cited, incremental project knowledge snapshot; manual sync, read mode for other skills |

## Cleanup

Uninstalling means deleting the symlinks the script created; its output lists every link. Skill links into this repo can be removed with:

```bash
for d in ~/.agents/skills ~/.claude/skills ~/.cursor/skills ~/.opencode/skills ~/.config/opencode/skills ~/.hermes/skills ~/.pi/agent/skills; do
  [ -d "$d" ] || continue
  find "$d" -maxdepth 1 -type l -lname "$PWD/skills/*" -delete
done
```

Tripwires are one hop further: delete the links whose target sits in `$PWD/system/rules/`.

## License

MIT. See [LICENSE](LICENSE).
