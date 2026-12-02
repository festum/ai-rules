---
name: no-unsigned-commit
description: "Every commit must be signed; repair signing instead of skipping it"
condition: ["\\bgit\\b[^\\n]*\\bcommit\\b[^\\n]*(?<!\\w)--no-gpg-sign\\b", "\\bgit\\s+-c\\s+commit\\.gpgsign\\s*=\\s*(?i:false|no|0|off)\\b", "\\bgit\\s+config\\b[^\\n]*\\bcommit\\.gpgsign\\s+(?i:false|no|0|off)\\b"]
scope: "tool:bash"
repeatMode: always
interruptMode: always
---

Every commit is signed (git-commit §7). Never disable signing to get a commit through. When signing fails, find and fix the cause, then retry: `git config --get gpg.format`, `user.signingkey`, `gpg.program`, whether the key exists and is unlocked, and that `gpg.ssh.allowedSignersFile` lists the signer. Report what failed and how it was repaired.
