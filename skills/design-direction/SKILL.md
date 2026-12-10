---
name: design-direction
description: Design product (including UI) and engineering architecture before implementation. Use for feature or system direction design, or a frontier-map exploration child.
---

# Design Direction

Settle direction-level product and architectural decisions before production code starts.

## Decision boundary

- **Resolve now**: choices whose wrong answer causes major rework—product intent, UI structure, architectural ownership, interfaces, and external constraints.
- **Defer to implementation**: local code structure, private helpers, and internal trade-offs that preserve product behavior and architecture. Stop drilling once a branch crosses into implementation details.
- **Verify early**: whenever a technical or platform unknown could invalidate direction, test it immediately with `research` or `prototype`.

## Perspectives

### Product design (including UI)

- Read relevant repo docs, then call `grilling` and `domain-modeling` to explore the user problem and viable solution alternatives: scenarios, mental models, workflows, product scope, non-goals, feedback, recovery, and overall experience.
- For visual or interaction changes, align through UI prototypes reviewed as a coherent whole (suggest `/handoff` to a dedicated prototype session when helpful).
- **Done when**: product frontier is empty, UX unknowns are resolved, and required UI prototypes are confirmed.

### Engineering architecture

- Derive architecture from the confirmed product design, codebase, and repo docs.
- Call `grilling` and `domain-modeling` (plus `codebase-design` when module seams warrant deeper analysis) to settle module responsibilities, state ownership, lifecycles, data flow, interfaces, constraints, and consequential technical choices.
- **Done when**: architectural frontier is empty, direction-threatening feasibility risks are verified, and remaining choices belong to implementation.

## Session modes

- **Single session**: complete Product design and obtain human confirmation of its summary (including approved UI prototype refs) before entering Engineering architecture, then confirm Engineering architecture upon completion. When product behavior is fixed (e.g. bug fixes or pure refactors), enter Engineering architecture directly; clarify ambiguous product scope in `grilling`.
- **Multi-session (`frontier-map`)**: work only the claimed child's scope using the relevant perspective. Order the two phases at the map level—chart product children first while holding architecture in `Not yet specified`, then graduate architecture children once product direction settles in `Done so far`. Slice children by unresolved direction uncertainties or feasibility experiments, admit only direction-level items when reconciling, and suggest `/record-decisions` once the map closes.
