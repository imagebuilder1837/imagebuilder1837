---
name: interactive-implement
description: Implement agreed designs interactively with the human. Use when coding from a Decision Record, an agreed design, or an implementation frontier-map child.
---

# Interactive Implement

Execute agreed designs in partnership with the human: autonomous on facts and routine code, interactive on consequential implementation choices.

## Orient

- Load design authority: active Decision Record (body and comments) plus approved UI prototype refs when present, or the current conversation's confirmed consensus.
- When working a `frontier-map` child, take work-package scope from the child issue and design authority solely from the Decision Record.
- Explore the codebase and relevant repo docs.

## Implement interactively

- Investigate facts independently and handle routine choices (project conventions, settled behavior, equivalent local implementations) autonomously.
- **Pause and grill**: call `grilling` before proceeding with affected work when real code surfaces an unresolved choice with meaningful impact:
  1. User-observable behavior, UX, or edge-case semantics left open by the design authority;
  2. A substantive engineering trade-off whose rationale merits an explanatory comment.
- **Direction conflicts** (rare fallback—direction risks belong in design): if real code or platform constraints contradict an agreed decision, pause affected work, state the conflict and rework impact, and resolve the revised direction with the human first.

## Preserve decisions

Split newly agreed implementation choices by impact:

- **External behavior, UX, contracts, or direction revisions**: append a comment to the active Decision Record via `record-decisions` (plus a nearby code comment if helpful).
- **Internal implementation trade-offs**: leave a concise nearby code comment explaining why this choice was intentionally made; escalate enduring architectural choices to an ADR via `domain-modeling`.

## Verify and finish

- Keep permanent automated tests lean and focused on lasting behavioral regressions; skip automated tests for presentation-oriented UI (left for human runtime acceptance).
- **Done when**: agreed scope is implemented, existing checks/builds pass, newly settled decisions are preserved (Decision Record comment or code comment), and any UI changes are ready for human runtime verification.

## Escalate when context crowds

When remaining work exceeds the current session, follow **authority before progress**:

1. Stop at a clean checkpoint and append any newly settled behavioral decisions.
2. If no Decision Record exists yet, suggest running `/record-decisions` in the current session while planning context is live.
3. Suggest escalating to an implementation `/frontier-map` anchored at the current checkpoint (suggest `/handoff` first if context is already crowded).

## Slicing work packages (for implementation maps)

When charting or reconciling an implementation `frontier-map`:

- Group work by module cohesion, dependencies, and single-session capacity, preserving coherent UI experience intact.
- Scope child issues to objective, work boundary, and verifiable checkpoint, referencing the Decision Record as design authority.
