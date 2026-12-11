---
name: setup-project
description: Layer personal project documentation and issue-workflow conventions onto a repo's instruction file.
disable-model-invocation: true
---

# Setup Project

## Process

1. **Inspect**: locate `AGENTS.md` or `CLAUDE.md` and check for `## Agent skills`. If missing, stop and ask the user to run `/setup-matt-pocock-skills` first.
2. **Confirm and merge**: read [`PROJECT-AGENTS.md`](PROJECT-AGENTS.md) and show the sections to merge. After confirmation, insert or update matching sections in place while preserving existing rules.
3. **Verify**: check the updated file for duplicate sections, conflicting rules, or broken references, and report what changed.
