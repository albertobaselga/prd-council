# Ceremony-Template Alignment — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Align ceremony-flow.md's discussion/review/checklist guidance with every section the prd-template.md demands as output — closing 8 gaps where the template expects content that no ceremony step produces or validates.

**Architecture:** Single file modification (`references/ceremony-flow.md`). Four insertion points: Round 1 agent prompt, Round 4 Writing Protocol, Round 4 Stress Test, Round 5 Decomposition Readiness Checklist.

**Tech Stack:** Markdown, Claude Code Edit tool, Grep for verification

---

### Task 1: Expand Round 4 Writing Protocol with template-aligned checklist

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md:469-480`

**Step 1: Read current Writing Protocol**

Read `skills/prd-council/references/ceremony-flow.md` lines 469-481 to confirm exact text.

**Step 2: Replace the Writing Protocol checklist**

Find:
```
During writing:

- **Every requirement** must have acceptance criteria
- **Every domain term** must be in the Glossary (or removed if unnecessary)
- **Every user flow** must have happy path + error handling
- **Every non-functional requirement** must have a quantified target
- **Scope boundaries** must explicitly list what's IN and what's OUT
- **Use RFC 2119 language**: "MUST", "SHOULD", "MAY" have specific meanings
```

Replace with:
```
During writing, the PM Lead MUST verify each item before moving to the next section. This checklist maps 1:1 to `references/prd-template.md`:

- **Agent Brief** (§1): Write the structured TL;DR FIRST — Build, For, Core Value, MVP Scope, Hard Boundaries, Key Constraints (reference TC/BC IDs). Keep under 10 lines.
- **Every requirement** MUST use the REQ block format: Priority (MUST/SHOULD/MAY), Rationale, Specification, Given/When/Then acceptance criteria, Depends On, Constraints references
- **Every user flow** MUST use the structured table format: Flow ID (FLOW-N), Trigger, Actor, Preconditions, Depends On, Happy Path table (with State Change column), Error Handling table (with Recovery Path column)
- **Implementation Constraints** (§5.4): Compile from Skeptic + Scoper findings. Every constraint MUST have ID (TC-nn/BC-nn/CC-nn), Rationale, and Impact if Violated. If no real constraints exist, omit the section — but this is rare.
- **Business Rules** (§7): Extract cross-cutting validation rules from Edge-Case Hunter + Skeptic findings. Each rule gets an ID (BR-nnn), description, Applies To, and concrete Example.
- **Data Model** (§9): Include Ownership column (which module owns the entity), explicit Cardinality with enforcement constraints, and Invariants expressed as testable assertions ("Entity MUST [rule]").
- **NFRs** (§8): Every performance/scalability requirement MUST have a Requirement ID (NFR-nn), quantified Target, AND a Verification Method (exact test procedure — e.g., "Lighthouse audit, 3G throttled").
- **Decision Log** (§14): Compile ALL decisions from Round 2 debates + Round 3 human arbitration into the Decision Log table: ID (D-nn), Decision, Options Considered, Chosen, Rationale, Context. This is a REQUIRED section — not optional.
- **Glossary** (§15): Every domain term includes a "Not To Be Confused With" disambiguation — the most likely misinterpretation, especially when a term has a common programming meaning that differs from its domain meaning.
- **Scope boundaries** must explicitly list what's IN and what's OUT
- **Use RFC 2119 language**: "MUST", "SHOULD", "MAY" have specific meanings
```

**Step 3: Verify**

Run: `Grep pattern="Agent Brief" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="Given/When/Then" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="Decision Log" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="Business Rules" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): expand Round 4 Writing Protocol to align with all template sections"
```

---

### Task 2: Expand Round 5 Decomposition Readiness Checklist

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md:572-581`

**Step 1: Read current checklist**

Read `skills/prd-council/references/ceremony-flow.md` lines 572-583 to confirm exact text.

**Step 2: Expand the checklist**

Find:
```
1. **Acceptance Criteria**: Every functional requirement has testable acceptance criteria
2. **Error Handling**: Every user flow defines error/edge-case handling (not just happy path)
3. **Scope Boundaries**: Explicit IN/OUT scope — no requirement is ambiguous about inclusion
4. **Glossary Complete**: Every domain term used in requirements is defined in the Glossary
5. **No Open BLOCKERs**: The Issue Register has zero issues with Status = "Open" and Severity = 🔴
6. **Epic Decomposability**: Every section can be mapped to one or more epics without requiring product decisions
7. **Dependencies Documented**: Cross-section and external dependencies are explicitly listed
8. **NFR Targets Quantified**: Every non-functional requirement has a measurable target (latency, uptime, etc.)
```

