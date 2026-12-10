---
name: design-direction
description: Design product (including UI) and engineering architecture before implementation. Use for feature or system direction design, or a frontier-map exploration child.
---

# Design Direction

Settle direction-level product and architectural decisions before production code starts.

## Decision boundary

- **Resolve now**: choices whose wrong answer causes major rework—product intent, user mental model, UI structure, module ownership, lifecycles, data flow, key interfaces, and external constraints.
- **Defer to implementation**: local code structure, private helpers, and internal trade-offs that preserve product behavior and architecture. Stop drilling once a branch crosses into implementation details.
- **Verify early**: whenever a technical or platform unknown could invalidate direction during either gate, test it immediately with `research` or `prototype`.

## Two-gate process

### Gate 1: Product design (including UI)

- For bug fixes or pure technical refactors with fixed behavior, propose skipping Gate 1 and wait for user confirmation before entering Gate 2.
- Read relevant repo docs, then call `grilling` and `domain-modeling` to explore the user problem: scenarios, mental models, workflows, product scope, non-goals, feedback, recovery, and overall experience.
- For visual or interaction changes, align through UI prototypes reviewed as a coherent whole (suggest `/handoff` to a dedicated prototype session when helpful).
- **Gate 1 done**: product frontier is empty, UX unknowns are resolved, and required UI prototypes are confirmed. Summarize agreed product decisions (and approved UI prototype refs) in a standalone turn and obtain human confirmation before Gate 2.

### Gate 2: Engineering architecture

- Derive architecture from the confirmed product design, codebase, and repo docs.
- Call `grilling` and `domain-modeling` (plus `codebase-design` when module seams warrant deeper analysis) to settle module responsibilities, state ownership, lifecycles, data flow, interfaces, constraints, and consequential technical choices.
- **Gate 2 done**: architectural frontier is empty, direction-threatening feasibility risks are verified, and remaining choices belong to implementation. Summarize agreed architectural decisions in a standalone turn and obtain human confirmation.

## Multi-session exploration

When working an exploration `frontier-map`:

- Slice child issues by unresolved direction uncertainties or feasibility experiments.
- Admit only direction-level items when reconciling the map.
- Once both gates close across the map, suggest `/record-decisions` to preserve the consolidated consensus.
