# Multi-PRD Context Preservation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Prevent context window exhaustion in multi-PRD mode by delegating PRD writing (Round 4) and verification (Round 5) to fresh Task subagents, each with a curated writing brief.

**Architecture:** Add a writing brief artifact after Round 3, replace the multi-PRD writing protocol with per-PRD writer subagents, and add per-PRD verifier subagents for Round 5 checklist. Single-PRD mode unchanged.

**Tech Stack:** Markdown ceremony flow documentation (no code)

---

### Task 1: Add Writing Brief Protocol to Round 3

**Files:**
- Modify: `references/ceremony-flow.md:497-513` (end of Round 3, after "Human Response Handling")

**Context:** The writing brief is a new artifact created by the PM Lead after collecting all human decisions in Round 3 but before entering Round 4. It's only created in multi-PRD mode. It curates all council context into a per-PRD summary that a fresh writer subagent can consume.

**Step 1: Add the Writing Brief section**

Insert the following BEFORE the `---` that separates Round 3 from Round 4 (after line 512 "Record the new requirements in `round-3/human-decisions.md`."):

```markdown

### Writing Briefs (Multi-PRD Mode Only)

After collecting ALL human decisions and persisting them to disk, **before proceeding to Round 4**, the PM Lead creates one writing brief per PRD. This is done while the PM Lead still has full context from Rounds 0-3.

For each PRD in the inventory, write `round-3/writing-brief-[prd-slug].md`:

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

**Key principle**: The writing brief is a curated summary (~50-150 lines), not a copy. High-signal, dense, filtered to one PRD. The PM Lead's judgment about what matters is the value — a raw file dump defeats the purpose.

**Verify**: Both `round-3/human-decisions.md` AND all `round-3/writing-brief-[prd-slug].md` files MUST be on disk before entering Round 4.
```

**Step 2: Verify the edit**

Read `references/ceremony-flow.md` around line 512 to confirm the new section appears between "Human Response Handling" and the `---` before Round 4.

**Step 3: Commit**

```bash
git add references/ceremony-flow.md
git commit -m "feat(prd-council): add writing brief protocol to Round 3 for multi-PRD"
```

---

### Task 2: Replace Multi-PRD Writing Protocol in Round 4 with Writer Subagents

**Files:**
- Modify: `references/ceremony-flow.md:549-577` (the "#### Multi-PRD Writing Protocol" subsection)

**Context:** Currently the multi-PRD writing protocol tells the PM Lead to write all PRDs itself. We replace this with spawning one Task subagent per PRD. The single-PRD path (lines 531-547) stays unchanged.

**Step 1: Replace the Multi-PRD Writing Protocol**

Replace the entire `#### Multi-PRD Writing Protocol` subsection (lines 549-577) with:

```markdown
#### Multi-PRD Writing Protocol

When in multi-PRD mode (2+ input documents detected at Round 0), the PM Lead delegates writing to **fresh Task subagents** — one per PRD. This prevents context window exhaustion when processing 4-6+ PRDs.

**Prerequisites**: All `round-3/writing-brief-[prd-slug].md` files MUST exist (created at end of Round 3).

**Step 1 — Spawn one writer subagent per PRD** via `Task(subagent_type="general-purpose")`:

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
- Agent Brief (§1): Write the structured TL;DR FIRST — Build, For, Core Value, MVP Scope, Hard Boundaries, Key Constraints (reference TC/BC IDs). Keep under 10 lines.
- Every requirement MUST use the REQ block format: Priority (MUST/SHOULD/MAY), Rationale, Specification, Given/When/Then acceptance criteria, Depends On, Constraints references
- Every user flow MUST use the structured table format: Flow ID (FLOW-N), Trigger, Actor, Preconditions, Depends On, Happy Path table (with State Change column), Error Handling table (with Recovery Path column)
- Implementation Constraints (§5.4): Use constraints from the writing brief. Every constraint MUST have ID (TC-nn/BC-nn/CC-nn), Rationale, and Impact if Violated.
- Business Rules (§7): Each rule gets an ID (BR-nnn), description, Applies To, and concrete Example.
- Data Model (§9): Include Ownership column, explicit Cardinality with enforcement constraints, and Invariants as testable assertions.
- NFRs (§8): Every requirement MUST have a Requirement ID (NFR-nn), quantified Target, AND a Verification Method.
- Decision Log (§14): Compile decisions from the writing brief into the Decision Log table. This is a REQUIRED section.
- Glossary (§15): Every domain term includes a "Not To Be Confused With" disambiguation.
- Scope boundaries must explicitly list what's IN and what's OUT
- Use RFC 2119 language: "MUST", "SHOULD", "MAY" have specific meanings
- For related mode: add the Cross-PRD Dependencies section (see prd-template.md)
- Cross-references to other PRDs use: "Depends on: [other-prd-slug] Section X.Y"

WHEN DONE: The file on disk is your deliverable. Write it completely
before stopping — partial files are useless.
```

