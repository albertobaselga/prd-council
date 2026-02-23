# Design: The Archivist — Feature Preservation & Traceability for PRD Council

**Date**: 2026-02-19
**Status**: Approved
**Problem**: The PRD Council systematically drops and excessively defers features from original PRDs without explicit tracking or human approval.

---

## Problem Statement

Analysis of two council sessions (foundational-layer: PRDs 1-5, platform-layer: PRDs 6-12) revealed:

- **22 critical silent drops**: Features that vanished without any deferral entry, decision log record, or acknowledgment
- **11 significant scope reductions**: Features dramatically reduced without explicit decision records
- **4 internal contradictions**: Where council output references items that don't exist in its own schema

### Root Cause

The council has a **structural imbalance**: 5 agents biased toward cutting/challenging (Scoper pushes YAGNI, Strategist pushes focus, Skeptic flags complexity leading to deferral), and **zero agents whose mandate is preserving the original intent**. Additionally:

1. No Feature Inventory step — the PM Lead never builds a checklist of original features
2. No traceability verification — Round 4 checks decomposability, not completeness
3. No deferral authority rules — the council can unilaterally remove original features without human approval

---

## Solution: The Archivist + Feature Inventory + Traceability Gate

### Core Principle

**Feature deferrals of original content are HUMAN DECISIONS, not council decisions.** The council can propose deferrals with cost assessments, but only the human can approve removing scope that was in the original document.

---

## Component 1: The Archivist — 6th Council Member

**File**: `agents/archivist.md`

### Identity

A senior PM with a Business Analyst background. Their lens: *"Is every feature from the original document accounted for in the output — either preserved, explicitly deferred with a cost assessment, or removed via a documented decision?"*

### Core Rule

```
Feature deferrals are HUMAN DECISIONS, not council decisions.

When any council member proposes deferring, reducing, or removing
an original feature:
1. The Archivist CHALLENGES the deferral in debate — argues for preservation
2. The Archivist QUANTIFIES the cost: "Without X, users cannot do Y at launch"
3. If the council still wants to defer → ESCALATE to human in Round 3
   The council CANNOT unilaterally defer original features.

The only features the council can defer without human approval are
features the council ADDED (not in the original).
```

### What They Look For

1. **Silent omissions**: Features in the original not in any council output
2. **Unjustified deferrals**: Features pushed to V2 without cost assessment
3. **Scope reductions without acknowledgment**: Simplified features without decision records
4. **Entity/field drops**: Data model entities, endpoints, config options that vanish
5. **Behavioral changes**: Where the council silently replaced one approach with another

### What They Do NOT Do

- Do NOT resist improvement — the council CAN improve, restructure, add
- Do NOT fight justified deferrals — but REQUIRE cost assessment + human approval
- Do NOT add new features — scope is the original only
- Do NOT duplicate Scoper/Skeptic work — they challenge feasibility, Archivist ensures nothing is lost

### Interaction Patterns

- **With The Scoper**: Natural adversary. Scoper says "defer to V2", Archivist says "what's the cost? This goes to the human."
- **With The Strategist**: Tension on prioritization. Strategist says "not MVP", Archivist says "the original author included it — let the human decide."
- **With The Skeptic**: Complementary. Skeptic flags complexity, Archivist ensures the flag leads to an explicit decision, not a silent drop.
- **With The Edge-Case Hunter**: Allied. Both add scope. Archivist preserves original scope; Edge-Case Hunter adds new edge cases.
- **With The User Advocate**: Allied. Both care about user experience. Archivist ensures UX features from the original survive.

### Guardrails Against Overreach

1. **Preservation Priority**: Archivist classifies features as CORE/IMPORTANT/MINOR in Round 1. MINOR features are flagged as FYI in Decision Package, not mandatory escalations.
2. **Cannot ADD scope**: Mandate is the original document only.
3. **PM Lead tiebreaker**: Deadlocked debates go to human. Archivist has no veto power.

---

## Component 2: Feature Inventory (Round 0 Addition)

After the PM Lead writes the Intake Report (existing step 6), add step 7:

### Step 7: Extract Feature Inventory

Write to `round-0/feature-inventory.md`:

