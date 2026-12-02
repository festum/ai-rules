---
name: no-symlink-bak
description: "Re-point symlinks in place; never .bak copies"
condition: ["\\b(cp|mv|ln)\\b[^\\n]*\\.bak\\b"]
scope: "tool:bash"
---

Symlinks re-point in place (`ln -sfn`); never `.bak` copies (rules.md §4). When the current message explicitly asks for a backup copy, make it and say where.
