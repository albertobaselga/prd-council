# Ceremony Flow — Detailed Round Protocol

This document describes the exact protocol for each round of the PRD Council. The PM Lead follows this as the ceremony playbook.

---

## Overview

| Round | Name | Actors | Input | Output | Gate |
|-------|------|--------|-------|--------|------|
| 0 | Intake & Triage | PM Lead solo | Raw document | Intake Report + Human confirmation | Human says "proceed" |
| 1 | Independent Deep Review | 6 teammates in parallel | Document + Intake Report | 6 specialist reports → Issue Register | All 6 reports received and consolidated |
| 2 | Cross-Examination & Debate | Teammates debate each other | Consolidated Issue Register | Decision Package (resolved + escalated) | All BLOCKERS either resolved or escalated |
| 3 | Human Arbitration | PM Lead ↔ Human | Decision Package | Human decisions on all escalated items | All decisions made, no open BLOCKERs |
| 4 | Final Draft & Stress Test | PM Lead writes, teammates stress-test | All resolutions + human decisions | Draft PRD + stress test results | Zero BLOCKERs in stress test |
| 5 | Sign-off & Output | PM Lead finalizes | Stress-tested draft | Final PRD + Readiness Checklist | Checklist passes |

---

## Round 0: Intake & Triage — Detailed Protocol

**Duration**: 1 pass, no iteration
**Actors**: PM Lead only

### Steps

1. **Create the artifacts workspace**:
   ```bash
   mkdir -p .prd-council/[slug]/{input,round-0,round-1,round-2,round-3,round-4,round-5,final}
   ```
   Where `[slug]` is a kebab-case version of the document name (e.g., `user-auth-spec`).

2. **Read the input completely** and **copy it** to `.prd-council/[slug]/input/original.md`
   - If file: read and copy to workspace
   - If pasted text: write to workspace file
   - If URL: fetch, read, and save to workspace
   - If multiple sources (same document): combine into a single workspace file, noting sources
   - **If multiple separate PRDs (Multi-PRD mode)**: Copy each to `input/[prd-slug].md`. Then create `input/combined-input.md`:
     ```markdown
     <!-- PRD: [prd-1-slug] -->
     # [PRD 1 Title]
     [full content of prd-1]

     ---

     <!-- PRD: [prd-2-slug] -->
     # [PRD 2 Title]
     [full content of prd-2]
     ```
     The `<!-- PRD: [slug] -->` comment markers allow agents to tag findings by PRD during review.

3. **Take structured notes**:
   - What is the product/feature trying to accomplish?
   - Who are the intended users?
   - What's the apparent scope (small feature vs full product)?
   - What jumped out as well-defined?
   - What jumped out as vague or missing?

4. **Classify** using these criteria:
   | Classification | Signals |
   |---|---|
   | `raw_idea` | No structure, informal language, < 1 page, missing entire sections |
   | `draft_spec` | Has headings/structure, some requirements exist, but significant gaps in specificity |
   | `near_final_prd` | Full structure, most requirements present, needs edge cases and terminology tightening |

5. **Calibrate round intensity**:
   - `raw_idea` → Deep rounds, council will need to help GENERATE content, not just review
   - `draft_spec` → Standard rounds, council reviews and challenges existing content
   - `near_final_prd` → Light rounds, council focuses on edge cases, terminology, and decomposition readiness

6. **Write the Intake Report** to `.prd-council/[slug]/round-0/intake-report.md`
   - **Multi-PRD addition**: Include a **PRD Inventory** section in the intake report:
     ```markdown
     ### PRD Inventory
     | # | PRD Title | Slug | Classification | Key Focus |
     |---|-----------|------|---------------|-----------|
     | 1 | [title] | [slug] | [classification per PRD] | [focus] |

     **Relationship Mode**: [to be determined by human in step 7]
     ```

7. **Present Intake Report** to human (inline in conversation) and use **`AskUserQuestion`** to get confirmation:
   - Option 1: "Proceed with council review" (Recommended)
   - Option 2: "Adjust focus areas before proceeding"
   - Option 3: "I need to provide additional context first"

   **Multi-PRD mode** — replace the above options with:
   - Option 1: "Proceed — PRDs are independent" (Recommended)
   - Option 2: "Proceed — PRDs are related (cross-reference for consistency)"
   - Option 3: "Adjust focus areas before proceeding"
   - Option 4: "I need to provide additional context first"

   Record the chosen relationship mode in the intake report's PRD Inventory section.

   WAIT for human response. If human selects "Adjust" or "Additional context", address their input, then re-ask.

