# PRD Template Agent-Optimized Redesign — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Rewrite `references/prd-template.md` to optimize for AI agent consumption — structured requirement blocks, flow tables, implementation constraints, explicit rationale, and machine-parseable formats throughout.

**Architecture:** Single file rewrite of `references/prd-template.md`. The template is a markdown reference document — no code, no tests. Verification is structural (grep for expected patterns).

**Tech Stack:** Markdown, Claude Code Edit tool, Grep for verification

**Design doc:** `docs/plans/2026-02-18-prd-template-agent-optimized-design.md`

---

### Task 1: Add Agent Brief to Executive Summary

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Insert Agent Brief before the narrative summary**

Find:
```
## 1. Executive Summary

[2-4 paragraphs maximum. What is this product/feature, why does it matter,
```

Replace with:
```
## 1. Executive Summary

### Agent Brief
- **Build**: [1 sentence — what to build]
- **For**: [primary persona]
- **Core Value**: [why it matters]
- **MVP Scope**: [3-5 bullet points of what's IN]
- **Hard Boundaries**: [2-3 things explicitly NOT in scope]
- **Key Constraints**: TC-01, BC-01 [references to Implementation Constraints IDs]

### Narrative Summary
[2-4 paragraphs maximum. What is this product/feature, why does it matter,
```

**Step 2: Verify**

Run: `Grep pattern="Agent Brief" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): add Agent Brief to Executive Summary for quick AI parsing"
```

---

### Task 2: Add Implementation Constraints section

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Insert new section after Scope**

Find the `---` separator between Section 5 (Scope) and Section 6 (User Flows). Insert between them:

After:
```
---

## 6. User Flows & Functional Requirements
```

Insert before `## 6.`:
```
## 5.5 Implementation Constraints

[Constraints that limit HOW this can be built. Non-negotiable boundaries
that an engineering team or AI agent MUST respect. Not architecture
decisions — these are business/product/infrastructure realities.]

### Technical Constraints
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| TC-01 | [MUST/MUST NOT constraint] | [why this constraint exists] | [what breaks or fails] |

### Business Constraints
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| BC-01 | [MUST/MUST NOT constraint] | [why — contractual, market, regulatory] | [consequence] |

### Compatibility Constraints [CONDITIONAL]
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| CC-01 | [MUST/MUST NOT constraint] | [why — existing users, APIs, data formats] | [what breaks] |

---

```

**Step 2: Verify**

Run: `Grep pattern="Implementation Constraints" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="TC-01" path="skills/prd-council/references/prd-template.md"`
Expected: 2 matches (Agent Brief reference + table)

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): add Implementation Constraints section with Technical/Business/Compat tables"
```

---

### Task 3: Restructure User Flows with tables and Flow IDs

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Replace the User Flows section format**

Find the entire Section 6 format block (from `### 6.1 Flow: [Flow Name]` through the `[Repeat for each major flow]` line). Replace with:

```
### 6.1 Flow: [Flow Name]

**Flow ID**: FLOW-[number]
**Trigger**: [What initiates — user action, system event, schedule, API call]
**Actor**: [Which persona]
**Preconditions**: [What MUST be true before this flow starts]
**Depends On**: FLOW-[number] | None

#### Happy Path
| Step | Actor | Action | System Response | State Change |
|------|-------|--------|----------------|-------------|
| 1 | [User/System] | [does X] | [system does Y] | [what data changes] |
| 2 | [User/System] | [does Z] | [presents W] | [state change] |

#### Error Handling
| Condition | Trigger | System Behavior | User Experience | Recovery Path |
|-----------|---------|----------------|-----------------|--------------|
| [error condition] | [when/how it occurs] | [what system does] | [what user sees] | [how to recover] |

#### Requirements

##### REQ-6.1-01: [Descriptive Title]
- **Priority**: MUST | SHOULD | MAY
- **Rationale**: [Why this requirement exists — the decision context]
- **Specification**: [Precise, unambiguous description]
- **Acceptance Criteria**:
  - [ ] Given [precondition], When [action], Then [expected result]
  - [ ] Given [precondition], When [action], Then [expected result]
- **Depends On**: REQ-X-Y | FLOW-N | None
- **Constraints**: TC-01 | None

[Repeat flow block for each major flow]
```

