---
name: no-hook-bypass
description: "Do not bypass pre-commit hooks without explicit authorization"
condition: ["(?:^|[;&|]\\s*)\\s*git\\s+commit\\b[^\\n]*--no-verify", "\\bHUSKY=0\\b", "\\bSKIP=[A-Za-z_,-]+\\s+git\\s+commit"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Bypassing pre-commit hooks skips the project's checks. Run `git commit` normally, or run the check itself first, and report what it said. If the user's current message explicitly authorizes skipping the hook, proceed and say which hook was skipped.
