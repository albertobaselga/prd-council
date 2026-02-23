# PRD Output Template

This is the structure the PM Lead uses to write the final PRD in Round 4. Not every section is required for every document — the PM Lead adapts based on the document's complexity and domain. Sections marked [CONDITIONAL] are included only when relevant.

---

```markdown
# [Product/Feature Name] — Product Requirements Document

**Version**: 1.0  
**Date**: [date]  
**Author**: PRD Council (PM Lead + Specialist Team)  
**Status**: Ready for Decomposition  
**Input Document**: [reference to original spec/brief]

---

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
and what does success look like? A busy executive should be able to read 
ONLY this section and understand the initiative.]

---

## 2. Problem Statement

### 2.1 The Problem
[Specific, evidence-based description of the problem being solved. 
Who has this problem? How do they experience it today? What's the cost 
of the problem (time, money, churn, operational burden)?]

### 2.2 Current State / Existing Alternatives  
[How do users solve this problem today? Competitor products, manual 
workarounds, spreadsheets, other tools. Why are these insufficient?]

### 2.3 Opportunity
[Why is NOW the right time to solve this? What's changed in the market, 
technology, or business that makes this initiative viable and urgent?]

---

## 3. Goals & Success Metrics

### 3.1 Primary Goal
[One clear sentence: what does success look like?]

### 3.2 Success Metrics

| Metric | Current Baseline | Target | Measurement Method | Timeframe |
|--------|-----------------|--------|-------------------|-----------|
| [metric 1] | [current value or "N/A"] | [target value] | [how measured] | [when] |
| [metric 2] | ... | ... | ... | ... |

### 3.3 Non-Goals
[Explicit list of things this initiative is NOT trying to achieve. 
This prevents scope creep from "wouldn't it be nice if..." additions.]

---

## 4. Users & Personas

### 4.1 Target Users

For each user type:

#### [Persona Name] — [Role]
- **Who they are**: [1-2 sentences]
- **Their primary goal**: [what they're trying to accomplish]
- **Frequency of use**: [daily / weekly / monthly / event-driven]
- **Technical literacy**: [low / medium / high]
- **Current pain points**: [specific frustrations with existing solutions]
- **Permissions/access level**: [what they can see and do]

### 4.2 Out-of-Scope Users [CONDITIONAL]
[User types explicitly NOT served by this version. Useful to prevent 
feature requests for segments we're intentionally deferring.]

---

## 5. Scope

### 5.1 In Scope
[Explicit list of what IS included in this initiative. Be specific enough 
that someone could verify "is X in scope?" without interpretation.]

### 5.2 Out of Scope
[Explicit list of what is NOT included. For each item, briefly note WHY 
it's excluded (deferred to V2, separate initiative, not needed, etc.)]

### 5.3 MVP Boundary
[Within the "In Scope" items, which are MUST-HAVE for first delivery 
vs. SHOULD-HAVE for subsequent iterations? The MVP must deliver 
standalone value — it's not a partially-built feature.]

## 5.4 Implementation Constraints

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

## 6. User Flows & Functional Requirements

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

---

## 7. Business Rules & Validations

[Rules that govern system behavior beyond individual flows. 
These are constraints that apply across the product.]

| Rule ID | Rule Description | Applies To | Example |
|---------|-----------------|------------|---------|
| BR-001 | [description] | [which flows/entities] | [concrete example] |
| BR-002 | ... | ... | ... |

---

## 8. Non-Functional Requirements

### 8.1 Performance
| Requirement ID | Requirement | Target | Verification Method | Priority |
|---------------|-------------|--------|-------------------|----------|
| NFR-01 | Page load time | < [X]ms (p95) | [exact test method — e.g., Lighthouse audit, 3G throttled] | MUST |
| NFR-02 | API response time | < [X]ms (p95) under [Y] concurrent users | [load test parameters] | MUST |

### 8.2 Scalability [CONDITIONAL]
[Expected load: concurrent users, data volume, growth projections.
Specific numbers, not "must scale."]

### 8.3 Security & Privacy
- Authentication: [method]
- Authorization: [model — RBAC, ABAC, etc.]
- Data encryption: [at rest, in transit]
- PII handling: [what data is PII, how it's protected, retention policy]
- Compliance: [GDPR, SOC2, HIPAA, etc. — only if applicable]

### 8.4 Availability & Reliability [CONDITIONAL]
- Uptime target: [X]%
- Acceptable downtime window: [when]
- Disaster recovery: [RPO/RTO targets]

### 8.5 Accessibility [CONDITIONAL]
[WCAG level, specific requirements, supported assistive technologies]

### 8.6 Internationalization [CONDITIONAL]
[Languages, locales, date/number formats, RTL support, translation workflow]

---

## 9. Data Model (Conceptual)

[NOT a database schema — a conceptual description of the key entities, 
their relationships, and their lifecycle. Enough for engineers to 
understand the domain, not enough to prescribe implementation.]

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

---

## [N]. Cross-PRD Dependencies [CONDITIONAL — multi-PRD related mode only; assign next available number after Data Model]

[Only include when this PRD is part of a related multi-PRD session.
Documents dependencies between this PRD and other PRDs in the bundle.]

| Dependency | This PRD Requires | From PRD | Section | Status |
|-----------|-------------------|----------|---------|--------|
| [description] | [what this PRD needs] | [other-prd-slug] | [section ref] | [Documented/TBD] |

For each dependency:
- What this PRD assumes the other PRD provides
- Whether the dependency is blocking (must ship first) or parallel-safe
- What happens if the other PRD's scope changes

---

## 10. External Dependencies & Integrations [CONDITIONAL]

| System | Purpose | Direction | Contract Status | Owner |
|--------|---------|-----------|-----------------|-------|
| [system 1] | [why we integrate] | [inbound/outbound/bidirectional] | [defined/TBD] | [team/vendor] |

For each integration, document:
- What data flows and in which direction
- Expected latency and availability SLA
- Failure handling: what happens when the integration is down
- Authentication mechanism

---

## 11. Migration & Transition Plan [CONDITIONAL]

[If replacing or modifying an existing system:]
- What existing data needs to migrate?
- What's the migration strategy (big bang, gradual, parallel run)?
- What's the rollback plan?
- How are existing users transitioned?

---

## 12. Phasing & Delivery Strategy

### Phase 1 (MVP): [name/theme]
**Goal**: [what value this phase delivers independently]
**Includes**: [list of features/flows from sections above]
**Success gate**: [how we know Phase 1 is done and working]

### Phase 2: [name/theme] [CONDITIONAL]
**Goal**: ...
**Depends on**: Phase 1 completion + [any other dependencies]
**Includes**: ...

---

## 13. Open Questions & Assumptions

### Assumptions
[Decisions the council made based on reasonable assumptions rather 
than confirmed facts. Each assumption is a risk if wrong.]

| # | Assumption | Impact if Wrong | Validation Plan |
|---|-----------|-----------------|-----------------|
| A1 | [assumption] | [what changes] | [how to verify] |

### Open Questions
[Questions that were not resolved during the council process. 
These are known unknowns that need resolution before or during development.]

| # | Question | Needed By | Who Can Answer |
|---|----------|-----------|----------------|
| Q1 | [question] | [before epic decomposition / during dev / before launch] | [person/team] |

---

## 14. Decision Log

[Every significant product decision made during the PRD process.
AI agents MUST NOT re-question decisions listed here unless new
information directly contradicts the recorded rationale.]

| ID | Decision | Options Considered | Chosen | Rationale | Context |
|----|----------|--------------------|--------|-----------|---------|
| D-01 | [decision] | A: ... / B: ... | A | [why this option won] | [what situation triggered this decision] |

---

## 15. Glossary

| Term | Definition | Not To Be Confused With |
|------|-----------|------------------------|
| [term 1] | [precise definition in the context of THIS product] | [most likely misinterpretation — e.g., "Not a browser session"] |
| [term 2] | ... | ... |

---

## Appendix A: Deferred Items [OPTIONAL]

[Items explicitly removed from scope with context for future consideration]

| Item | Why Deferred | Revisit When |
|------|-------------|--------------|
| [item 1] | [reason] | [trigger/date] |

## Appendix B: Deferred Items (with Cost Assessment)

[Items deferred from the original document with full traceability.
Every deferred original feature MUST have human approval.]

| Item | FI-ID | Why Deferred | Cost of Deferral | Approved By | Revisit When |
|------|-------|-------------|-----------------|-------------|--------------|
| [item] | FI-XXX | [reason for deferral] | [what users/product loses] | [Human (Round 3, D-XX) or Council] | [trigger/date] |

**Approval rules:**
- **Original features** (in the input document): "Approved By" MUST be "Human (Round 3, D-XX)" — council cannot unilaterally defer these
- **Council-added features** (not in the original): "Approved By" can be "Council"
```

