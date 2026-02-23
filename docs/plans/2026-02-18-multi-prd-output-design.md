# Multi-PRD Output Support — Design Document

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:writing-plans to create the implementation plan from this design.

**Goal:** Enable the PRD Council to accept multiple input PRDs and produce one refined output PRD per input, plus a concatenated bundle file. Preserve full backward compatibility for single-PRD input.

**Approach:** Merged Review, Split Draft — Rounds 0-3 review all PRDs as a combined document (agents see full cross-PRD context naturally). Round 4 splits into per-PRD drafts. Round 5 produces per-PRD finals + a bundle.

**Files to modify:** `SKILL.md`, `references/ceremony-flow.md`, `references/prd-template.md`

---

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| PRD relationship | User declares at Round 0: independent or related | Affects whether cross-PRD dependencies are tracked in output |
| Cross-PRD debates | Allowed in related mode | Agents naturally surface cross-PRD issues when reviewing combined doc |
| Workspace layout | Flat with prefixes | Simpler than nested dirs; works well for typical 2-3 PRD batches |
| Backward compat | Auto-detect (1 input = old behavior, 2+ = multi-PRD) | Zero friction for existing single-PRD users |
| Review strategy | Merged review (combined-input.md) | Agents see full context, catch cross-PRD issues during review — split deferred to Round 4 |

---

## Round-by-Round Changes

### Round 0: Intake & Triage

**Single-PRD mode:** Unchanged.

**Multi-PRD mode (2+ input documents):**

1. Copy each input document to `input/` with its original or slugified name (e.g., `input/auth-system.md`, `input/billing-flow.md`)
2. Create `input/combined-input.md` — all PRDs concatenated with clear separators:
   ```markdown
   <!-- PRD: auth-system -->
   # Auth System Specification
   [full content of auth-system.md]

   ---

   <!-- PRD: billing-flow -->
   # Billing Flow Specification
   [full content of billing-flow.md]
   ```
3. Intake Report gets a new **PRD Inventory** section:
   ```markdown
   ### PRD Inventory
   | # | PRD Title | Slug | Classification | Key Focus |
   |---|-----------|------|---------------|-----------|
   | 1 | Auth System | auth-system | draft_spec | Auth flows, session mgmt |
   | 2 | Billing Flow | billing-flow | near_final_prd | Payment processing |

   **Relationship Mode**: [independent | related]
   ```
4. `AskUserQuestion` confirmation adds relationship mode:
   - Option 1: "Proceed — PRDs are independent"
   - Option 2: "Proceed — PRDs are related (cross-reference for consistency)"
   - Option 3: "Adjust focus areas before proceeding"
   - Option 4: "I need to provide additional context first"

### Round 1: Independent Deep Review

**No structural changes.** Agents review `input/combined-input.md` as a single document. Their findings naturally reference PRD-specific sections (e.g., "auth-system Section 3.2") because the combined document preserves original headers with PRD comment markers.

Issue register gains an implicit PRD context through section references — no schema change needed.

### Round 2: Cross-Examination & Debate

**No structural changes.** Debates naturally address cross-PRD issues when agents flag them (e.g., "billing-flow assumes auth session exists but auth-system doesn't define session tokens").

### Round 3: Human Arbitration

**No structural changes.** Human decisions are tagged by the section/PRD context already present in the issue register and decision package.

### Round 4: Final Draft & Stress Test (CORE CHANGE)

**PM Lead writing phase (multi-PRD):**

1. Read all input files from Round 0's PRD Inventory (individual files in `input/`, not just combined)
2. Read issue register, human decisions, debate outcomes as normal
3. **For each PRD in the inventory**, write a separate draft: `round-4/draft-[prd-slug]-prd.md`
   - Each draft uses `prd-template.md` structure
   - Each draft contains only requirements from its source PRD + cross-PRD decisions affecting it
   - Cross-references use explicit callouts: *"Depends on: [other-prd-slug] Section 6.1"*
4. Write `round-4/draft-prd-bundle.md` — concatenation of all drafts with a Bundle Summary header:
   ```markdown
   # Draft PRD Bundle

   **PRDs in bundle**: [count]
   **Relationship**: [independent | related]

   ## Bundle Index
   | # | PRD | Slug |
   |---|-----|------|
   | 1 | Auth System | auth-system |
   | 2 | Billing Flow | billing-flow |

   ---
   [Full draft-auth-system-prd.md content]
   ---
   [Full draft-billing-flow-prd.md content]
   ```

**Stress test phase (multi-PRD):**

- Teammates receive the **bundle file** (`draft-prd-bundle.md`) for stress testing — not individual files
- This lets them catch cross-PRD issues during the final pass
- Output is still one file per agent: `round-4/stress-[role].md`
- Findings are tagged by PRD slug: "**[auth-system]** Finding 1: ..."
- Stress test message adds: "Tag each finding with the PRD slug in bold brackets"

**Fix protocol:** Same as current — PM Lead fixes blockers in individual `draft-[prd-slug]-prd.md` files and regenerates the bundle.

