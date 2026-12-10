---
name: frontier-map
description: Navigate multi-session exploration or implementation on the issue tracker as a dynamic frontier map with lightweight child issues.
disable-model-invocation: true
---

# Frontier Map

A domain-agnostic guide rope for work that exceeds one agent session: one low-resolution **map** issue paired with lightweight **child** issues for only the immediate actionable frontier.

## Invariants

- **One map, one phase**: each map serves a single `Destination` and phase (exploration maps produce direction consensus; implementation maps execute an existing Decision Record). Keep exploration and implementation on separate maps.
- **Immediate frontier only**: create child issues exclusively for nodes actionable now. Hold downstream or contingent work in `## Not yet specified` (the **fog of war**) with unlock conditions.
- **Low-resolution index**: the map holds summaries and links; details live in child issues.
- **Issue tracker**: use the repo's configured issue tracker conventions (create, read, sub-issue link, claim, comment, close). If unconfigured, ask the user to run `/setup-matt-pocock-skills`. Prefix root map titles with `[Exploration Map]` or `[Implementation Map]`.

## Map body

```markdown
## Destination

<What reaching the end of this map looks like.>

## Notes

<Skills every child session loads (e.g. `design-direction` or `interactive-implement`) and standing references (for implementation maps, link the authoritative Decision Record).>

## Done so far

- [<closed child title or checkpoint>](link): <one-line gist>

## Not yet specified

- <fog area>: <what unlocks it or what remains unclear>

## Out of scope

- <excluded area>: <brief reason>
```

## Mode 1: Chart a map

1. Establish `Destination`, phase, and `## Notes`. For an implementation map, require an existing Decision Record; if absent, stop and ask the user to run `/record-decisions` first. Load the phase's domain skill (`design-direction` or `interactive-implement`) for its slicing criteria. When starting mid-work from an existing checkpoint, record completed progress under `## Done so far`.
2. Identify only the immediate actionable child issues and capture remaining in-scope areas in `## Not yet specified`.
3. Present the proposed map and immediate children for user confirmation, then publish the map and link its direct children on the issue tracker. Stop after charting unless the user asks to start a child immediately.

## Mode 2: Advance a map

Work at most one child issue per session.

1. **Orient**: read the map body and list open children. Pick the user-named child or propose the highest-leverage unclaimed child.
2. **Claim and load**: claim the child before starting work. Load every skill and reference in `## Notes`; zoom into closed children only on demand.
3. **Execute**: work the child using the mounted domain skill. If context crowds before finishing, stop at a clean checkpoint, post a concise resume comment on the child, and leave it open.
4. **Reconcile and close**: once the child is resolved, evaluate the result against `## Destination`, `## Not yet specified`, and the mounted skill's stopping line:
   - Admit newly unlocked fog items only when within this map's phase/stopping boundary and prerequisites are settled now.
   - Revise, merge, or retire children whose premises changed. Mark superseded resolutions in Done so far and link their replacements.
   - Classify newly surfaced blind spots (actionable now → candidate child; downstream → fog; outside scope → `Out of scope`).
   Present the child resolution summary and proposed map updates (or completion verdict) for human confirmation. After confirmation, post the resolution comment, close the child, append a one-line gist + link to `## Done so far`, and apply the confirmed map updates.

## Completion gate

A map is complete only when **open children = 0**, **`## Not yet specified` is empty** (every fog item resolved, ruled out of scope, or explicitly deferred), and the **human confirms** `Destination` is reached.
