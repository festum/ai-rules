---
name: no-unauthorized-remote-delete
description: "deleting a remote branch needs explicit authorization in the current user message"
condition: ["\\bgit\\s+push\\b[^\\n]*--delete\\b", "\\bgit\\s+push\\b[^\\n]*:\\s*[A-Za-z]", "\\bgh\\s+api\\b[^\\n]*-X\\s*DELETE"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Deleting a remote branch or other remote work is a gate (`rules.md` §1.1). Exempt: a branch this task merged, cleaned in the same pass (`rules.md` §2, `git-commit` §5). Otherwise run it only when the user's current message authorizes the deletion with an imperative verb naming it. If unsure, print the exact command you would run and stop.