8. **Extract Feature Inventory** (before presenting to human) — Write to `.prd-council/[slug]/round-0/feature-inventory.md`

   This is a MECHANICAL extraction — include every concrete feature, entity, endpoint, flow, business rule, config option, UI component, integration, and NFR from the input document. Do NOT evaluate or prioritize; that's the Archivist's job in Round 1.

   ```markdown
   # Feature Inventory — [Document Title]

   | FI-ID | Category | Feature | Original Ref |
   |-------|----------|---------|-------------|
   | FI-001 | Entity | [entity name] | §[section] |
   | FI-002 | Endpoint | [endpoint description] | §[section] |
   | FI-003 | Flow | [flow description] | §[section] |
   | FI-004 | Business Rule | [rule description] | §[section] |
   ```

   **Categories**: Entity, Endpoint, Flow, Business Rule, Config, UI Component, Integration, NFR, Other

   **Multi-PRD mode**: Prefix FI-IDs per PRD (`FI-P1-001`, `FI-P2-001`, etc.) and add a PRD column:
   ```markdown
   | FI-ID | PRD | Category | Feature | Original Ref |
   |-------|-----|----------|---------|-------------|
   | FI-P1-001 | prd1-data-model | Entity | auth_identities | §3.3 |
   ```

---

## Round 1: Independent Deep Review — Detailed Protocol

**Duration**: Parallel execution, all 6 agents
**Actors**: All teammates

### Spawn Sequence

All 6 agents are spawned simultaneously via `Task(team_name=..., name="the-[role]", subagent_type="general-purpose")`. **Critical**: Teammates have separate context windows. The PM Lead MUST embed role content and provide file paths in each teammate's spawn prompt — teammates cannot see the lead's conversation history.

Each teammate's spawn prompt must include:

```
ASSIGNMENT: Round 1 — Independent Deep Review

WORKSPACE: .prd-council/[slug]/
(All files you read and write live under this directory)

YOUR ROLE:
[EMBED the full content of agents/{name}.md here — do NOT tell the teammate to "read" it]

DOCUMENT TO REVIEW: Read the file at .prd-council/[slug]/input/original.md
(Multi-PRD mode: Read .prd-council/[slug]/input/combined-input.md instead — this contains all PRDs with <!-- PRD: [slug] --> markers. Tag your findings by PRD slug when referencing specific sections.)
INTAKE CONTEXT: Read the file at .prd-council/[slug]/round-0/intake-report.md

PM LEAD NAME: [your agent name — use this as the recipient for all SendMessage calls to me]

COUNCIL RULES (you MUST follow these):
- Be specific, never vague: "This is unclear" is NOT valid. "Section 3.2 says 'fast response time' — what's the target latency?" IS valid.
- Cite the document: Every observation must reference a specific section, sentence, or gap.
- Propose, don't just criticize: Every issue must include a concrete resolution or a bounded question.
- Engage with teammates: Challenge or build on each other's claims directly.
- Be intellectually honest: If something is good, say so. No thoroughness theater.
- Respect YAGNI: Do not demand specs for things the document explicitly scopes out.

INSTRUCTIONS:
1. You are a specialist PM on a council reviewing a product document
2. Read the document and intake report from the file paths above
3. Analyze the document from your specialist perspective (defined in YOUR ROLE above)
4. WRITE your findings report to: .prd-council/[slug]/round-1/review-[your-role].md
5. Limit to TOP 10 findings, ranked by severity and impact
6. Do NOT pad with trivial observations — quality over quantity
7. Note any cross-cutting concerns outside your specialty as "flags for teammates"
8. Flag any **implementation constraints** you discover (technical limits, business deadlines, compatibility requirements) — the PM Lead needs these for §5.4
9. Flag any **cross-cutting business rules** (validation rules, invariants that must always be true) — the PM Lead needs these for §7
10. After writing the file, send a SendMessage to the PM Lead with:
   - summary: "Round 1 review complete: [X] findings, [Y] blockers"
   - content: the file path you wrote to

IMPORTANT: Write ALL findings to the file. The SendMessage is just a notification.
Files survive context compaction — message content does not.

OUTPUT FORMAT (use this exact structure):
## Round 1 Review — [Your Agent Name]

### Summary Assessment
[2-3 sentences]

### Findings (max 10, prioritized by impact)

#### Finding 1: [descriptive title]
- **Reference**: Section X.Y / [or "MISSING"]
- **Severity**: BLOCKER | IMPORTANT | SUGGESTION
- **Issue**: [precise description]
- **Impact on Epics**: [downstream decomposition impact]
- **Proposed Resolution**: [concrete suggestion]
- **OR Question for Human**: [bounded question with options]

[Repeat for each finding]

### Cross-Cutting Flags
[issues outside your domain — flag for teammates]
```

