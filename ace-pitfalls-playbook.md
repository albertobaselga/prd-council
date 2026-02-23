# ACE Pitfalls Playbook

<!--
This playbook tracks mistakes to avoid in this workspace.
Claude reads this before each prompt to avoid repeating errors.
Reference entry IDs like [pit-001] when avoiding a pitfall.

Format:
## [pit-XXX] YYYY-MM-DD | helpful=N
**Context:** When this can happen
**Pitfall:** What went wrong
**Consequence:** Impact
**Prevention:** How to avoid
---
-->


## [pit-002] 2026-02-19 | helpful=0
**Context:** When designing multi-agent review systems where each agent challenges, critiques, or simplifies
**Pitfall:** All agents sharing the same directional bias (cut/improve) with zero agents mandated to preserve original scope
**Consequence:** Silent feature drops across 12 PRDs — the council unanimously agreed to remove features because no agent's role was to defend them
**Prevention:** Ensure agent mandates include at least one role with explicit preservation/traceability responsibility whose job is to flag removals, not approve them
---

## [pit-003] 2026-02-19 | helpful=0
**Context:** When a new component produces artifacts with different names than what earlier drafts or related components assumed (e.g., agent writes traceability-matrix.md but workspace trees still list stress-archivist.md)
**Pitfall:** Artifact name evolution during implementation leaves stale references in workspace trees, delivery summaries, and cross-document links
**Consequence:** Agents follow workspace tree declarations literally — a stale filename causes them to create the wrong file or fail to find the correct output
**Prevention:** After renaming or finalizing artifact outputs, grep all skill documents for the old name and update workspace trees, delivery sections, and any file-path references in one pass
---

## [pit-004] 2026-02-19 | helpful=0
**Context:** When a multi-phase pipeline has a prerequisite artifact gate (e.g., writing briefs must exist before the writing phase begins)
**Pitfall:** The absence of the prerequisite artifact is silent — the next phase proceeds with whatever partial context it can scrape together, producing degraded output rather than failing loudly
**Consequence:** Writers operated without curated council context, leading to PRDs that missed accumulated decisions and amendments from earlier rounds
**Prevention:** Add an explicit guard at phase boundaries that checks for required input artifacts and fails fast with a diagnostic message rather than allowing degraded execution
---

## [pit-005] 2026-02-19 | helpful=0
**Context:** When writer subagents receive council feedback alongside original requirements and are told to 'incorporate' feedback
**Pitfall:** Without an explicit anti-amendment rule, writers treat council suggestions as mandatory changes and rewrite sections beyond their mandate, drifting from the original intent
**Consequence:** PRD content gets silently rewritten during the writing phase — the council's role was to advise, but writers interpreted feedback as direct edit instructions
**Prevention:** Add an explicit anti-amendment rule to both the orchestrator prompt and each writer subagent prompt: writers must follow the writing brief as-is, not re-interpret or amend council feedback independently
---
