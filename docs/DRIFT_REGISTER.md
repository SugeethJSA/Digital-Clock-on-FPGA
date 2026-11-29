# Docs drift register

Expectations are checked against the source files at the current HEAD, not against README prose.

| D-ID | Scope | Files owned | Expectation |
|---|---|---|---|
| DOC-001 | Beginner build guide: vocabulary, full Quartus walkthrough, code walkthrough, programming and troubleshooting | `CREATE.md` | Every setting, pin and code claim matches `top.v` and the project files inside `Digital_Clock.zip` (`top.qpf`, `top.qsf`, `top.cdf`); board-level meaning not present in the code is labeled as needing board-manual confirmation; no stubs or invented values. |