---

## Template Usage Notes

- **Sections marked [CONDITIONAL]**: Include only when the content is relevant. A simple internal feature doesn't need Disaster Recovery. An API-only product doesn't need Accessibility (at the API level).
- **The PM Lead adapts the template** to fit the product. Not every product has external integrations or needs migration plans. Adding empty sections reduces signal.
- **Section numbering is for reference** — teams will refer to "Section 6.1" during decomposition. Keep it stable.
- **Acceptance Criteria format**: Always use checkbox format so they can be directly transferred to story acceptance criteria during decomposition.
- **RFC 2119 language**: Use MUST (required), SHOULD (recommended, needs justification to skip), MAY (optional) consistently throughout.
- **Agent Brief**: Always include — it's the structured TL;DR that agents parse first. Keep it under 10 lines. Reference constraint IDs (TC-01, BC-01) rather than repeating constraint text.
- **Implementation Constraints**: Include when real-world limits exist (existing services, deadlines, compatibility). Omit only if there are genuinely no constraints. Every constraint MUST have Rationale + Impact.
- **REQ blocks**: Use for every requirement — functional and non-functional. The Given/When/Then format in acceptance criteria is mandatory, not optional. Each REQ gets a unique ID (REQ-[section]-[number]).
- **Flow IDs and Depends On**: Use FLOW-[number] IDs and explicit dependency chains. This enables agents to sequence implementation work correctly.
- **Data Model Invariants**: Express as testable assertions. Implementation agents SHOULD write automated tests for each invariant.
- **Decision Log**: Required section, not optional. Every decision that narrowed scope, chose between options, or resolved a debate MUST be recorded. The "Context" column is critical — it tells agents WHEN a decision applies.
- **Glossary disambiguation**: The "Not To Be Confused With" column should list the most likely misinterpretation for each term, especially when the term has a common programming meaning that differs from its domain meaning.
- **Cross-PRD Dependencies**: Only include in multi-PRD related mode. Documents what this PRD needs from other PRDs in the same bundle — it's critical for decomposition teams to understand inter-PRD sequencing.
- **Appendix B vs Appendix A**: Appendix A lists items the council decided to exclude (no traceability needed). Appendix B lists features from the original document that were deferred — these require FI-ID tracking, cost assessment, and human approval for original features. If a deferred item has an FI-ID, it belongs in Appendix B, not Appendix A.
