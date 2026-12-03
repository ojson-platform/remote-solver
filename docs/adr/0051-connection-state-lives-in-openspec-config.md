---
status: accepted
---

# Connection state lives in openspec config

`sdd.questions` in `openspec/config.yaml` is the list of what init has not closed. A line there means the service is still connecting. Design copies each line into `## Open decisions` and does not publish. The key is removed when the last line is answered. `sdd.commit-message` is the commit subject form. Publish reads that key. A `<what changed>` in the value is what this commit changed. The key is absent and `questions` is absent: the subject is `#<issue>: <what changed>`. The command still writes the body line `#<issue>`.

An `initializing` flag was rejected: it can say the service is connected while a question remains. Leaving the questions in the `AGENTS.md` block was rejected: the block is prose, and the commands already moved to `sdd.testenv`. ADR 0013 still holds that the repository owns the subject and the pull request title stays `#<issue>: <what changed>`. The lookup is this key, not a search of `CONTRIBUTING`, `AGENTS.md`, or commitlint.
