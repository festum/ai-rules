# Batch rewriting published posts

For a request to rewrite several live posts in place (style and structure, same meaning, publish dates unchanged).

Classify each post's register before rewriting: argument or evidence essays keep Writer tone; tool, project, build-log, and explainer posts use narrative field notes. Tell the child to remove report scaffolding (announcement paragraphs, test-scope and validation footnotes) and turn non-reference bullet lists into prose; changing headings and openings alone is not a rewrite. The parent still does the sentence-level line edit after the children return, because that is where the user's feedback lands.

1. **One subagent per file.** Each brief carries: the file path; keep YAML frontmatter byte-for-byte (title, description, pubDate, tags, draft); edit the body only; preserve every number, command, code block, quote, attribution and link; same language; about ±20% length; no commit, push, or other files. Tell it to edit line by line: first person alone does not make a draft narrative, so cut test-scope footnotes, announce-then-repeat lead-ins, heading restatements, and feature-list review sections while keeping option lists, specs, commands, and links.
2. **Tell each subagent to load the skills itself:** `skill_view('blog')`, `skill_view('voice')` (Writer tone and references), `skill_view('humanizer')`. It runs the humanizer, then the detector with a shared lock so parallel ONNX loads serialize:

   `flock /tmp/ai-detect.lock ~/.local/bin/ai-detect --json --file <path>`

   The gate is `assessment.breakdown.human >= 80`.
3. **Parent checks before committing:**
   - `git status --porcelain` shows only the target posts.
   - Frontmatter matches HEAD per file: compare `git show HEAD:"$f"`'s `---` block against the working file's block (md5 or sha256).
   - Re-run the per-file detector yourself; `--batch --json` omits `assessment.breakdown` and cannot confirm the gate.
4. `bun run build`, one commit for the set, `git push origin main`, then the blog §8 deploy check.

Pitfalls:
- Do not trust a subagent's "done" for the gate or the deploy; the parent runs the detector, build and live check.
- A rewrite of the repo post leaves any `~/workspace/<topic>-blog.md` draft stale; a later correction applied to both files diverges in wording. Sync or retire the draft at rewrite time.
- Right after push, `gh run list --limit 1` can return the previous completed deploy. Match the run's `headSha` to the pushed commit and poll `gh run view <id>`.
