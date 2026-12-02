---
name: no-unauthorized-push
description: "git push and force-push need explicit authorization in the current user message"
condition: ["\\bgit\\s+push\\b", "\\bgit\\s+push\\b[^\\n]*--force"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Pushing is a gate (`rules.md` §1.1). Run it only when the user's current message authorizes this push with an imperative verb naming it. A question, doubt, reminder, complaint, or a request to fix/reply to review comments is not authorization. If unsure, print the exact command you would run and stop.
