---
name: improve-product-design
description: Audit a product's experience against its distilled design philosophy, write a standalone Markdown report, and persist clarified product knowledge.
disable-model-invocation: true
---

# Improve Product Design

## Process

### 1. Distill and align philosophy

- **Scope**: take the feature, flow, or pain point the user named (including seams with adjacent journeys); otherwise cover the whole product across both stable and recently changed user-facing surfaces.
- **Gather**: rely solely on static inspection of source code and docs. Read the repo's relevant product documentation, glossary, and ADRs in the main session, and dispatch a fresh-context explorer sub-agent to map user-facing surfaces (docs, views/routes, CLI flags, settings and defaults, copy/errors, core journeys) and check `git log` for evolution and drift signals.
- **Align**: present the distilled philosophy—positioning, mental model, core principles, explicit non-goals, and any doc-vs-reality gaps, drift, or internal tensions—and wait for the user to confirm or correct it before entering step 2.
- **Persist current reality**: when confirmed philosophy is missing from or drifts from the repo's product documentation, offer to create or update it (following existing repo layout or project conventions) and invoke `domain-modeling` for newly clarified concepts or terminology. Write only after user confirmation.

### 2. Audit and write report

- **Audit**: dispatch a single fresh-context auditor sub-agent, pasting the confirmed philosophy, all six lenses (with the override rule), the scope, the factual user-surface map from step 1 (omitting subjective impressions), and any existing glossary/ADRs. Have it statically inspect code and docs across all six lenses and return concrete, evidence-backed findings.
- **Curate**: keep only high-signal findings worth acting on—skip lenses with nothing real to flag. Surface an ADR conflict only when real user friction justifies revisiting it.
- **Write report**: write a standalone Markdown file in the OS temp directory (`$TMPDIR`, falling back to `/tmp`) at `<tmpdir>/product-design-review-<repo>-<timestamp>.md` following `## Report format`, in the user's conversation language.
- **Present index**: reply in chat with a compact index (`ID` · title · strength & lens · one-line core issue) and the absolute report path.

### 3. Persist feedback and hand off

- **Capture rejections and clarifications**: if the user clarifies a design tension, flags a false positive, or rejects a finding for a load-bearing reason, offer to record that priority, boundary, or non-goal in the repo's product documentation, or invoke `domain-modeling` for clarified terms or an ADR. Write only after user confirmation.
- **Hand off**: suggest `/design-direction` (referencing the report path) to explore and design whichever findings the user wants to improve.

## Lenses

Use six orthogonal lenses. **Philosophy & Boundary** is authoritative and overrides the five universal heuristics whenever the product intentionally chooses a different trade-off.

1. **Philosophy & Boundary** _(authoritative)_: whether behavior, defaults, or scope contradict the product's positioning, principles, or explicit non-goals—including drift across docs, history, and current implementation, and concrete cases where two product commitments collide (surface these as design tensions for human clarification).
2. **Conceptual & Behavioral Consistency**: whether core concepts are crisp and non-overlapping, terminology matches the underlying concept, and rules learned in one context hold in another.
3. **Journey Coherence**: whether individually reasonable features compose into a smooth end-to-end task with clear feedback and recovery paths, without dead ends.
4. **Abstraction Leakage**: whether internal implementation details, data structures, or technical constraints leak onto the user.
5. **Complexity Budget**: whether a feature, setting, or branch costs more cognitive load than its real scenario value earns (product-level deletion test).
6. **Cohesion & Composability**: whether features reinforce each other and combine naturally rather than accumulating isolated special cases.

## Report format

```markdown
# Product Design Review: <repo>

- **Date**: YYYY-MM-DD
- **Scope**: <whole product | focused area>

## Confirmed Product Philosophy

<Concise positioning, mental model, design principles, and explicit non-goals; note whether repo docs were updated.>

## Findings

Order by recommendation strength: `Strong`, `Worth exploring`.

### F1: <Short issue title>
- **Strength & Lens**: `<Strong | Worth exploring>` · `<Philosophy & Boundary | Heuristic: <Lens>>`
- **Evidence**: <code/doc refs and the user-facing behavior they establish>
- **Problem**: <1–2 sentences: the specific principle/non-goal or colliding commitments (for Philosophy & Boundary), the incoherence, and its user impact>
- **Direction**: <1–2 sentences stating improvement direction, or the trade-off to clarify, only>
- **ADR conflict** _(only if applicable)_: <ADR ref and rationale>

## Top Recommendation

<Which finding to tackle first and why.>
```