### Round 5: Sign-off & Output (CORE CHANGE)

**Per-PRD deliverables:**
- `final/[prd-slug]-PRD.md` — one final PRD per input document
- Each passes the Decomposition Readiness Checklist independently
- If one PRD fails the checklist, only that PRD is flagged (others can still pass)

**Bundle deliverable:**
- `final/PRD-BUNDLE.md`:
  ```markdown
  # PRD Bundle — [Session Name]

  **PRDs in this bundle**: [count]
  **Relationship**: [independent | related]
  **Date**: [date]
  **Author**: PRD Council (PM Lead + Specialist Team)

  ## PRD Index
  | # | PRD | Slug | Classification | Readiness |
  |---|-----|------|---------------|-----------|
  | 1 | Auth System | auth-system | draft_spec -> Ready | All pass |
  | 2 | Billing Flow | billing-flow | near_final_prd -> Ready | All pass |

  ## Cross-PRD Dependencies [only in related mode]
  | From | To | Dependency | Status |
  |------|----|-----------|--------|
  | billing-flow S6.1 | auth-system S5.1 | Requires authenticated user session | Documented |

  ---
  [Full PRD 1 content]
  ---
  [Full PRD 2 content]
  ```

**Issue audit trail:**
- `final/ISSUES.md` — single issue register (unchanged)

**Delivery presentation (multi-PRD):**
```markdown
## PRD Council — Final Delivery (Multi-PRD Bundle)

**Documents processed**: [count]
**Relationship**: [independent | related]
**Rounds Completed**: 6

### Per-PRD Results
| PRD | File | Readiness |
|-----|------|-----------|
| Auth System | final/auth-system-PRD.md | All pass |
| Billing Flow | final/billing-flow-PRD.md | All pass |

### Bundle
- **PRD Bundle**: final/PRD-BUNDLE.md
- **Issue Audit Trail**: final/ISSUES.md

### Recommended Next Step
Each PRD is independently ready for Epic Decomposition.
```

---

## Workspace Structure (Multi-PRD)

```
.prd-council/[session]/
├── input/
│   ├── auth-system.md              <- individual input
│   ├── billing-flow.md             <- individual input
│   └── combined-input.md           <- concatenated for review
├── round-0/
│   └── intake-report.md            <- includes PRD Inventory
├── round-1/
│   ├── review-strategist.md        <- reviews combined doc
│   ├── review-user-advocate.md
│   ├── review-scoper.md
│   ├── review-edge-case-hunter.md
│   ├── review-skeptic.md
│   └── issue-register.md           <- unified, refs tag PRDs
├── round-2/
│   ├── debate-01-[slug].md
│   ├── debate-02-[slug].md
│   └── decision-package.md
├── round-3/
│   └── human-decisions.md
├── round-4/
│   ├── draft-auth-system-prd.md    <- per-PRD draft
│   ├── draft-billing-flow-prd.md   <- per-PRD draft
│   ├── draft-prd-bundle.md         <- concatenated for stress test
│   ├── stress-strategist.md
│   ├── stress-user-advocate.md
│   ├── stress-scoper.md
│   ├── stress-edge-case-hunter.md
│   └── stress-skeptic.md
└── final/
    ├── auth-system-PRD.md          <- per-PRD final
    ├── billing-flow-PRD.md         <- per-PRD final
    ├── PRD-BUNDLE.md               <- concatenated + index
    └── ISSUES.md                   <- audit trail
```

---

## What Does NOT Change

- **Agent role files** (`agents/*.md`) — agents review whatever document they receive
- **Round 1 review format** — same template, agents just review the combined doc
- **Round 2 debate protocol** — same staggered-start, same outcome format
- **Round 3 arbitration protocol** — same AskUserQuestion flow
- **Round 4 stress test format** — same 4 questions, findings just get PRD slug tags
- **Team spawning** — same 5 agents, same lifecycle
- **Single-PRD mode** — completely unchanged, no prefixes, no bundle

## PRD Template Addition

Add an optional **Cross-PRD Dependencies** section to `prd-template.md` (only included when the PRD is part of a related multi-PRD session):

```markdown
## [N]. Cross-PRD Dependencies [CONDITIONAL — multi-PRD related mode only]

| Dependency | This PRD Requires | From PRD | Section | Status |
|-----------|-------------------|----------|---------|--------|
| [description] | [what this PRD needs] | [other-prd-slug] | [section ref] | [documented/TBD] |
```

---

## Implementation Scope

| File | Change Type | Size Estimate |
|------|------------|---------------|
| `SKILL.md` | Add multi-PRD mode docs to Quick Start, Round 0, Round 4, Round 5 sections | ~80 lines added |
| `references/ceremony-flow.md` | Add multi-PRD protocol to Rounds 0, 4, 5 | ~120 lines added |
| `references/prd-template.md` | Add optional Cross-PRD Dependencies section | ~15 lines added |

Total: ~215 lines of additive markdown changes across 3 files. No deletions, no behavior changes for single-PRD mode.