**Step 2: Verify**

Run: `Grep pattern="Flow ID" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="State Change" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="Recovery Path" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="REQ-6" path="skills/prd-council/references/prd-template.md"`
Expected: 1+ matches

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): restructure User Flows with tables, Flow IDs, REQ blocks, and State Changes"
```

---

### Task 4: Enhance Data Model with Ownership, Cardinality, and Invariants

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Replace the Data Model section**

Find the Section 9 Data Model content (from `### Key Entities` through `### Relationships`). Replace with:

```
### Key Entities
| Entity | Description | Ownership | Lifecycle | Key Attributes |
|--------|-------------|-----------|-----------|----------------|
| [Entity 1] | [what it represents] | [which service/module owns it] | [created → active → archived/deleted] | [critical attributes only] |
| [Entity 2] | ... | ... | ... | ... |

### Relationships
| From | To | Cardinality | Constraint | Description |
|------|----|------------|-----------|-------------|
| [Entity A] | [Entity B] | [1:1 / 1:N / N:M] | [enforcement rule — e.g., "A MUST exist before B"] | [description] |

### Invariants
[Business rules that MUST always be true about the data, expressed as assertions.
These are testable — implementation agents SHOULD write tests for each invariant.]

- [Entity] MUST [invariant rule]
- [Entity] MUST NOT [violation condition]
```

**Step 2: Verify**

Run: `Grep pattern="Ownership" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="Invariants" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="Cardinality" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): enhance Data Model with Ownership, Cardinality, and Invariants"
```

---

### Task 5: Add Verification Method to NFR tables

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Update Performance table**

Find the Performance table:
```
| Requirement | Target | Measurement | Priority |
```

Replace with:
```
| Requirement ID | Requirement | Target | Verification Method | Priority |
|---------------|-------------|--------|-------------------|----------|
| NFR-01 | Page load time | < [X]ms (p95) | [exact test method — e.g., Lighthouse audit, 3G throttled] | MUST |
| NFR-02 | API response time | < [X]ms (p95) under [Y] concurrent users | [load test parameters] | MUST |
```

**Step 2: Verify**

Run: `Grep pattern="Verification Method" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="NFR-01" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): add Verification Method and IDs to NFR tables"
```

---

### Task 6: Promote Decision Log to required section

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Remove the optional appendix**

Find:
```
## Appendix A: Decision Log [OPTIONAL]

[Major decisions made during the PRD Council process, with rationale.
Useful for future reference when someone asks "why did we decide X?"]

| Decision | Options Considered | Chosen | Rationale |
|----------|--------------------|--------|-----------|
| [decision 1] | A: ... / B: ... | A | [why] |
```

Replace with:
```
## Appendix A: Deferred Items [OPTIONAL]

[Items explicitly removed from scope with context for future consideration]

| Item | Why Deferred | Revisit When |
|------|-------------|--------------|
| [item 1] | [reason] | [trigger/date] |
```

(This moves the old Appendix B up to Appendix A)

**Step 2: Insert Decision Log as a required section**

Find `## 14. Glossary` (or the section just before the current Glossary). Insert BEFORE the Glossary:

```
## 14. Decision Log

[Every significant product decision made during the PRD process.
AI agents MUST NOT re-question decisions listed here unless new
information directly contradicts the recorded rationale.]

| ID | Decision | Options Considered | Chosen | Rationale | Context |
|----|----------|--------------------|--------|-----------|---------|
| D-01 | [decision] | A: ... / B: ... | A | [why this option won] | [what situation triggered this decision] |

---

```

Then renumber Glossary to `## 15. Glossary`.

**Step 3: Remove the old Appendix B** (now redundant — moved to Appendix A)

Find and remove:
```
## Appendix B: Deferred Items [OPTIONAL]

[Items explicitly removed from scope with context for future consideration]

| Item | Why Deferred | Revisit When |
|------|-------------|--------------|
| [item 1] | [reason] | [trigger/date] |
```

**Step 4: Verify**

Run: `Grep pattern="Decision Log" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match (the section heading)

Run: `Grep pattern="MUST NOT re-question" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

