---
name: no-agent-artifacts
description: "Agent scratch artifacts must not be created inside a repo"
condition: ["(HANDOFF-NOTES|PROGRESS-LOG|SCRATCH|DRAFT-NOTES|AGENT-NOTES)[-A-Za-z0-9_]*\\.md"]
scope: ["tool:bash", "tool:write(*.md)", "tool:edit(*.md)"]
---

Agent artifacts live in the task state directory (rules.md §2, §8), not in a repo. A file the user explicitly asked for is not an artifact; keep it.