#### The Archivist — Unique Round 1 Assignment

The Archivist gets a DIFFERENT spawn prompt from the other 5 agents. Instead of the standard review assignment, use this:

```
ASSIGNMENT: Round 1 — Feature Inventory Validation

WORKSPACE: .prd-council/[slug]/
(All files you read and write live under this directory)

YOUR ROLE:
[EMBED the full content of agents/archivist.md here]

DOCUMENT TO REVIEW: Read the file at .prd-council/[slug]/input/original.md
(Multi-PRD mode: Read .prd-council/[slug]/input/combined-input.md instead)
INTAKE CONTEXT: Read the file at .prd-council/[slug]/round-0/intake-report.md
FEATURE INVENTORY: Read the file at .prd-council/[slug]/round-0/feature-inventory.md

PM LEAD NAME: [your agent name — use this as recipient for all SendMessage calls to me]

COUNCIL RULES: [DUPLICATE the full COUNCIL RULES section from the standard spawn prompt]

INSTRUCTIONS:
1. Read the original document completely
2. Read the PM Lead's feature-inventory.md
3. VALIDATE: Are there features the PM Lead missed? Add them.
4. ENRICH: For each FI-ID, add a "Preservation Priority" column:
   - CORE: Central to the product's value proposition
   - IMPORTANT: Meaningful capability, noticeable if missing
   - MINOR: Nice-to-have, low user impact if deferred
5. Write the validated and enriched inventory to:
   .prd-council/[slug]/round-1/feature-inventory-validated.md
6. WAIT for all 5 teammate review files to be written (you will receive
   SendMessage notifications as each completes). Then read ALL 5 files:
   - round-1/review-strategist.md
   - round-1/review-user-advocate.md
   - round-1/review-scoper.md
   - round-1/review-edge-case-hunter.md
   - round-1/review-skeptic.md
7. FLAG features that NO teammate mentioned — these "invisibles" are most
   likely to be silently dropped in later rounds
8. Write your findings report to: .prd-council/[slug]/round-1/review-archivist.md

OUTPUT FORMAT (use this exact structure):
## Round 1 Review — The Archivist

### Feature Inventory Summary
- **Total features extracted**: [count]
- **PM Lead inventory**: [count original] → **Validated**: [count after additions]
- **Preservation Priority breakdown**: [X] CORE / [Y] IMPORTANT / [Z] MINOR

### Features at Risk (not mentioned by any teammate)
| FI-ID | Feature | Priority | Risk |
|-------|---------|----------|------|
| FI-XXX | [feature] | CORE | No teammate referenced this feature |

### Proposed Deferrals Emerging from Teammates
| FI-ID | Feature | Proposed By | Their Argument | Preservation Priority |
|-------|---------|------------|----------------|----------------------|
| FI-XXX | [feature] | [agent] | [their reasoning] | CORE — MUST escalate |

### Cross-Cutting Flags
[issues outside your domain — flag for teammates]

IMPORTANT: Write ALL findings to the file. The SendMessage is just a notification.
After writing both files (validated inventory + review), send a SendMessage to the PM Lead:
  summary: "Round 1 review complete: [X] features validated, [Y] at risk, [Z] deferrals emerging"
  content: "round-1/feature-inventory-validated.md and round-1/review-archivist.md"
```

### PM Lead Processing (after all 6 notifications received)

1. **Read all 6 review files** from `round-1/review-*.md`, taking notes on:
   - Issues flagged by multiple agents (high confidence)
   - Contradictions between agents (debate topics for Round 2)
   - Gaps no agent covered (PM Lead adds their own)
   - The Archivist's risk flags (features at risk of silent drop)
   - Deferral proposals that need Archivist-vs-proposer debates in Round 2

2. **Read the validated Feature Inventory** from `round-1/feature-inventory-validated.md` — this is the canonical feature list for all subsequent rounds

3. **Write the Issue Register** to `round-1/issue-register.md` (single ordered list):
   ```
   | # | Title | Severity | Raised By | Category | Status | Resolution |
   |---|-------|----------|-----------|----------|--------|------------|
   | 1 | No success metrics defined | 🔴 | Strategist, Scoper | Purpose & Goals | Open | — |
   | 2 | Payment failure flow undefined | 🔴 | Edge-Case Hunter, Skeptic | Edge Cases | Open | — |
   | ... | | | | | |
   ```