Writer subagents are Task subagents (not teammates) because they don't need inter-agent communication — they read files and write output. This is simpler and cheaper than spawning teammates.

**Step 2 — PM Lead assembles the bundle** after all writer subagents complete:

Write `round-4/draft-prd-bundle.md`:
```markdown
# Draft PRD Bundle

**PRDs in bundle**: [count]
**Relationship**: [independent | related]

## Bundle Index
| # | PRD | Slug |
|---|-----|------|
| 1 | [PRD 1 title] | [prd-1-slug] |
| 2 | [PRD 2 title] | [prd-2-slug] |

---
[Full content of draft-[prd-1-slug]-prd.md]
---
[Full content of draft-[prd-2-slug]-prd.md]
```

**Step 3 — Proceed to stress test** (send the bundle file path to teammates as normal).
```

**Step 2: Verify the edit**

Read `references/ceremony-flow.md` around the Multi-PRD Writing Protocol section to confirm it now describes writer subagents instead of PM Lead writing.

**Step 3: Commit**

```bash
git add references/ceremony-flow.md
git commit -m "feat(prd-council): delegate multi-PRD writing to per-PRD Task subagents"
```

---

### Task 3: Add Verifier Subagent Protocol to Round 5

**Files:**
- Modify: `references/ceremony-flow.md:682-748` (Round 5 section)

**Context:** Currently Round 5 says "PM Lead only" runs the checklist. For multi-PRD, we add verifier subagents — one per PRD. The single-PRD path stays unchanged (PM Lead runs the checklist itself). The multi-PRD output generation section (lines 720-748) already exists and stays, but we add the verifier spawning before it.

**Step 1: Add multi-PRD verifier protocol**

After the checklist (after line 712 "**If any item fails**: Fix it or escalate to human."), insert:

```markdown

#### Multi-PRD Checklist Verification

In multi-PRD mode, the PM Lead delegates checklist verification to **fresh Task subagents** — one per PRD. This prevents context exhaustion when verifying 4-6+ PRDs.

For each PRD in the inventory, spawn via `Task(subagent_type="general-purpose")`:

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

CHECKLIST (report each item):
1. Acceptance Criteria: Every functional requirement uses REQ block format with Given/When/Then
2. Error Handling: Every user flow defines error/edge-case handling with Recovery Path
3. Scope Boundaries: Explicit IN/OUT scope — no ambiguous inclusion
4. Glossary Complete: Every domain term defined with "Not To Be Confused With"
5. No Open BLOCKERs: Issue Register has zero Open + 🔴 issues
6. Epic Decomposability: Every section maps to epics without product decisions
7. Dependencies Documented: Cross-section and external dependencies listed
8. NFR Targets Quantified: Measurable target AND Verification Method for each NFR
9. Implementation Constraints: §5.4 exists with constraints tables
10. Data Model Invariants: §9 includes testable assertions
11. Decision Log Populated: §14 contains all Round 2-3 decisions
12. Business Rules Defined: §7 contains cross-cutting validation rules
13. Feature Traceability: Traceability matrix has zero UNACCOUNTED items
14. Deferral Accountability: Every DEFERRED item has cost + human approval
15. No Silent Reductions: Every REDUCED item has a Decision Log entry

