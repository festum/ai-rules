---
name: no-blind-destructive-git
description: "Destructive git commands that discard work need confirmation"
condition: ["\\bgit\\s+reset\\s+--hard\\b", "\\bgit\\s+clean\\s+-[a-z]*f", "\\bgit\\s+checkout\\s+--\\s+\\.", "\\bgit\\s+stash\\s+drop\\b"]
scope: "tool:bash"
---

Destroys uncommitted work without a backup; confirm the target is disposable first (rules.md §2 forbids stashing/discarding past divergence). When the current message explicitly authorizes discarding that work, run it and name what was discarded.
