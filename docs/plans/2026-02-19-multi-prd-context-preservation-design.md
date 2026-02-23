# Multi-PRD Context Preservation Design

**Date**: 2026-02-19
**Problem**: In multi-PRD mode (4-6 PRDs), the PM Lead exhausts its context window during Round 4 (writing) and Round 5 (verification). Single-PRD mode works fine — the problem is specific to multi-PRD sessions.
**Solution**: Writing briefs + fresh Task subagents per PRD for writing and verification.

---

## Root Cause

The PM Lead accumulates context across Rounds 0-3 (orchestration, debate monitoring, human arbitration). By Round 4, it must simultaneously hold:
- The PRD template structure
- Each PRD's original source document
- Filtered findings, debate outcomes, and human decisions per PRD
- The output PRD being written

For 4-6 PRDs this exceeds the context window. The PM Lead either loses earlier PRD details or produces degraded output for later PRDs.

## Design

### Scope

- **Multi-PRD mode only** — single-PRD mode is unchanged
- **Rounds 4 and 5 only** — Rounds 0-3 work fine (teammates carry their own context)
- **1 file modified**: `references/ceremony-flow.md`

### Component 1: Writing Brief (New Artifact)

After Round 3 and before spawning writers, the PM Lead creates one writing brief per PRD at `round-3/writing-brief-[prd-slug].md`. This is written while the PM Lead still has full context from Rounds 0-3.

**Structure:**

```markdown
# Writing Brief — [PRD Title] ([prd-slug])

## Source Document
File: input/[prd-slug].md
Classification: [raw_idea | draft_spec | near_final_prd]
Calibration: [deep | standard | light]

## Feature Inventory (this PRD only)
[Filtered subset from round-1/feature-inventory-validated.md — only FI-IDs
belonging to this PRD (FI-P{N}-XXX)]

## Relevant Issue Register Entries
[Filtered from round-1/issue-register.md — only issues that reference
this PRD slug or apply cross-PRD]

## Human Decisions Affecting This PRD
[Filtered from round-3/human-decisions.md]

## Amendments & New Requirements
[Any new requirements, scope changes, or additional context the human
provided during Round 3 that weren't in the original document.
Include the exact human input and how it affects this PRD.]

## Debate Outcomes Affecting This PRD
[One-line summary per relevant debate: "Debate NN: [RESOLVED|ESCALATED] — [outcome]"
with file paths for the writer to read if it needs full detail]

## Archivist Flags
[Features at risk for this PRD from round-1/review-archivist.md]

## Implementation Constraints
[Constraints from Skeptic + Scoper findings relevant to this PRD]

## Cross-PRD Dependencies (related mode only)
[What this PRD needs from other PRDs, what other PRDs need from this one]
```

**Key principle**: The writing brief is a curated summary (~50-150 lines), not a copy. High-signal, dense, filtered to one PRD.

### Component 2: Writer Subagent (Round 4)

Instead of the PM Lead writing all PRDs, spawn one `Task(subagent_type="general-purpose")` per PRD.

**Protocol:**

1. PM Lead writes all writing briefs (still within Round 3's context)
2. For each PRD, spawn a writer subagent with this prompt:

```
PRD WRITER ASSIGNMENT: [PRD Title]

WORKSPACE: .prd-council/[slug]/

YOUR JOB: Write a complete draft PRD for [PRD Title] following
the template structure exactly.

FILES TO READ (in this order):
1. input/[prd-slug].md — the original source document
2. round-3/writing-brief-[prd-slug].md — curated context from the council
3. references/prd-template.md — the output structure to follow

OPTIONAL (read if the writing brief references specific debates):
4. round-2/debate-NN-*.md — full debate files for nuance

OUTPUT: Write the complete draft PRD to:
  round-4/draft-[prd-slug]-prd.md

WRITING RULES:
[EMBED the writing checklist from ceremony-flow.md §Round 4]

WHEN DONE: The file on disk is your deliverable. Write it completely
before stopping — partial files are useless.
```

3. PM Lead reads completed drafts, assembles `round-4/draft-prd-bundle.md`
4. Proceed to stress test (unchanged)

**Why Task subagents, not teammates**: Writers don't need inter-agent communication. They read files, write output. Task subagents are simpler and cheaper.

### Component 3: Verifier Subagent (Round 5)

Same pattern for the Decomposition Readiness Checklist — one verifier subagent per PRD.

**Protocol:**

1. PM Lead spawns verifier subagents after stress test fixes:

```
PRD VERIFIER ASSIGNMENT: [PRD Title]

WORKSPACE: .prd-council/[slug]/

YOUR JOB: Run the Decomposition Readiness Checklist against this PRD
and report pass/partial/fail for each item.

FILES TO READ:
1. round-4/draft-[prd-slug]-prd.md — the draft PRD to verify
2. round-1/issue-register.md — check for open BLOCKERs
3. round-4/traceability-matrix.md — check for UNACCOUNTED items
4. round-3/human-decisions.md — verify deferral approvals

CHECKLIST: [EMBED the 15-item checklist from ceremony-flow.md §Round 5]

OUTPUT: Write results to round-5/checklist-[prd-slug].md
Format per item:
- ✅ Pass: [evidence]
- ⚠️ Partial: [what's weak]
- ❌ Fail: [what's missing — specific section/requirement]
```

2. PM Lead reads all checklist files, fixes ❌ items, assembles finals

### PM Lead Role in Multi-PRD (After This Change)

The PM Lead becomes a pure orchestrator in Rounds 4-5:

| Round | PM Lead Does | Subagents Do |
|-------|-------------|-------------|
| 4 | Write briefs, spawn writers, assemble bundle, orchestrate stress test | Write individual draft PRDs |
| 5 | Spawn verifiers, read results, fix failures, assemble finals, present delivery | Run checklist per PRD |

The PM Lead never holds the full content of multiple PRDs simultaneously.

---

## What Doesn't Change

- Single-PRD mode (PM Lead writes the draft itself)
- Rounds 0-3 (all modes)
- Stress test protocol (teammates still stress-test the bundle)
- Team cleanup protocol
- The Archivist's traceability verification (still a teammate stress test)

## Workspace Tree Addition

Multi-PRD workspace gains:
```
round-3/
  writing-brief-[prd-slug].md    ← NEW (one per PRD)
round-5/
  checklist-[prd-slug].md        ← NEW (one per PRD)
```