4. **Identify Round 2 debate topics**: Issues where agents disagree or where findings create tensions

---

## Round 2: Cross-Examination & Debate — Detailed Protocol

**Duration**: Variable (depends on number of debates)
**Actors**: PM Lead orchestrates, teammates debate each other

### Debate Selection

The PM Lead selects debates based on:

1. **All 🔴 BLOCKER issues** that aren't immediately resolvable must be debated
2. **Issues where agents disagree** — conflicting findings need resolution
3. **Scope tension issues** — where one agent wants more and another wants less
4. **Debate all issues the PM Lead considers important** — no hard cap; prioritize by impact and relevance
5. **Deferral debates (MANDATORY)**: When any Round 1 finding proposes deferring or removing an original feature (FI-ID referenced), the PM Lead MUST create a debate with **The Archivist** as one participant. The Archivist argues for preservation with cost quantification. The proposing agent argues for deferral. If unresolved → ESCALATE to human in Round 3. The council CANNOT unilaterally defer original features.

### Debate Execution

For each debate, the PM Lead:

1. **Creates the debate file** at `round-2/debate-NN-[title-slug].md` with the initial context:
   ```markdown
   # Debate NN: [Issue Title]
   **Participants**: [Agent A] + [Agent B]
   **Issue Register ref**: #[issue number]

   ## Context
   [Agent A] found: [summary of their finding]
   [Agent B] found: [summary of their finding / conflicting view]

   ---
   ## Positions
   (Participants append below)
   ```

2. **Creates a tracking task** via `TaskCreate` with the debate title (for status tracking)

3. **Sends `SendMessage` to Agent A FIRST** (waking the idle teammate). Agent A writes their opening position, then messages Agent B to begin. This **staggered start** prevents two agents from writing to the same file simultaneously.

   **Message to Agent A:**
