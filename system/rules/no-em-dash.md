---
name: no-em-dash
description: "No em-dashes in replies (STYLE, rules.md §7)"
condition: ["(?<![`\"'「『（(\\[])—(?![`\"'」』）)\\]])"]
scope: "text"
repeatMode: always
interruptMode: always
---

No em-dashes. Use a comma, a colon, parentheses, or a period instead. This applies to every reply, including code comments and docs you write. Quoting the character back, inside backticks or quotation marks, is not a use.
