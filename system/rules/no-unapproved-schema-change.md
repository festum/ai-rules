---
name: no-unapproved-schema-change
description: "Schema and data-model changes need explicit approval"
condition: ["\\bpsql\\b[^\\n]*\\b(ALTER|CREATE|DROP)\\s+(TABLE|INDEX|SCHEMA)\\b", "\\b(ALTER|CREATE|DROP)\\s+(TABLE|INDEX)\\s+[A-Za-z_]"]
scope: "tool:bash"
---

Schema change is a gate (rules.md §1.2). Run it when the current message explicitly authorizes this schema change and names its scope; otherwise print the statement and stop.
