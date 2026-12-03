---
status: accepted
---

# Verification commands are read from sdd.testenv

`sdd.testenv` in `openspec/config.yaml` names the one-file command (`single`), the layer command (`layer`), the type check (`type-check`), the trace line (`trace`), and the test path (`test-path`). `test-listed` true means the directory list already includes a new test file. Design copies those keys into `## Verification boundary`. A missing `single` or `layer` is an open decision. The person fills `sdd.testenv`. The step does not search CI and does not read the commands from `AGENTS.md`.

ADR 0051 holds the open questions of init, under `sdd.questions`. ADR 0024 still holds: later steps run the boundary and do not search.

Leaving the commands in the block was rejected: the block is prose, and a chat copies a sentence that is not the command. Searching the repository again was rejected: a missing command becomes a guess.
