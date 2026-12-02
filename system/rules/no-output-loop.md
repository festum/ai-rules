---
name: no-output-loop
description: "No restating the prompt or earlier text"
condition: ["(?i)\\b(as (?:i|we) (?:mentioned|said|noted|stated) (?:above|earlier|before)|to reiterate|as stated (?:above|previously)|let me repeat)\\b"]
scope: "text"
repeatMode: always
interruptMode: always
---

Restating the prompt, a doc, or earlier text is a failure state (rules.md §5.5, sticky OUTPUT LOOPS). Answer directly.
