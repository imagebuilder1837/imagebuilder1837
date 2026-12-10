---
name: record-decisions
description: Record human-approved design decisions on the issue tracker, or append new behavioral decisions reached during implementation.
---

# Record Decisions

Transcribe human-approved design consensus faithfully as the authoritative design record.

## Create a Decision Record

Create a new record only on explicit user request.

1. **Gather sources**: read the active conversation, approved UI prototype refs, research notes, or the closed children of a completed exploration `frontier-map` (always synthesize a standalone record linking the map and relevant children).
2. **Draft**: title with prefix `[Decision]`, keeping only decisions confirmed by the human (following the approval semantics in global instructions) and including only sections with real consensus:
   - **Product Design**: agreed user intent, workflows, scope, and non-goals.
   - **Approved UI Prototypes**: exact approved branch/commit refs as binding visual authority.
   - **Engineering Architecture**: agreed module responsibilities, interfaces, data flow, and constraints.
   - **Sources**: links to the exploration map, key child issues, or research artifacts.
3. **Confirm and publish**: present the draft for human confirmation, then publish to the repo's issue tracker (if unconfigured, ask the user to run `/setup-matt-pocock-skills`).

## Append during implementation

Within an active implementation workflow, append a comment to the active Decision Record for newly agreed external behavior/contract changes or direction revisions. State the decision, rationale, and any earlier decision it supersedes.
