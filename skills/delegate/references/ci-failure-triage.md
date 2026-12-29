# Real CI failure triage

Controller workflow for turning failing GitHub Actions runs into an executor gap round. Local equivalents of workflow commands do not cover the full OS/cross/SAST matrix, so the task is not done until the real checks are green.

## Procedure

1. List real runs: `gh run list --limit 12`. For every failing run, get job verdicts with `gh run view <run-id>`, then redirect `gh run view <run-id> --log-failed` to a scratch file and grep the first `error`, `FAILED`, or `panicked` lines; do not skim only the tail of a long linker log.
2. Compare with the last run on the base commit to separate pre-existing template failures from regressions.
3. Record each root cause with `path:line` and the failing job in `STATE.md` `## Findings`. Dispatch one executor gap round carrying the established causes so it implements rather than re-investigates, then re-run local required checks, push, and re-check real CI. Repeat until all real checks pass.
4. A `gh` 401 is a setup fix (`gh auth refresh -h github.com`), not a reason to conclude CI is unverifiable.

## Cross-platform pitfalls

- `[build] warnings = "deny"` plus a `build.rs` emitting `cargo:warning` for optional local setup (e.g. git hook activation) breaks cross-compile containers where `git config` cannot write; optional setup must fail silently.
- Windows tests must not shell out to Unix utilities (`cat`, etc.) via `cmd /C`; use a Windows-native command and assert each behavior (stdin forwarding, env propagation) separately instead of weakening the assertion.
- `reqwest::Error::is_connect()` can be false on Windows for `WSAECONNREFUSED`; classify connect errors by walking the error source chain for `std::io::Error` with `ConnectionRefused` or raw OS 10061 / 111 so retry semantics match Unix and the Python reference.
- `codeql-action@v4` needs `actions: read` alongside `contents: read` and `security-events: write`; without it analysis fails with 403 on `GET /rest/actions/workflow-runs`.
