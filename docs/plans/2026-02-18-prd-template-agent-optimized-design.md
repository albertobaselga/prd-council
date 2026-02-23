# PRD Template Redesign — Optimized for AI Agent Consumption

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement the companion implementation plan.

**Goal:** Redesign the PRD output template so downstream AI agents (engineering, decomposition, implementation) can parse requirements unambiguously, understand rationale for every decision, respect constraints, and plan work without re-questioning settled product choices.

**Approach:** Additive enhancements to the existing template. No sections removed — existing structure is preserved but made more precise with structured formats, IDs, and explicit rationale fields.

**Files to modify:** `references/prd-template.md`

---

## Design Principles

1. **Every requirement has a WHY** — Rationale prevents agents from re-questioning settled decisions
2. **Everything is ID'd** — REQ-X-Y, FLOW-N, TC-01, D-01 — agents need stable references
3. **Priority is explicit** — MUST/SHOULD/MAY on every requirement, not buried in prose
4. **Acceptance criteria are Given/When/Then** — machine-testable, not ambiguous natural language
5. **Constraints are product requirements** — "WHAT not HOW" doesn't mean "no constraints"
6. **Dependencies are explicit** — between requirements, between flows, between sections
7. **The Decision Log is sacred** — agents MUST NOT re-litigate recorded decisions

---

## Changes by Section

### 1. Executive Summary — Add Agent Brief

Add a structured subsection before the narrative:

```markdown
## 1. Executive Summary

### Agent Brief
- **Build**: [1 sentence — what to build]
- **For**: [primary persona]
- **Core Value**: [why it matters]
- **MVP Scope**: [3-5 bullet points of what's IN]
- **Hard Boundaries**: [2-3 things explicitly NOT in scope]
- **Key Constraints**: TC-01, BC-01 [references to constraint IDs]

### Narrative Summary
[2-4 paragraphs for human readers — existing format unchanged]
```

**Why:** An agent scanning the PRD needs to understand scope in 10 seconds. The Agent Brief is a structured TL;DR with cross-references to constraint IDs.

---

### 2. NEW Section: Implementation Constraints (between Scope and User Flows)

```markdown
## 5.5 Implementation Constraints

[Constraints that limit HOW this can be built. These are non-negotiable
boundaries that an engineering team or AI agent MUST respect.
Not architecture decisions — these are business/product/infra realities.]

### Technical Constraints
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| TC-01 | MUST use existing [service] for [purpose] | [why] | [what breaks] |
| TC-02 | MUST NOT introduce new [database/dependency] | [why] | [what breaks] |

### Business Constraints
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| BC-01 | MUST launch before [date/event] | [why] | [consequence] |
| BC-02 | MUST support [existing workflow] during transition | [why] | [consequence] |

### Compatibility Constraints [CONDITIONAL]
| ID | Constraint | Rationale | Impact if Violated |
|----|-----------|-----------|-------------------|
| CC-01 | MUST maintain backward compat with [API/format] | [why] | [what breaks] |
```

**Why:** Every constraint has Rationale + Impact. Agents know which constraints are truly immovable vs which are preferences when they hit tradeoffs.

---

### 3. User Flows — Structured Tables with Flow IDs

Replace current free-form format with:

```markdown
### 6.1 Flow: [Flow Name]

**Flow ID**: FLOW-[number]
**Trigger**: [What initiates — user action, system event, schedule, API call]
**Actor**: [Which persona]
**Preconditions**: [What MUST be true before this flow starts]
**Depends On**: FLOW-[number] | None

#### Happy Path
| Step | Actor | Action | System Response | State Change |
|------|-------|--------|----------------|-------------|
| 1 | User | [does X] | [system does Y] | [what data changes] |
| 2 | System | [auto-triggers Z] | [presents W] | [state change] |

#### Error Handling
| Condition | Trigger | System Behavior | User Experience | Recovery Path |
|-----------|---------|----------------|-----------------|--------------|
| [error] | [when/how] | [system action] | [what user sees] | [how to recover] |

#### Requirements
[REQ blocks for this flow — see Requirement Block Format below]
```

**Why:**
- **Flow IDs** enable cross-referencing ("FLOW-3 depends on FLOW-1")
- **Table format** forces consistent Actor/Action/Response structure — no ambiguous prose
- **State Change** column tells agents what data mutations each step causes
- **Recovery Path** in error handling — agents need the full lifecycle, not just the error moment
- **Depends On** between flows enables sprint planning and sequencing

---

### 4. Standardized Requirement Block Format

Every requirement throughout the PRD (functional and non-functional) uses this block:

```markdown
#### REQ-[section]-[number]: [Descriptive Title]
- **Priority**: MUST | SHOULD | MAY
- **Rationale**: [Why this requirement exists — the decision context]
- **Specification**: [Precise, unambiguous description of the requirement]
- **Acceptance Criteria**:
  - [ ] Given [precondition], When [action], Then [expected result]
  - [ ] Given [precondition], When [action], Then [expected result]
- **Depends On**: REQ-X-Y | FLOW-N | None
- **Constraints**: TC-01, BC-01 | None
```

