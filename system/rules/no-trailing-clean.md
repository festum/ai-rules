---
name: no-trailing-clean
description: "No trailing CLEAN verdict line; append ISSUES only on failure"
condition: ["^\\s*CLEAN\\s*$"]
scope: "text"
repeatMode: always
interruptMode: always
---

A chat verdict appends `ISSUES: <list>` only on failure and never ends with a bare `CLEAN` (rules.md §5). Machine records use the STATE.md form instead.