Replace with:
```
1. **Acceptance Criteria**: Every functional requirement uses REQ block format with Given/When/Then acceptance criteria
2. **Error Handling**: Every user flow defines error/edge-case handling with Recovery Path (not just happy path)
3. **Scope Boundaries**: Explicit IN/OUT scope — no requirement is ambiguous about inclusion
4. **Glossary Complete**: Every domain term is defined with disambiguation ("Not To Be Confused With" column filled)
5. **No Open BLOCKERs**: The Issue Register has zero issues with Status = "Open" and Severity = 🔴
6. **Epic Decomposability**: Every section can be mapped to one or more epics without requiring product decisions
7. **Dependencies Documented**: Cross-section and external dependencies are explicitly listed. Flow Depends On chains are complete.
8. **NFR Targets Quantified**: Every non-functional requirement has a measurable target AND a Verification Method
9. **Implementation Constraints**: §5.4 exists with at least Technical Constraints table (or explicitly noted as "no constraints apply" with justification)
10. **Data Model Invariants**: §9 includes Invariants subsection with testable assertions — or noted as N/A for simple features
11. **Decision Log Populated**: §14 contains all decisions from Rounds 2-3. No debate outcome or human arbitration decision is missing.
12. **Business Rules Defined**: §7 contains cross-cutting validation rules extracted from council findings — or noted as N/A if none apply
```

**Step 3: Verify**

Run: `Grep pattern="Implementation Constraints" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 2+ matches (Round 4 writing protocol + checklist)

Run: `Grep pattern="Data Model Invariants" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="Decision Log Populated" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): expand Decomposition Readiness Checklist from 8 to 12 items"
```

---

### Task 3: Add constraint/rule flags to Round 1 agent prompt

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md:196-204`

**Step 1: Read current Round 1 instructions**

Read `skills/prd-council/references/ceremony-flow.md` lines 196-204 to confirm exact text.

**Step 2: Add constraint and business rule flags**

Find:
```
6. Do NOT pad with trivial observations — quality over quantity
7. Note any cross-cutting concerns outside your specialty as "flags for teammates"
8. After writing the file, send a SendMessage to the PM Lead with:
```

Replace with:
```
6. Do NOT pad with trivial observations — quality over quantity
7. Note any cross-cutting concerns outside your specialty as "flags for teammates"
8. Flag any **implementation constraints** you discover (technical limits, business deadlines, compatibility requirements) — the PM Lead needs these for §5.4
9. Flag any **cross-cutting business rules** (validation rules, invariants that must always be true) — the PM Lead needs these for §7
10. After writing the file, send a SendMessage to the PM Lead with:
```

**Step 3: Verify**

Run: `Grep pattern="implementation constraints" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="cross-cutting business rules" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): add constraint + business rule flags to Round 1 agent prompt"
```

---

### Task 4: Add constraint verification to Stress Test

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md:530-544`

**Step 1: Read current Stress Test questions**

Read `skills/prd-council/references/ceremony-flow.md` lines 530-545 to confirm exact text.

**Step 2: Add constraint and completeness checks**

Find:
```
4. CONFIDENCE TEST: Would YOU hand this document to a development
   team and feel confident they'll build what's intended?

ONLY 🔴 BLOCKER findings. Everything else was Rounds 1-2's job.
```

Replace with:
```
4. CONFIDENCE TEST: Would YOU hand this document to a development
   team and feel confident they'll build what's intended?

5. CONSTRAINTS TEST: Are Implementation Constraints (§5.4) present
   and complete? Would an engineer know what they CANNOT do?

6. COMPLETENESS TEST: Are Decision Log, Business Rules, and Data
   Model Invariants filled in (not empty placeholders)?

ONLY 🔴 BLOCKER findings. Everything else was Rounds 1-2's job.
```

**Step 3: Verify**

Run: `Grep pattern="CONSTRAINTS TEST" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

Run: `Grep pattern="COMPLETENESS TEST" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): add CONSTRAINTS + COMPLETENESS checks to Round 4 Stress Test"
```

---

### Task 5: Final cross-file verification

**Step 1: Verify all template sections are now referenced in ceremony-flow.md**

Run these checks against `skills/prd-council/references/ceremony-flow.md`:

1. `Grep pattern="Agent Brief"` → 1+ matches (Round 4 writing protocol)
2. `Grep pattern="Implementation Constraints"` → 2+ matches (writing protocol + checklist)
3. `Grep pattern="Business Rules"` → 2+ matches (writing protocol + checklist)
4. `Grep pattern="Data Model"` → 1+ matches (writing protocol)
5. `Grep pattern="Invariants"` → 2+ matches (writing protocol + checklist)
6. `Grep pattern="Decision Log"` → 2+ matches (writing protocol + checklist)
7. `Grep pattern="Given/When/Then"` → 1+ matches (writing protocol or checklist)
8. `Grep pattern="Verification Method"` → 1+ matches (writing protocol or checklist)
9. `Grep pattern="Not To Be Confused"` → 1+ matches (checklist)
10. `Grep pattern="CONSTRAINTS TEST"` → 1 match (stress test)
11. `Grep pattern="implementation constraints"` → 1+ matches (Round 1 prompt)
12. `Grep pattern="cross-cutting business rules"` → 1+ matches (Round 1 prompt)

**Step 2: Check file size**

```bash
wc -l skills/prd-council/references/ceremony-flow.md
```

Expected: Under 720 lines (was 683, adding ~30 lines).

**Step 3: Final commit if any fixups needed**

If any verification fails, fix and commit. Otherwise, no action needed.
