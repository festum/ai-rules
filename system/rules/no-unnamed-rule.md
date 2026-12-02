---
name: no-unnamed-rule
description: "TTSR rule names are always negative: no-<the forbidden thing>"
condition: ["name:\\s+(?:commit-must|schema-gate|datamodel-gate|destructive-git|push-auth|pr-write-auth|remote-delete-auth|windowed-read|blocked-format)"]
scope: ["tool:write(**/rules/*.md)", "tool:edit(**/rules/*.md)"]
repeatMode: always
interruptMode: always
---

A TTSR rule name states the forbidden thing in negative form: `no-<thing>`, lowercase kebab-case, e.g. `no-unauthorized-push`, `no-unsigned-commit`, `no-trivial-test`. The file name matches the `name` field. The `condition` matches the violation, so the name reads as what it catches. Never name a rule after the desired behavior (`commit-must-be-signed`) or after a mechanism (`git-push-auth`, `windowed-read`).