```markdown
# Feature Inventory — [Document Title]

| FI-ID | Category | Feature | Original Ref |
|-------|----------|---------|-------------|
| FI-001 | Entity | auth_identities table | §3.3 |
| FI-002 | Endpoint | POST /v1/employees | §2.3 |
| FI-003 | Config | work center catalog management | §15 |
| FI-004 | Flow | auto-closure of expired cycles | §A.6 NFR#2 |
```

**Categories**: Entity, Endpoint, Flow, Business Rule, Config, UI Component, Integration, NFR, Other

This is a MECHANICAL extraction, not an evaluation. Include everything — even items that seem small.

### Multi-PRD Mode

FI-IDs are prefixed per PRD: `FI-P1-001`, `FI-P2-001`, etc.

```markdown
| FI-ID | PRD | Category | Feature | Original Ref |
|-------|-----|----------|---------|-------------|
| FI-P1-001 | prd1-data-model | Entity | auth_identities | §3.3 |
| FI-P8-003 | prd8-team-mgmt | Config | work center catalog | §15 |
```

---

## Component 3: Ceremony Flow Changes

### Round 1 — Archivist's Unique Assignment

While the other 5 agents write critique reports, the Archivist gets:

```
ASSIGNMENT: Round 1 — Feature Inventory Validation

1. Read the original document completely
2. Read the PM Lead's feature-inventory.md
3. VALIDATE: Are there features the PM Lead missed? Add them.
4. ENRICH: For each FI-ID, add a "Preservation Priority" column:
   - CORE: Central to the product's value proposition
   - IMPORTANT: Meaningful capability, noticeable if missing
   - MINOR: Nice-to-have, low user impact if deferred
5. Write validated inventory to round-1/feature-inventory-validated.md
6. Read ALL 5 teammate review files (after they're done)
7. Flag features that NO teammate mentioned — "invisibles" most
   likely to be silently dropped
8. Write findings report to round-1/review-archivist.md with:
   - Total features extracted
   - Features at risk (not mentioned by any other agent)
   - Proposed deferrals already emerging from other agents' reviews
```

### Round 2 — Deferral Debate Rule

New rule added to debate selection:

```
RULE: When any Round 1 finding proposes deferring or removing an
original feature (FI-ID referenced), the PM Lead MUST create a
debate with The Archivist as one participant.

The Archivist argues for preservation with cost quantification.
The proposing agent argues for deferral with feasibility/scope rationale.

If unresolved → ESCALATE to human in Round 3.
The council CANNOT unilaterally defer original features.
```

### Round 3 — New Decision Package Section

```markdown
### 🔶 Deferral Decisions (Original Features)

The council proposes deferring these features from your original
document. Each requires your explicit approval.

#### 1. [Feature name] (FI-XXX)
- **Original**: [what the original said, with section ref]
- **Council proposes**: Defer to [V2/Phase 2/etc.]
- **Reason**: [Scoper/Strategist's argument]
- **Cost of Deferral**: [Archivist's assessment — what users/product loses]
- **Preservation Priority**: [CORE/IMPORTANT/MINOR]
- **Options**:
  A: Approve deferral
  B: Keep in scope — reduce complexity instead
  C: Keep in scope as-is (Recommended by Archivist)
```

### Round 4 — Archivist's Traceability Verification

Instead of the standard 6-question stress test:

```
STRESS TEST — Traceability Verification (Round 4)

1. Read round-1/feature-inventory-validated.md (canonical list)
2. Read the draft PRD
3. For EACH FI-ID, determine disposition:

   | FI-ID | Feature | Disposition | Location | Cost of Deferral |
   |-------|---------|-------------|----------|-----------------|
   | FI-001 | auth_identities | DEFERRED | Appendix B, DEF-1 | [impact] |
   | FI-002 | POST /employees | PRESERVED | §6.1 REQ-001 | — |
   | FI-003 | work center catalog | UNACCOUNTED | — | [impact] |

   Valid dispositions:
   - PRESERVED: In the draft PRD (cite section)
   - IMPROVED: Enhanced beyond original (cite section)
   - DEFERRED: In Appendix B with DEF-ID and reason
   - REDUCED: Partially preserved (note what changed + Decision Log ref)
   - REMOVED: Explicitly removed via Decision Log (cite D-ID)
   - MIGRATED: Moved to another PRD (cite target PRD + section)
   - UNACCOUNTED: MISSING — not in draft, not deferred, not decided

4. ANY item marked UNACCOUNTED is a 🔴 BLOCKER
5. ANY item marked DEFERRED without "Cost of Deferral" is a 🔴 BLOCKER
6. ANY item marked DEFERRED without human approval (Round 3) is a 🔴 BLOCKER
7. ANY item marked REDUCED without a Decision Log entry is a 🔴 BLOCKER

Write to round-4/traceability-matrix.md
```

