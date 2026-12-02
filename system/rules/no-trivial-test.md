---
name: no-trivial-test
description: "A test assertion that cannot fail proves nothing"
condition: ["(?i)\\bassert\\s+True\\b", "\\bassert\\s+(\\d+)\\s*==\\s*\\1\\b", "(?i)expect\\(\\s*true\\s*\\)\\.to(Be|Equal)\\(\\s*true\\s*\\)", "(?i)assertTrue\\(\\s*true\\s*\\)", "(?i)assertEquals\\(\\s*(\\d+)\\s*,\\s*\\1\\s*\\)", "(?i)\\bself\\.assertTrue\\(\\s*True\\s*\\)", "(?i)require\\.(True|Equal)\\(\\s*t\\s*,\\s*true\\s*,\\s*true\\s*\\)"]
scope: ["tool:write(*test*.*)", "tool:write(*_test.*)", "tool:write(*.test.*)", "tool:write(*.spec.*)", "tool:edit(*test*.*)", "tool:edit(*_test.*)", "tool:edit(*.test.*)", "tool:edit(*.spec.*)"]
repeatMode: always
interruptMode: always
---

A test that asserts a constant cannot fail, so it cannot catch the bug it claims to cover (rules.md §4 test-first). Replace it with a case that names a real input, error path, or boundary from the spec or the request. If it discards a behavior the task cares about, delete it.
