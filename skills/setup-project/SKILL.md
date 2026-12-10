---
name: setup-project
description: Layer personal project documentation and issue-workflow conventions onto a repo's instruction file alongside Matt Pocock's setup.
disable-model-invocation: true
---

# Setup Project

## Process

1. **Inspect**: locate the repo's instruction file (`AGENTS.md` or `CLAUDE.md`) and verify Matt Pocock's `## Agent skills` setup is configured.
2. **Require Matt Setup**: if Matt Setup is missing, stop and ask the user to run `/setup-matt-pocock-skills` first, then re-run `/setup-project`.
3. **Confirm and merge**: read [`PROJECT-AGENTS.md`](PROJECT-AGENTS.md) and show the sections to merge into the repo's instruction file. After confirmation, insert or update matching sections in place while preserving existing project rules and `## Agent skills`.
4. **Verify**: check the updated file for duplicate sections, conflicting rules, or broken references, and report what changed.
