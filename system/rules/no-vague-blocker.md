---
name: no-vague-blocker
description: "BLOCKED must carry reason plus needed authorization or info"
condition: ["^\\s*BLOCKED:\\s*$", "^\\s*BLOCKED:\\s*\\S{1,9}\\s*$"]
scope: "text"
repeatMode: always
interruptMode: always
---

A blocker carries its reason plus the needed auth or info: `BLOCKED: <reason + needed auth or info>` (rules.md §1). A bare token tells the human nothing to act on. This is about wording, never about withholding the blocker.
