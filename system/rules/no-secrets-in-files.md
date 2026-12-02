---
name: no-secrets-in-files
description: "Never write a real credential value into a tracked file"
condition: ["(?i)(password|passwd|secret|token|api[_-]?key|access[_-]?key|private[_-]?key)\\s*[:=]\\s*['\\\"]?(?!(\\$\\{|<|\\[|your[_-]|placeholder|example|redacted|xxx|\\*{3}|change[_-]?me|TODO)[^\\s'\\\"]*)[A-Za-z0-9_\\-+/]{12,}"]
scope: ["tool:write(*.md)", "tool:write(*.yml)", "tool:write(*.yaml)", "tool:write(*.env)", "tool:write(*.json)", "tool:edit(*.md)", "tool:edit(*.yml)", "tool:edit(*.yaml)", "tool:edit(*.env)", "tool:edit(*.json)"]
---

Never record a real credential in a repo file (rules.md §8.5). Reference it by name; placeholders and env-var reads are fine.
