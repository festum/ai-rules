---
name: no-whole-file-read
description: "Read bounded sections; never stream whole files"
condition: ["(?:^|[;&|]\\s*)\\s*cat\\s+(?!--)[^\\n|;<]*\\.(?:go|py|ts|tsx|js|jsx|rs|java|kt|md|yml|yaml|json|toml|sh)\\s*(?:$|;|[^|]*$)", "\\bsed\\s+-n\\s+['\\\"]?1,\\s*[0-9]{3,}p"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Read bounded sections: locate with grep, then `sed -n 'A,Bp'` or the `read` tool with a range (rules.md §9). When the current message asks for the whole file, read it whole.
