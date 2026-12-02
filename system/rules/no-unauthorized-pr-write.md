---
name: no-unauthorized-pr-write
description: "gh pr create/edit/comment/review/merge need explicit authorization in the current user message"
condition: ["\\bgh\\s+pr\\s+(create|edit|comment|review|merge|close)\\b"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Creating or writing to a PR is a gate (`rules.md` §1.1). Run it only when the user's current message authorizes that exact write with an imperative verb naming it. "reply or fix those comments" authorizes the fix and the reply, not a push; a question about the title is not authorization to edit it. If unsure, print the exact command you would run and stop.