```
DEBATE ASSIGNMENT: [Issue Title]

YOUR ROLE REMINDER: You are The [Role] — [one-line lens from their agent file].
Argue from your specialist perspective.

WORKSPACE: .prd-council/[slug]/
DEBATE FILE: round-2/debate-NN-[title-slug].md (read it, then append your positions)
ISSUE REGISTER: round-1/issue-register.md (read for full context)
ORIGINAL DOCUMENT: input/original.md (Multi-PRD mode: input/combined-input.md instead)
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]

YOUR OPPONENT: [Agent B name]
YOU GO FIRST: Write your opening position, then send a SendMessage to [Agent B name]
with your summary + debate file path. They will respond after reading yours.

RULES:
1. Read the debate file for the context of both positions
2. Append your opening position to the debate file under "## Positions"
   with a heading like "### [Your Name] — Opening Position"
3. Send a SendMessage to your opponent: summary of your position + debate file path
4. When your opponent responds, read their addition in the debate file
5. Append your response under "### [Your Name] — Response"
6. Maximum 4 appends to the debate file total (2 per agent: opening + one response). If no resolution after 4 appends, escalate.
7. Challenge the other's position directly — don't just restate yours
8. Propose the simplest resolution that addresses both concerns

OUTCOME AUTHORSHIP: If you are the one who proposes the final resolution that
both sides accept, YOU write the "## Outcome" section. The other agent confirms
agreement via SendMessage to the PM Lead. Only ONE agent writes the outcome.

Outcome format (append under "## Outcome"):
- ✅ RESOLVED: [what you agreed on]
- OR ⬆️ ESCALATE: [decision question for human, with options A/B/C and tradeoffs]
- OR ❌ DISMISSED: [why this isn't actually a real issue]

Then send a SendMessage to the PM Lead: "Debate NN complete: [RESOLVED|ESCALATE|DISMISSED] → round-2/debate-NN-[slug].md"
```

   **Message to Agent B** (sent AFTER Agent A's message, so B knows to wait):
```
DEBATE ASSIGNMENT: [Issue Title]

YOUR ROLE REMINDER: You are The [Role] — [one-line lens from their agent file].
Argue from your specialist perspective.

WORKSPACE: .prd-council/[slug]/
DEBATE FILE: round-2/debate-NN-[title-slug].md
ISSUE REGISTER: round-1/issue-register.md (read for full context)
ORIGINAL DOCUMENT: input/original.md (Multi-PRD mode: input/combined-input.md instead)
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]

YOUR OPPONENT: [Agent A name]
WAIT FOR THEIR OPENING: [Agent A name] writes first. You will receive a SendMessage
from them when their opening position is written. Then read the debate file and respond.

RULES: [PM Lead: DUPLICATE the full RULES section from Agent A's message here.
Agent B has a separate context window and cannot see Agent A's message.]

OUTCOME AUTHORSHIP: If you are the one who proposes the final resolution that
both sides accept, YOU write the "## Outcome" section. The other agent confirms
agreement via SendMessage to the PM Lead. Only ONE agent writes the outcome.
```

**Note on teammate lifecycle**: Teammates spawned in Round 1 remain alive but idle between rounds. The `SendMessage` wakes them up for Round 2 work. Do NOT re-spawn teammates.

### PM Lead Monitoring Rules

- **Do NOT intervene** unless a debate goes circular (same arguments repeated)
- **Do intervene** if agents get bogged down in technical implementation (redirect to product requirements)
- **Read debate files** to monitor progress — the full debate is on disk, not in messages
- **Update the Issue Register** (`round-1/issue-register.md`) — set Status AND fill the Resolution column with a one-line summary of what was decided (e.g., "MVP includes auth, defers SSO to V2")
- **Before compiling Decision Package**: Run `TaskList` to verify ALL debate tasks show status `completed`. Do not proceed until every debate task is done. After context compaction, TaskList is the reliable source of truth for debate completion — not message count in memory.

---

## Round 3: Human Arbitration — Detailed Protocol

**Duration**: Depends on human availability
**Actors**: PM Lead ↔ Human

### Presentation Format

Write the Decision Package to `round-2/decision-package.md`, then present to the human inline. Decisions grouped by impact, highest first:

```
## Council Decision Package

### Summary
- Reviewed: [X] issues across [Y] categories
- Resolved by council: [A] issues
- Need your input: [B] decisions
- Need additional information: [C] questions

### 🟡 Decisions Needed (in order of impact)

#### 1. [Most impactful decision title]
...

### ❓ Information Requests
...

### ✅ Resolved by Council (FYI)
[Brief list — human should review but no action needed]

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

[Repeat for each proposed deferral of an original feature.
MINOR features appear as FYI items, not mandatory escalations.]
```

### Zero-Escalation Shortcut

If ALL debates resolved without escalation (no ESCALATE outcomes in any debate file):

1. Present the Decision Package as **FYI-only** — no `AskUserQuestion` needed
2. Still write `round-3/human-decisions.md` with this content:
   ```markdown
   # Human Decisions — Round 3

   No decisions required — all issues resolved by council debate.

   | # | Issue Register Ref | Decision | Rationale | Decided By |
   |---|-------------------|----------|-----------|------------|
   | — | — | No escalations | All BLOCKER issues resolved in Round 2 debates | Council |
   ```
3. Proceed directly to Round 4

This file MUST exist even when empty — Round 4's input file list requires it.

### Collecting Decisions via `AskUserQuestion`

For EACH escalated decision, use `AskUserQuestion` with the council's proposed options. Example:

```
Question: "How should we handle [decision title]?"
Options:
  A: [Council-recommended option] (Recommended) — [tradeoff]
  B: [Alternative option] — [tradeoff]
  C: [Alternative option] — [tradeoff]
```

Present decisions one at a time or in small batches (max 4 per `AskUserQuestion` call, which is the tool's limit).

### Persisting Decisions to Disk (CRITICAL)

After collecting ALL human decisions, **before proceeding to Round 4**:

1. **Write `round-3/human-decisions.md`** with every decision and rationale:
   ```markdown
   # Human Decisions — Round 3

   | # | Issue Register Ref | Decision | Rationale | Decided By |
   |---|-------------------|----------|-----------|------------|
   | 1 | #3 | Option A: [description] | [human's reasoning or "council recommendation accepted"] | Human |
   | 2 | #7 | Option B: [description] | [reasoning] | Human |
   | 3 | #12 | PM Lead chose Option A | Human said "you decide" — chose based on council recommendation | PM Lead |
   ```

2. **Update `round-1/issue-register.md`** — set Status to "Resolved (Human: Option X)" AND fill the Resolution column with the one-line decision for each decided issue

3. **Verify**: Both files MUST be on disk before entering Round 4. If context compacts, these files are the only record of human decisions.

### Human Response Handling

- If human answers concisely: Record and move on
- If human provides new context: Share with relevant teammates via `SendMessage`, may trigger mini-Round 1 on new info. Record the new context in `round-3/human-decisions.md`.
- If human says "you decide": PM Lead chooses based on council recommendation, records the choice and "PM Lead decided" in the Decided By column
- If human pushes back on a council resolution: Reopen the debate with the human's perspective as input
- If human adds new requirements: Flag that scope has changed, may need partial re-review. Record the new requirements in `round-3/human-decisions.md`.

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

---

## Round 4: Final Draft & Stress Test — Detailed Protocol

**Duration**: PM Lead drafting + parallel stress test
**Actors**: PM Lead writes, all teammates review

### Input Files (read before writing)

Before writing the draft PRD, the PM Lead MUST read these files to reconstruct full context (critical after context compaction):

1. `input/original.md` — the original input document (Multi-PRD mode: read each `input/[prd-slug].md` AND `input/combined-input.md` instead)
2. `round-0/intake-report.md` — classification and focus areas
3. `round-1/issue-register.md` — all issues with current resolution status
4. `round-3/human-decisions.md` — human decisions from arbitration
5. `round-2/debate-*.md` — debate outcomes for nuance and rationale

### Writing Protocol

The PM Lead writes the full PRD using `references/prd-template.md` as the structure. **Save the draft to** `round-4/draft-prd.md`.

**CRITICAL — No Amendment Mode**: The output MUST be a **complete, standalone PRD** regardless of input classification. NEVER produce amendment/diff/patch documents — even for `near_final_prd` inputs that are already well-structured. The original document is a **source** to draw from, not a base to patch. Every final PRD must be readable on its own without referencing the input document.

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
- CRITICAL: Write a COMPLETE, STANDALONE PRD — not amendments, diffs, or patches.
  Even if the input is already a well-structured PRD, your output must be a full
  document following prd-template.md. The input is a SOURCE, not a base to patch.
- Agent Brief (§1): Write the structured TL;DR FIRST — Build, For, Core Value,
  MVP Scope, Hard Boundaries, Key Constraints (reference TC/BC IDs). Under 10 lines.
- Every requirement MUST use the REQ block format: Priority (MUST/SHOULD/MAY),
  Rationale, Specification, Given/When/Then acceptance criteria, Depends On, Constraints
- Every user flow MUST use the structured table format: Flow ID (FLOW-N), Trigger,
  Actor, Preconditions, Depends On, Happy Path table (with State Change column),
  Error Handling table (with Recovery Path column)
- Implementation Constraints (§5.4): Use constraints from the writing brief.
  Every constraint MUST have ID (TC-nn/BC-nn/CC-nn), Rationale, Impact if Violated.
- Business Rules (§7): Each rule gets ID (BR-nnn), description, Applies To, Example.
- Data Model (§9): Include Ownership column, Cardinality with enforcement, Invariants
  as testable assertions.
- NFRs (§8): Every requirement MUST have ID (NFR-nn), quantified Target, AND
  Verification Method.
- Decision Log (§14): Compile decisions from the writing brief. REQUIRED section.
- Glossary (§15): Every domain term includes "Not To Be Confused With" disambiguation.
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

**Step 3 — Proceed to stress test** (send the bundle file path to teammates as normal)

### Stress Test Protocol

After writing the draft PRD, **send the stress test assignment to each teammate** via `SendMessage`. Teammates are still alive but idle from Round 2 — the message wakes them up.

The stress test message to each teammate:

```
STRESS TEST — Final Pass (Round 4)

YOUR ROLE REMINDER: You are The [Role] — [one-line lens from their agent file].
Apply your specialist perspective to every question below.

WORKSPACE: .prd-council/[slug]/
DRAFT PRD: Read the file at round-4/draft-prd.md
(Multi-PRD mode: Read round-4/draft-prd-bundle.md instead — contains all PRDs. Tag each finding with the PRD slug in bold brackets, e.g., **[auth-system]** Finding 1: ...)
YOUR OUTPUT FILE: Write your results to round-4/stress-[your-role].md
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]

Answer ONLY these questions (through your specialist lens):

1. DECOMPOSITION TEST: Can each section be unambiguously mapped to
   one or more epics? If not, which section is ambiguous?

2. DEPENDENCY TEST: Are there hidden dependencies between sections
   that aren't explicitly documented?

3. IMPLEMENTATION TEST: Is there any requirement that would force an
   engineer to make a product decision? If so, which one?

4. CONFIDENCE TEST: Would YOU hand this document to a development
   team and feel confident they'll build what's intended?

5. CONSTRAINTS TEST: Are Implementation Constraints (§5.4) present
   and complete? Would an engineer know what they CANNOT do?

6. COMPLETENESS TEST: Are Decision Log, Business Rules, and Data
   Model Invariants filled in (not empty placeholders)?

ONLY 🔴 BLOCKER findings. Everything else was Rounds 1-2's job.
Maximum 5 findings per teammate.

WHEN DONE:
1. Write your findings to your output file (even if zero blockers — write "STRESS TEST PASSED")
2. Send a SendMessage to the PM Lead: "[N] blockers found → round-4/stress-[role].md"
```

#### The Archivist — Traceability Verification (Round 4)

The Archivist gets a DIFFERENT stress test from the other 5 agents. Instead of the standard 6-question stress test, send this:

```
STRESS TEST — Traceability Verification (Round 4)

YOUR ROLE REMINDER: You are The Archivist — Feature Preservation PM.
Your job is to verify that every original feature is accounted for.

WORKSPACE: .prd-council/[slug]/
FEATURE INVENTORY: Read round-1/feature-inventory-validated.md (canonical list)
DRAFT PRD: Read round-4/draft-prd.md
(Multi-PRD mode: Read round-4/draft-prd-bundle.md instead)
HUMAN DECISIONS: Read round-3/human-decisions.md
YOUR OUTPUT FILE: Write to round-4/traceability-matrix.md
PM LEAD NAME: [your agent name]

INSTRUCTIONS:
1. Read the validated feature inventory (canonical list of all original features)
2. Read the draft PRD
3. Read the human decisions file
4. For EACH FI-ID, determine its disposition:

   | FI-ID | Feature | Disposition | Location | Decision Ref | Approved By | Cost of Deferral |
   |-------|---------|-------------|----------|-------------|-------------|-----------------|
   | FI-001 | [feature] | PRESERVED | §6.1 REQ-001 | — | — | — |
   | FI-002 | [feature] | DEFERRED | Appendix B, DEF-1 | D-03 | Human (Round 3) | [impact] |
   | FI-003 | [feature] | UNACCOUNTED | — | — | — | [impact] |

   Valid dispositions:
   - PRESERVED: In the draft PRD (cite section + REQ/FLOW ID)
   - IMPROVED: Enhanced beyond original (cite section)
   - DEFERRED: In Appendix B with DEF-ID and reason
   - REDUCED: Partially preserved (note what changed + Decision Log ref)
   - REMOVED: Explicitly removed via Decision Log (cite D-ID)
   - MIGRATED: Moved to another PRD (cite target PRD + section)
   - UNACCOUNTED: MISSING — not in draft, not deferred, not decided

5. Flag BLOCKERS:
   - ANY item marked UNACCOUNTED is a 🔴 BLOCKER
   - ANY item marked DEFERRED without "Cost of Deferral" is a 🔴 BLOCKER
   - ANY item marked DEFERRED without human approval (Round 3) is a 🔴 BLOCKER
   - ANY item marked REDUCED without a Decision Log entry is a 🔴 BLOCKER

6. Write the full traceability matrix to round-4/traceability-matrix.md
7. Send a SendMessage to PM Lead: "[N] blockers, [M] features tracked → round-4/traceability-matrix.md"
```

### Fix Protocol

- Simple fixes: PM Lead applies directly
- Fixes requiring human input: Quick targeted question (not a full round)
- If more than 3 BLOCKERs found: Something went wrong in Rounds 1-3. Do a targeted mini-round.

---

## Round 5: Sign-off & Output — Detailed Protocol

**Duration**: 1 pass
**Actors**: PM Lead only

### Checklist Verification

Run through the Decomposition Readiness Checklist. For each item:
- ✅ Pass: Explicitly met in the PRD
- ⚠️ Partial: Met but could be stronger — note what's weak
- ❌ Fail: Not met — requires fix before delivery

#### Decomposition Readiness Checklist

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
13. **Feature Traceability**: The traceability matrix (`round-4/traceability-matrix.md`) has zero UNACCOUNTED items
14. **Deferral Accountability**: Every DEFERRED item has a Cost of Deferral and was either approved by human (Round 3) or is a council-added feature (not from original)
15. **No Silent Reductions**: Every REDUCED item has a Decision Log entry explaining what changed and why

**If any item fails**: Fix it or escalate to human.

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
7. Dependencies Documented: Cross-section and external dependencies listed. Flow Depends On chains complete.
8. NFR Targets Quantified: Measurable target AND Verification Method for each NFR
9. Implementation Constraints: §5.4 exists with constraints tables (or noted as N/A with justification)
10. Data Model Invariants: §9 includes testable assertions (or noted as N/A for simple features)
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

### Output Generation

1. Copy the final draft from `round-4/draft-prd.md` to `final/PRD-FINAL.md` (applying any last fixes)
2. Copy the Issue Register from `round-1/issue-register.md` to `final/ISSUES.md` (audit trail)
3. Copy the traceability matrix from `round-4/traceability-matrix.md` to `final/TRACEABILITY.md`

**Multi-PRD output generation** (replaces steps 1-2 above when in multi-PRD mode; step 3 — TRACEABILITY.md copy — still applies):

1. For each PRD in the inventory: copy `round-4/draft-[prd-slug]-prd.md` to `final/[prd-slug]-PRD.md` (applying any last fixes)
2. Write `final/PRD-BUNDLE.md`:
   ```markdown
   # PRD Bundle — [Session Name]

   **PRDs in this bundle**: [count]
   **Relationship**: [independent | related]
   **Date**: [date]
   **Author**: PRD Council (PM Lead + Specialist Team)

   ## PRD Index
   | # | PRD | Slug | Classification | Readiness |
   |---|-----|------|---------------|-----------|
   | 1 | [title] | [slug] | [classification] → Ready | [checklist result] |

   ## Cross-PRD Dependencies [only in related mode]
   | From | To | Dependency | Status |
   |------|----|-----------|--------|
   | [prd-slug] §X.Y | [other-slug] §X.Y | [description] | [Documented/TBD] |

   ---
   [Full content of [prd-1-slug]-PRD.md]
   ---
   [Full content of [prd-2-slug]-PRD.md]
   ```
3. Copy the Issue Register to `final/ISSUES.md` (unchanged)
4. Run the Decomposition Readiness Checklist **per PRD** — if one PRD fails, only that PRD is flagged

5. Present to the human using this format:

```markdown
## PRD Council — Final Delivery

**Document**: [title]
**Classification**: [original classification] → Production-Ready PRD
**Rounds Completed**: 6 (0: Intake → 1: Review → 2: Debate → 3: Arbitration → 4: Draft → 5: Sign-off)
**Issues Processed**: [total] ([resolved by council] + [resolved by human] + [dismissed])

### Deliverables
- **Final PRD**: `.prd-council/[slug]/final/PRD-FINAL.md`
- **Issue Audit Trail**: `.prd-council/[slug]/final/ISSUES.md`
- **Feature Traceability**: [X] preserved, [Y] deferred, [Z] improved — `.prd-council/[slug]/final/TRACEABILITY.md`

### Decomposition Readiness
[checklist results — all items ✅ or ⚠️ with notes]

### Recommended Next Step
This PRD is ready for Epic Decomposition. Do not modify during decomposition —
if gaps are found, return to a new council session.
```

**Multi-PRD delivery format** (replaces the above when in multi-PRD mode):

```markdown
## PRD Council — Final Delivery (Multi-PRD Bundle)

**Documents processed**: [count]
**Relationship**: [independent | related]
**Rounds Completed**: 6 (0: Intake → 1: Review → 2: Debate → 3: Arbitration → 4: Draft → 5: Sign-off)
**Issues Processed**: [total] ([resolved by council] + [resolved by human] + [dismissed])

### Per-PRD Results
| PRD | File | Readiness |
|-----|------|-----------|
| [title] | `.prd-council/[slug]/final/[prd-slug]-PRD.md` | [checklist result] |

### Bundle
- **PRD Bundle**: `.prd-council/[slug]/final/PRD-BUNDLE.md`
- **Issue Audit Trail**: `.prd-council/[slug]/final/ISSUES.md`
- **Feature Traceability**: `.prd-council/[slug]/final/TRACEABILITY.md`

### Recommended Next Step
Each PRD is independently ready for Epic Decomposition. Do not modify during decomposition —
if gaps are found, return to a new council session.
```

All workspace paths are relative to `.prd-council/[slug]/`.

### Team Cleanup

After presenting the final PRD to the human:

1. **Shutdown each teammate**: Send `SendMessage(type="shutdown_request", ...)` to each of the 6 teammates (the-strategist, the-user-advocate, the-scoper, the-edge-case-hunter, the-skeptic, the-archivist)
2. **Wait for responses**: Each teammate responds with `shutdown_response(approve=true)`
3. **Delete the team**: Call `TeamDelete` to remove team config and task list from `~/.claude/teams/` and `~/.claude/tasks/`

**Do NOT skip cleanup** — orphaned teams block creating new teams (one team per session limit).

### Post-Delivery Notes

The PRD is now ready to enter the decomposition pipeline:
- **Next step**: Epic Decomposition (PRD → Epics as value delivery units)
- **The PRD should NOT be modified** during decomposition — if the team finds gaps, they come back to the PRD Council
- **Version control**: If the human requests changes later, treat it as a new council session on the modified document