Run: `Grep pattern="D-01" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

**Step 5: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): promote Decision Log to required section — prevents agents re-litigating"
```

---

### Task 7: Enhance Glossary with disambiguation

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Update Glossary table**

Find:
```
| Term | Definition |
|------|-----------|
| [term 1] | [precise definition in the context of THIS product] |
| [term 2] | ... |
```

Replace with:
```
| Term | Definition | Not To Be Confused With |
|------|-----------|------------------------|
| [term 1] | [precise definition in the context of THIS product] | [most likely misinterpretation — e.g., "Not a browser session"] |
| [term 2] | ... | ... |
```

**Step 2: Verify**

Run: `Grep pattern="Not To Be Confused" path="skills/prd-council/references/prd-template.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): add disambiguation column to Glossary for AI agents"
```

---

### Task 8: Update Template Usage Notes

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Add new usage notes for agent-optimized sections**

Find the `## Template Usage Notes` section. Add these bullets:

```
- **Agent Brief**: Always include — it's the structured TL;DR that agents parse first. Keep it under 10 lines. Reference constraint IDs (TC-01, BC-01) rather than repeating constraint text.
- **Implementation Constraints**: Include when real-world limits exist (existing services, deadlines, compatibility). Omit only if there are genuinely no constraints. Every constraint MUST have Rationale + Impact.
- **REQ blocks**: Use for every requirement — functional and non-functional. The Given/When/Then format in acceptance criteria is mandatory, not optional. Each REQ gets a unique ID (REQ-[section]-[number]).
- **Flow IDs and Depends On**: Use FLOW-[number] IDs and explicit dependency chains. This enables agents to sequence implementation work correctly.
- **Data Model Invariants**: Express as testable assertions. Implementation agents SHOULD write automated tests for each invariant.
- **Decision Log**: Required section, not optional. Every decision that narrowed scope, chose between options, or resolved a debate MUST be recorded. The "Context" column is critical — it tells agents WHEN a decision applies.
- **Glossary disambiguation**: The "Not To Be Confused With" column should list the most likely misinterpretation for each term, especially when the term has a common programming meaning that differs from its domain meaning.
- **Cross-PRD Dependencies**: Only include in multi-PRD related mode. Documents what this PRD needs from other PRDs in the same bundle.
```

**Step 2: Verify**

Run: `Grep pattern="Agent Brief" path="skills/prd-council/references/prd-template.md"`
Expected: 2+ matches (section + usage note)

Run: `Grep pattern="Given/When/Then" path="skills/prd-council/references/prd-template.md"`
Expected: 2+ matches (REQ block + usage note)

**Step 3: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-template): update Template Usage Notes for all agent-optimized sections"
```

---

### Task 9: Final verification

**Step 1: Verify all agent-optimized markers landed**

Run these checks:

1. `Grep pattern="Agent Brief" path="skills/prd-council/references/prd-template.md"` → 2+ matches
2. `Grep pattern="Implementation Constraints" path="skills/prd-council/references/prd-template.md"` → 2+ matches
3. `Grep pattern="Flow ID" path="skills/prd-council/references/prd-template.md"` → 1+ match
4. `Grep pattern="REQ-" path="skills/prd-council/references/prd-template.md"` → 2+ matches
5. `Grep pattern="State Change" path="skills/prd-council/references/prd-template.md"` → 1+ match
6. `Grep pattern="Recovery Path" path="skills/prd-council/references/prd-template.md"` → 1+ match
7. `Grep pattern="Invariants" path="skills/prd-council/references/prd-template.md"` → 2+ matches
8. `Grep pattern="Verification Method" path="skills/prd-council/references/prd-template.md"` → 1+ match
9. `Grep pattern="Decision Log" path="skills/prd-council/references/prd-template.md"` → 2+ matches
10. `Grep pattern="Not To Be Confused" path="skills/prd-council/references/prd-template.md"` → 1+ match
11. `Grep pattern="MUST NOT re-question" path="skills/prd-council/references/prd-template.md"` → 1 match

**Step 2: Check file size**

```bash
wc -l skills/prd-council/references/prd-template.md
```

Expected: Under 420 lines.

**Step 3: Final commit if any fixups needed**

If any verification fails, fix and commit. Otherwise, no action needed.