OUTPUT: Write results to round-5/checklist-[prd-slug].md
Format per item:
- ✅ Pass: [evidence — cite section/REQ/FLOW ID]
- ⚠️ Partial: [what's weak — cite specific gap]
- ❌ Fail: [what's missing — cite specific section/requirement]
```

After all verifier subagents complete, the PM Lead reads each `round-5/checklist-[prd-slug].md`:
- Any ❌ Fail → PM Lead fixes directly or escalates to human
- All items ✅ or ⚠️ → proceed to Output Generation
```

**Step 2: Verify the edit**

Read `references/ceremony-flow.md` around the Round 5 checklist section to confirm the multi-PRD verifier protocol appears after the checklist and before Output Generation.

**Step 3: Commit**

```bash
git add references/ceremony-flow.md
git commit -m "feat(prd-council): add per-PRD verifier subagents for Round 5 multi-PRD"
```

---

### Task 4: Update Workspace Trees in SKILL.md

**Files:**
- Modify: `SKILL.md:158-159` (single-PRD round-3 section)
- Modify: `SKILL.md:197-198` (multi-PRD round-3 section)
- Modify: `SKILL.md:208` (multi-PRD round-4/final section, add round-5)

**Context:** Both workspace tree diagrams in SKILL.md need to show the new artifacts: `writing-brief-*.md` in round-3 (multi-PRD only) and `checklist-*.md` in a new round-5 directory (multi-PRD only). The single-PRD tree does NOT change for round-3 (writing briefs are multi-PRD only), but we should note that round-5 checklist files only appear in multi-PRD.

**Step 1: Update multi-PRD workspace tree — add writing briefs to round-3**

In the multi-PRD workspace tree (around line 197), change:
```
├── round-3/
│   └── human-decisions.md
```
to:
```
├── round-3/
│   ├── human-decisions.md
│   └── writing-brief-[prd-slug].md  ← one per PRD (curated council context)
```

**Step 2: Add round-5 directory to multi-PRD workspace tree**

After the round-4 section (around line 207) and before `└── final/`, insert:
```
├── round-5/
│   └── checklist-[prd-slug].md      ← one per PRD (verifier subagent output)
```

**Step 3: Verify the edits**

Read `SKILL.md` lines 195-215 to confirm both additions appear correctly in the multi-PRD workspace tree.

**Step 4: Commit**

```bash
git add SKILL.md
git commit -m "feat(prd-council): update multi-PRD workspace tree with writing briefs and checklists"
```

---

### Task 5: Verification

**Step 1: Grep for consistency**

Verify all new artifacts are referenced:
```bash
# writing-brief should appear in: ceremony-flow.md (Round 3 + Round 4), SKILL.md (workspace tree)
grep -c "writing-brief" references/ceremony-flow.md SKILL.md

# checklist-[prd-slug] should appear in: ceremony-flow.md (Round 5), SKILL.md (workspace tree)
grep -c "checklist-\[prd-slug\]" references/ceremony-flow.md SKILL.md

# Task subagent references in ceremony-flow
grep -c "Task(subagent_type" references/ceremony-flow.md
```

Expected:
- `writing-brief`: 2+ hits in ceremony-flow.md, 1+ in SKILL.md
- `checklist-[prd-slug]`: 1+ hit in ceremony-flow.md, 1+ in SKILL.md
- `Task(subagent_type`: 2+ hits in ceremony-flow.md (writer + verifier)

**Step 2: Verify single-PRD mode is untouched**

Confirm the single-PRD workspace tree and Round 4 writing protocol (non-multi-PRD section) have NOT been modified:
```bash
# Single-PRD Round 4 should still say "PM Lead writes the full PRD"
grep "PM Lead writes the full PRD" references/ceremony-flow.md
```

**Step 3: Read final state of both files**

Read `references/ceremony-flow.md` and `SKILL.md` to confirm everything is coherent.
