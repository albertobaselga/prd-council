# ACE Strategies Playbook

<!--
This playbook accumulates successful strategies for this workspace.
Claude reads this before each prompt to learn from past successes.
Reference entry IDs like [strat-001] when a strategy helps.

Format:
## [strat-XXX] YYYY-MM-DD | helpful=N
**Context:** When this applies
**Strategy:** What to do
**Outcome:** Expected result
---
-->


## [strat-002] 2026-02-19 | helpful=0
**Context:** When a multi-agent review system (PRD council) systematically drops features because all agents are biased toward cutting/simplifying
**Strategy:** Add a structurally counter-balancing agent (The Archivist) with an explicit preservation mandate, plus a Feature Inventory gate at start and Traceability Verification gate at end
**Outcome:** Forces accountability for every original feature — drops must be explicitly justified and escalated to the human, preventing silent omissions
---

## [strat-003] 2026-02-19 | helpful=0
**Context:** When making cross-cutting changes that touch every phase of a multi-step ceremony or pipeline (e.g., adding an agent to all 6 rounds)
**Strategy:** Request code review immediately after implementation — cross-cutting changes have disproportionately high integration-error rates (7 issues found here, all at integration seams, not logic bugs)
**Outcome:** Catches artifact naming mismatches, column inconsistencies, and document cross-reference gaps before they confuse agents at runtime
---

## [strat-004] 2026-02-19 | helpful=0
**Context:** When delegating complex writing tasks (PRDs, specs) to subagents that need accumulated context from earlier rounds of debate/review
**Strategy:** Create a structured 'writing brief' artifact that distills all relevant context (decisions, requirements, amendments, cross-references) into a self-contained document, rather than passing raw conversation history or relying on the orchestrator's memory
**Outcome:** Each writer subagent gets a clean context window with exactly the information it needs — no context overflow, no lost decisions, and the brief itself becomes a reviewable artifact that catches omissions before writing begins
---

## [strat-005] 2026-02-19 | helpful=0
**Context:** When solving a context-overflow problem in one phase of a multi-phase pipeline (e.g., writing phase), check all downstream phases for the same issue
**Strategy:** After identifying that Round 4 (writing) needed subagent delegation, proactively extend the same pattern to Round 5 (verification/checklist) — both phases scale linearly with PRD count and exhaust the orchestrator's context the same way
**Outcome:** Prevents discovering the identical problem again in the next phase after shipping a partial fix — the verifier subagent pattern was designed alongside the writer pattern rather than as a follow-up hotfix
---

## [strat-006] 2026-02-19 | helpful=0
**Context:** When a prescribed skill workflow (e.g., subagent-driven-development with per-task subagents + two-stage review) targets code changes, but the actual tasks are all markdown/documentation edits
**Strategy:** Adapt the skill's overhead to task complexity — execute documentation edits directly in the orchestrator instead of spawning subagents, then run a single final review pass rather than per-task two-stage reviews
**Outcome:** Avoids 5x subagent spawn overhead + 10x review cycles for simple text edits while still catching integration issues via the final review — the session completed all 5 tasks with commits between each, maintaining auditability without the ceremony
---