**Why:**
- **Unique ID** (REQ-6-01) for traceability from PRD → epic → story → test
- **Priority** on every requirement — agents building MVP know what to build first
- **Rationale** prevents re-questioning settled decisions during implementation
- **Given/When/Then** acceptance criteria are directly convertible to test cases
- **Depends On** enables dependency-aware planning
- **Constraints** links to Implementation Constraints section by ID

---

### 5. Data Model Enhancement

```markdown
## 9. Data Model

### Key Entities
| Entity | Description | Ownership | Lifecycle | Key Attributes |
|--------|-------------|-----------|-----------|----------------|
| [Entity] | [what it represents] | [which service/module owns it] | [created → active → archived] | [critical attributes only] |

### Relationships
| From | To | Cardinality | Constraint | Description |
|------|----|------------|-----------|-------------|
| User | Order | 1:N | User MUST exist before Order | [description] |
| Order | Payment | 1:1 | Created atomically | [description] |

### Invariants
[Business rules that MUST always be true about the data, expressed as assertions.
These are testable — implementation agents SHOULD write tests for each invariant.]

- A User MUST have exactly one active subscription at any time
- An Order total MUST equal the sum of its line items
- [etc.]
```

**Why:**
- **Ownership** column — agents need to know which module/service owns each entity for code organization
- **Cardinality with constraints** — not just "one-to-many" but enforcement rules
- **Invariants** are testable business rules agents can verify in code — bridges the gap between "conceptual" and "implementable"

---

### 6. Non-Functional Requirements — Add Verification Method

```markdown
### 8.1 Performance
| Requirement ID | Requirement | Target | Verification Method | Priority |
|---------------|-------------|--------|-------------------|----------|
| NFR-01 | API response time | < 200ms (p95) | Load test: 100 concurrent users, 1000 requests | MUST |
| NFR-02 | Page load time | < 1.5s (p95) | Lighthouse audit, 3G throttled | MUST |
```

**Why:** `Verification Method` tells agents exactly how to test the NFR — not just "what's the target" but "how do I prove we hit it." Includes test parameters (concurrent users, throttling profile, etc.).

---

### 7. Decision Log — Promote to Required Section

Move from `Appendix A [OPTIONAL]` to a numbered required section:

```markdown
## [N]. Decision Log

[Every significant product decision made during the PRD process.
AI agents MUST NOT re-question decisions listed here unless new
information directly contradicts the recorded rationale.]

| ID | Decision | Options Considered | Chosen | Rationale | Context |
|----|----------|--------------------|--------|-----------|---------|
| D-01 | [decision] | A: ... / B: ... | A | [why] | [what triggered this decision] |
```

**Why:** The **Context** column tells agents *what situation prompted the decision* — so they know when it applies vs when it doesn't. The header instruction ("MUST NOT re-question") prevents agents from wasting cycles re-litigating settled choices.

---

### 8. Glossary — Add Disambiguation

```markdown
## [N]. Glossary

| Term | Definition | Not To Be Confused With |
|------|-----------|------------------------|
| Session | An authenticated user period lasting... | Not a WebSocket session or a browser session |
| Order | A completed purchase transaction... | Not a shopping cart or a price quote |
```

**Why:** The most common AI agent mistake is using a term in its general programming meaning instead of its domain-specific meaning. "Not To Be Confused With" eliminates the most likely misinterpretations.

---

## Template Section Order (Final)

```
1.  Executive Summary (with Agent Brief)
2.  Problem Statement
3.  Goals & Success Metrics
4.  Users & Personas
5.  Scope (In/Out/MVP)
5.5 Implementation Constraints [NEW]
6.  User Flows & Functional Requirements (structured tables + REQ blocks)
7.  Business Rules & Validations
8.  Non-Functional Requirements (with Verification Method)
9.  Data Model (with Ownership, Cardinality, Invariants)
10. External Dependencies & Integrations [CONDITIONAL]
11. Migration & Transition Plan [CONDITIONAL]
12. Cross-PRD Dependencies [CONDITIONAL — multi-PRD only]
13. Phasing & Delivery Strategy
14. Decision Log [PROMOTED from optional appendix]
15. Open Questions & Assumptions
16. Glossary (with disambiguation)
    Appendix B: Deferred Items [OPTIONAL]
```

---

## What Does NOT Change

- Overall PRD structure and section progression
- The council's review/debate process (template is output-only)
- RFC 2119 language usage
- CONDITIONAL section rules
- Agent role files
- Ceremony flow (rounds 0-5)

## Implementation Scope

| Change | Lines Added | Lines Modified |
|--------|-----------|---------------|
| Agent Brief in Executive Summary | ~10 | 0 |
| Implementation Constraints section | ~30 | 0 |
| User Flow restructure | ~25 | ~20 (replace existing) |
| REQ block format + guidance | ~20 | ~10 (replace AC format) |
| Data Model enhancement | ~15 | ~15 (replace existing) |
| NFR Verification Method | ~5 | ~10 (modify table) |
| Decision Log promotion | ~10 | ~5 (move + enhance) |
| Glossary disambiguation | ~5 | ~5 (modify table) |
| Template Usage Notes updates | ~10 | 0 |
| **Total** | **~130** | **~65** |

Single file change: `references/prd-template.md`. Estimated final size: ~400 lines (from current ~284).