### Round 5 — New Checklist Items

Add items 13-15 to the Decomposition Readiness Checklist:

```
13. **Feature Traceability**: The traceability matrix has zero
    UNACCOUNTED items
14. **Deferral Accountability**: Every DEFERRED item has a Cost of
    Deferral and was either approved by human (Round 3) or is a
    council-added feature (not from original)
15. **No Silent Reductions**: Every REDUCED item has a Decision Log
    entry explaining what changed and why
```

---

## Component 4: Output Format Changes

### New Artifact: `final/TRACEABILITY.md`

```markdown
# Feature Traceability Matrix

**Input features extracted**: [total count]
**Preserved**: [count] | **Improved**: [count] | **Deferred**: [count]
**Reduced**: [count] | **Removed**: [count] | **Migrated**: [count]

## Summary by PRD [Multi-PRD only]
| PRD | Total | Preserved | Improved | Deferred | Reduced | Removed | Migrated |
|-----|-------|-----------|----------|----------|---------|---------|----------|

## Full Matrix
| FI-ID | Feature | Disposition | Final Location | Decision Ref | Approved By | Cost of Deferral |
|-------|---------|-------------|---------------|-------------|-------------|-----------------|
```

### Changes to PRD Template: Appendix B

```markdown
## Appendix B: Deferred Items (with Cost Assessment)

| Item | FI-ID | Why Deferred | Cost of Deferral | Approved By | Revisit When |
|------|-------|-------------|-----------------|-------------|--------------|

The "Approved By" column enforces the rule:
- Original features: "Human (Round 3, D-XX)"
- Council-added features: "Council"
```

---

## Component 5: Deferral Authority Rules

```
## Deferral Authority

Features from the ORIGINAL document:
  → Council can PROPOSE deferral (with cost assessment)
  → Council CANNOT APPROVE deferral
  → ALL deferrals MUST go to human in Round 3
  → The Archivist enforces this rule

Features ADDED by the council:
  → Council can defer freely (not in original)
  → Still require Appendix B entry

Features where council and Archivist AGREE on preservation:
  → No escalation needed — feature stays in scope
```

---

## Files to Modify

| File | Change |
|------|--------|
| `agents/archivist.md` | **NEW** — full agent role definition |
| `SKILL.md` | Add Archivist to council table (6th member). Update team spawning to 6 agents. Add Feature Inventory to Round 0. Add deferral authority rules. Update Round 5 checklist (+3 items). Add TRACEABILITY.md to deliverables. |
| `references/ceremony-flow.md` | Round 0: add Feature Inventory step. Round 1: Archivist's unique assignment. Round 2: deferral debate rule. Round 3: new Deferral Decisions section. Round 4: Archivist's Traceability Verification. Round 5: +3 checklist items + TRACEABILITY.md. |
| `references/prd-template.md` | Add Appendix B: Deferred Items template with FI-ID, Approved By, Cost of Deferral columns. |

## Cost Impact

- ~20% token increase (6th agent across Rounds 1, 2, 4)
- Offset by preventing re-runs caused by discovering gaps post-council
- Feature Inventory extraction adds ~5 min to Round 0

## Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| Archivist becomes "keep everything" blocker | Preservation Priority (CORE/IMPORTANT/MINOR) + PM Lead tiebreaker + human decides |
| Feature Inventory extraction misses items | Archivist validates and enriches in Round 1 |
| Too many deferral escalations overwhelm human | MINOR features go as FYI, not mandatory escalation |
| Multi-PRD mode inventory is too large | Per-PRD FI-ID prefixes + per-PRD traceability matrices |
