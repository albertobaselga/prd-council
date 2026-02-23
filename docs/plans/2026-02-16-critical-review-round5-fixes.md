# Critical Review Round 5 — 7 Fixes Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Fix 7 remaining issues found in critical review round 5 — context loss after compaction, missing zero-escalation path, behavior rules not reaching agents, and ambiguous debate rules.

**Architecture:** All changes are to 2 markdown files: `SKILL.md` and `references/ceremony-flow.md`. No code, no tests — pure spec edits with grep-based verification.

**Tech Stack:** Markdown, Claude Code Edit tool, Grep for verification

---

### Task 1: Add PM LEAD NAME to debate assignment templates

**Files:**
- Modify: `references/ceremony-flow.md:248-280` (Agent A debate message)
- Modify: `references/ceremony-flow.md:283-301` (Agent B debate message)

**Step 1: Add PM LEAD NAME to Agent A's debate assignment**

In `references/ceremony-flow.md`, find the Agent A debate message block. After the line:
```
ORIGINAL DOCUMENT: input/original.md (re-read relevant sections as needed)
```

Insert:
```
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]
```

**Step 2: Add PM LEAD NAME to Agent B's debate assignment**

In the Agent B debate message block. After the line:
```
ORIGINAL DOCUMENT: input/original.md (re-read relevant sections as needed)
```

Insert:
```
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]
```

**Step 3: Add PM LEAD NAME to stress test template**

In `references/ceremony-flow.md`, find the stress test message block. After the line:
```
YOUR OUTPUT FILE: Write your results to round-4/stress-[your-role].md
```

Insert:
```
PM LEAD NAME: [your agent name — use this as recipient for SendMessage calls to me]
```

**Step 4: Verify**

Run: `Grep pattern="PM LEAD NAME" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 4 matches (1 spawn prompt + 1 Agent A debate + 1 Agent B debate + 1 stress test)

**Step 5: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): add PM Lead name to all inter-round message templates"
```

---

### Task 2: Handle zero-escalation path in Round 3

**Files:**
- Modify: `references/ceremony-flow.md:315-357` (Round 3 section)

**Step 1: Add zero-escalation handling**

In `references/ceremony-flow.md`, find the Round 3 section heading:
```
### Collecting Decisions via `AskUserQuestion`
```

Insert BEFORE that heading a new subsection:

```markdown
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
```

**Step 2: Verify**

Run: `Grep pattern="Zero-Escalation" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): handle zero-escalation path so round-3/human-decisions.md always exists"
```

---

### Task 3: Embed Team Behavior Rules in spawn prompt template

**Files:**
- Modify: `references/ceremony-flow.md:138-187` (spawn prompt template)

**Step 1: Add COUNCIL RULES to spawn prompt**

In `references/ceremony-flow.md`, find the spawn prompt template. After the line:
```
PM LEAD NAME: [your agent name — use this as the recipient for all SendMessage calls to me]
```

And before:
```
INSTRUCTIONS:
```

Insert:
```
COUNCIL RULES (you MUST follow these):
- Be specific, never vague: "This is unclear" is NOT valid. "Section 3.2 says 'fast response time' — what's the target latency?" IS valid.
- Cite the document: Every observation must reference a specific section, sentence, or gap.
- Propose, don't just criticize: Every issue must include a concrete resolution or a bounded question.
- Engage with teammates: Challenge or build on each other's claims directly.
- Be intellectually honest: If something is good, say so. No thoroughness theater.
- Respect YAGNI: Do not demand specs for things the document explicitly scopes out.
```

**Step 2: Verify**

Run: `Grep pattern="COUNCIL RULES" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): embed behavior rules in spawn prompt — agents have separate context"
```

---

### Task 4: Add TaskList verification before Decision Package compilation

**Files:**
- Modify: `references/ceremony-flow.md:305-311` (PM Lead Monitoring Rules)

**Step 1: Add TaskList check to monitoring rules**

In `references/ceremony-flow.md`, find the line:
```
- **After all debates**: compile the Decision Package
```

Replace with:
```
- **Before compiling Decision Package**: Run `TaskList` to verify ALL debate tasks show status `completed`. Do not proceed until every debate task is done. After context compaction, TaskList is the reliable source of truth for debate completion — not message count in memory.
```

**Step 2: Verify**

Run: `Grep pattern="TaskList" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): use TaskList to verify all debates complete before Decision Package"
```

---

