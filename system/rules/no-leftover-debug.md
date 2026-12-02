---
name: no-leftover-debug
description: "No debug leftovers in committed code"
condition: ["console\\.log\\(", "\\bdebugger\\b", "\\bfmt\\.Print(ln|f)?\\(\\s*\"(debug|DEBUG|xxx|test)", "\\bprint\\(\\s*['\"]?(debug|DEBUG)", "\\bpdb\\.set_trace\\(\\)", "\\bbreakpoint\\(\\)"]
scope: ["tool:edit(*.go)", "tool:edit(*.py)", "tool:edit(*.ts)", "tool:edit(*.tsx)", "tool:edit(*.js)", "tool:edit(*.jsx)", "tool:write(*.go)", "tool:write(*.py)", "tool:write(*.ts)", "tool:write(*.tsx)", "tool:write(*.js)", "tool:write(*.jsx)"]
repeatMode: always
interruptMode: always
---

Debug output and breakpoints are stale the moment the debugging ends (rules.md §4 stale sweep). Remove them before committing. A deliberate logger call through the project's logging API is not a leftover; a raw `console.log`/`print`/`debugger` is.
