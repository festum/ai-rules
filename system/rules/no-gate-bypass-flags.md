---
name: no-gate-bypass-flags
description: "Do not bypass hooks or force a push without explicit authorization"
condition: ["--no-verify\\b", "--force(?![a-z-])", "-f\\s+origin\\b"]
scope: "tool:bash"
---

Bypassing hooks or forcing a push crosses a gate (rules.md §1.1, git-commit). The user may authorize it explicitly: when the current message names the bypass or the force push, run it as asked and state what was bypassed. Otherwise print the exact command and stop.