### Task 5: Add Resolution column to Issue Register format

**Files:**
- Modify: `references/ceremony-flow.md:196-203` (Issue Register table format)

**Step 1: Update the Issue Register table format**

In `references/ceremony-flow.md`, find the Issue Register table:
```
   | # | Title | Severity | Raised By | Category | Status |
   |---|-------|----------|-----------|----------|--------|
   | 1 | No success metrics defined | 🔴 | Strategist, Scoper | Purpose & Goals | Open |
   | 2 | Payment failure flow undefined | 🔴 | Edge-Case Hunter, Skeptic | Edge Cases | Open |
```

Replace with:
```
   | # | Title | Severity | Raised By | Category | Status | Resolution |
   |---|-------|----------|-----------|----------|--------|------------|
   | 1 | No success metrics defined | 🔴 | Strategist, Scoper | Purpose & Goals | Open | — |
   | 2 | Payment failure flow undefined | 🔴 | Edge-Case Hunter, Skeptic | Edge Cases | Open | — |
```

**Step 2: Add Resolution column update instructions**

Find the line in PM Lead Monitoring Rules:
```
- **Update the Issue Register** (`round-1/issue-register.md`) with the Status column for each resolved issue
```

Replace with:
```
- **Update the Issue Register** (`round-1/issue-register.md`) — set Status AND fill the Resolution column with a one-line summary of what was decided (e.g., "MVP includes auth, defers SSO to V2")
```

**Step 3: Update Round 3 persistence instructions**

Find the line:
```
2. **Update `round-1/issue-register.md`** — set the Status column to "Resolved (Human: Option X)" for each decided issue
```

Replace with:
```
2. **Update `round-1/issue-register.md`** — set Status to "Resolved (Human: Option X)" AND fill the Resolution column with the one-line decision for each decided issue
```

**Step 4: Verify**

Run: `Grep pattern="Resolution" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 3+ matches (table header, monitoring rule, Round 3 persistence)

**Step 5: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): add Resolution column to Issue Register — self-contained after compaction"
```

---

### Task 6: Clarify "4 exchanges" in debate rules

**Files:**
- Modify: `references/ceremony-flow.md:266` (debate RULES section)

**Step 1: Replace ambiguous exchange limit**

Find:
```
6. Maximum 4 exchanges total. If not resolved by then, escalate.
```

Replace with:
```
6. Maximum 4 appends to the debate file total (2 per agent: opening + one response). If no resolution after 4 appends, escalate.
```

**Step 2: Verify**

Run: `Grep pattern="4 appends" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1 match

**Step 3: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): clarify debate exchange limit — 4 appends not 4 rounds"
```

---

### Task 7: Add role reminder to debate assignment templates

**Files:**
- Modify: `references/ceremony-flow.md:248-280` (Agent A debate message)
- Modify: `references/ceremony-flow.md:283-301` (Agent B debate message)

**Step 1: Add role reminder to Agent A's debate message**

After the line:
```
DEBATE ASSIGNMENT: [Issue Title]
```

Insert:
```
YOUR ROLE REMINDER: You are The [Role] — [one-line lens from their agent file].
Argue from your specialist perspective.
```

**Step 2: Add role reminder to Agent B's debate message**

Same insertion after the Agent B `DEBATE ASSIGNMENT:` line.

**Step 3: Verify**

Run: `Grep pattern="YOUR ROLE REMINDER" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 3 matches (1 stress test + 2 debate assignments)

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "fix(prd-council): add role reminder to debate assignments — survives compaction"
```

---

## Final Verification (after all 7 tasks)

Run these checks to confirm all fixes landed correctly:

1. `Grep pattern="PM LEAD NAME" path="skills/prd-council/"` → **4 matches** (spawn, debate A, debate B, stress)
2. `Grep pattern="YOUR ROLE REMINDER" path="skills/prd-council/"` → **3 matches** (debate A, debate B, stress)
3. `Grep pattern="Zero-Escalation" path="skills/prd-council/"` → **1 match**
4. `Grep pattern="COUNCIL RULES" path="skills/prd-council/"` → **1 match**
5. `Grep pattern="TaskList" path="skills/prd-council/"` → **1 match**
6. `Grep pattern="Resolution" path="skills/prd-council/references/"` → **3+ matches**
7. `Grep pattern="4 appends" path="skills/prd-council/"` → **1 match**
8. `wc -l skills/prd-council/SKILL.md` → **under 500 lines**
