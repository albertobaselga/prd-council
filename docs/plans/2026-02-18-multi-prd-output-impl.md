# Multi-PRD Output Support — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add multi-PRD input/output support to the PRD Council skill — auto-detect 2+ input documents, review as combined doc, produce per-PRD output PRDs + a bundle file.

**Architecture:** All changes are additive markdown edits to 3 files: `SKILL.md`, `references/ceremony-flow.md`, `references/prd-template.md`. No code, no tests — pure spec edits with grep-based verification. Single-PRD behavior is completely unchanged.

**Tech Stack:** Markdown, Claude Code Edit tool, Grep for verification

**Design doc:** `docs/plans/2026-02-18-multi-prd-output-design.md`

---

### Task 1: Add Multi-PRD mode overview to SKILL.md

**Files:**
- Modify: `skills/prd-council/SKILL.md`

**Step 1: Add Multi-PRD Mode section after the Prerequisites section**

In `SKILL.md`, find the end of the Prerequisites section (after the token cost warning paragraph, before the `---` that precedes Quick Start). Insert a new section:

```markdown
---

## Multi-PRD Mode

The council supports reviewing multiple PRDs in a single session. This is auto-detected:

- **1 input document** → Standard single-PRD mode (all behavior unchanged)
- **2+ input documents** → Multi-PRD mode activates automatically

In multi-PRD mode:
- **Rounds 0-3**: All PRDs are combined into a single document (`input/combined-input.md`) for review. Agents see full cross-PRD context naturally, catching inconsistencies and dependency gaps.
- **Round 4**: The PM Lead writes a separate draft PRD per input document, plus a concatenated bundle for stress testing.
- **Round 5**: One final `[prd-slug]-PRD.md` per input + a `PRD-BUNDLE.md` with an index and cross-PRD dependency table.

**Relationship modes** (declared at Round 0 intake):
- **Independent**: PRDs are unrelated, batched for efficiency. No cross-PRD dependency tracking in output.
- **Related**: PRDs are part of the same product/system. Cross-PRD debates are encouraged, and output PRDs include a Cross-PRD Dependencies section.
```

**Step 2: Update the Artifacts Workspace tree in SKILL.md**

Find the workspace directory tree (starts with `.prd-council/[slug]/`). After the existing tree, add:

```markdown

**Multi-PRD workspace** (when 2+ input documents detected):

```
.prd-council/[slug]/
├── input/
│   ├── [prd-1-slug].md               ← individual input
│   ├── [prd-2-slug].md               ← individual input
│   └── combined-input.md             ← concatenated for review
├── round-0/
│   └── intake-report.md              ← includes PRD Inventory
├── round-1/
│   ├── review-strategist.md          ← reviews combined doc
│   ├── review-user-advocate.md
│   ├── review-scoper.md
│   ├── review-edge-case-hunter.md
│   ├── review-skeptic.md
│   └── issue-register.md             ← unified, section refs tag PRDs
├── round-2/
│   ├── debate-NN-[slug].md
│   └── decision-package.md
├── round-3/
│   └── human-decisions.md
├── round-4/
│   ├── draft-[prd-slug]-prd.md       ← one per input PRD
│   ├── draft-prd-bundle.md           ← concatenated for stress test
│   ├── stress-strategist.md
│   ├── stress-user-advocate.md
│   ├── stress-scoper.md
│   ├── stress-edge-case-hunter.md
│   └── stress-skeptic.md
└── final/
    ├── [prd-slug]-PRD.md             ← one per input PRD
    ├── PRD-BUNDLE.md                 ← concatenated + index
    └── ISSUES.md                     ← audit trail
```
```

**Step 3: Verify**

Run: `Grep pattern="Multi-PRD Mode" path="skills/prd-council/SKILL.md"`
Expected: 1 match

Run: `Grep pattern="combined-input.md" path="skills/prd-council/SKILL.md"`
Expected: 2 matches (overview + workspace tree)

**Step 4: Commit**

```bash
git add skills/prd-council/SKILL.md
git commit -m "feat(prd-council): add multi-PRD mode overview and workspace tree to SKILL.md"
```

---

### Task 2: Update Round 0 in SKILL.md for multi-PRD intake

**Files:**
- Modify: `skills/prd-council/SKILL.md`

**Step 1: Update Round 0 steps for multi-PRD**

Find the Round 0 section in SKILL.md (starts with `### Round 0: Intake & Triage`). After step 2 ("Copy input document to..."), add multi-PRD handling:

After the line:
```
2. Copy input document to `.prd-council/[slug]/input/original.md`
```

Insert:
```markdown
   - **Multi-PRD mode**: If multiple input documents are provided, copy each to `input/[prd-slug].md` and create `input/combined-input.md` — all PRDs concatenated with `<!-- PRD: [slug] -->` comment markers and `---` separators between them. This combined file is what agents review in Rounds 1-2.
```

**Step 2: Add PRD Inventory to intake report format**

Find the Intake Report format block in SKILL.md (the markdown block starting with `## Intake Report`). After the `### Recommended Focus Areas for the Council` section and before `### Questions Before I Assemble the Team`, insert:

```markdown
### PRD Inventory [Multi-PRD mode only]
| # | PRD Title | Slug | Classification | Key Focus |
|---|-----------|------|---------------|-----------|
| 1 | [title] | [slug] | [classification] | [focus area] |

**Relationship Mode**: [independent | related]
```

**Step 3: Update AskUserQuestion options for multi-PRD**

Find the AskUserQuestion options in Round 0 (the 3 options list). Replace those 3 options with:

```markdown
   **Single-PRD mode:**
   - Option 1: "Proceed with council review" (Recommended)
   - Option 2: "Adjust focus areas before proceeding"
   - Option 3: "I need to provide additional context first"

   **Multi-PRD mode** (adds relationship question):
   - Option 1: "Proceed — PRDs are independent" (Recommended)
   - Option 2: "Proceed — PRDs are related (cross-reference for consistency)"
   - Option 3: "Adjust focus areas before proceeding"
   - Option 4: "I need to provide additional context first"
```

**Step 4: Verify**

Run: `Grep pattern="PRD Inventory" path="skills/prd-council/SKILL.md"`
Expected: 1 match

Run: `Grep pattern="combined-input.md" path="skills/prd-council/SKILL.md"`
Expected: 3 matches (overview, workspace tree, Round 0 step)

**Step 5: Commit**

```bash
git add skills/prd-council/SKILL.md
git commit -m "feat(prd-council): update Round 0 intake for multi-PRD — inventory, combined input, relationship mode"
```

---

### Task 3: Update Round 4 in SKILL.md for per-PRD drafting

**Files:**
- Modify: `skills/prd-council/SKILL.md`

**Step 1: Add multi-PRD protocol to Round 4**

Find Round 4 in SKILL.md (starts with `### Round 4: Final Draft & Stress Test`). After step 1 ("PM Lead writes the full PRD to `round-4/draft-prd.md`"), add the multi-PRD alternative:

After the line:
```
1. PM Lead writes the full PRD to `round-4/draft-prd.md` using [prd-template.md](references/prd-template.md)
```

Insert:
```markdown
   - **Multi-PRD mode**: Instead of a single draft, write one `round-4/draft-[prd-slug]-prd.md` per input PRD. Each draft uses the same template but contains only requirements from its source PRD + any cross-PRD decisions affecting it. Cross-references use: *"Depends on: [other-prd-slug] Section X.Y"*. Then write `round-4/draft-prd-bundle.md` — a concatenation of all per-PRD drafts with a Bundle Index header.
```

**Step 2: Update stress test instructions for multi-PRD**

After the line:
```
2. PM Lead sends `SendMessage` to each teammate: "Stress test ready → round-4/draft-prd.md. Write results to round-4/stress-[role].md"
```

Insert:
```markdown
   - **Multi-PRD mode**: Send the bundle file path (`round-4/draft-prd-bundle.md`) instead of the single draft. Add to the stress test message: "Tag each finding with the PRD slug in bold brackets, e.g., **[auth-system]** Finding 1: ..."
```

**Step 3: Verify**

Run: `Grep pattern="draft-prd-bundle" path="skills/prd-council/SKILL.md"`
Expected: 2 matches (workspace tree + Round 4 instructions)

**Step 4: Commit**

```bash
git add skills/prd-council/SKILL.md
git commit -m "feat(prd-council): update Round 4 for per-PRD drafts and bundled stress testing"
```

---

### Task 4: Update Round 5 in SKILL.md for per-PRD output

**Files:**
- Modify: `skills/prd-council/SKILL.md`

**Step 1: Add multi-PRD output protocol to Round 5**

Find Round 5 in SKILL.md (starts with `### Round 5: Sign-off & Output`). After step 2 ("Copy final version to `final/PRD-FINAL.md`"), add multi-PRD alternative:

After the line:
```
2. Copy final version to `final/PRD-FINAL.md`
```

Insert:
```markdown
   - **Multi-PRD mode**: Copy each per-PRD draft to `final/[prd-slug]-PRD.md`. Write `final/PRD-BUNDLE.md` with a Bundle Header (PRD Index table, Cross-PRD Dependencies table for related mode, then full content of each PRD separated by `---`). Each PRD passes the Decomposition Readiness Checklist independently — if one fails, only that PRD is flagged.
```

**Step 2: Add multi-PRD delivery format**

Find the delivery presentation format at the end of Round 5 (the markdown block starting with `## PRD Council — Final Delivery`). After the existing delivery format block, add:

```markdown

**Multi-PRD delivery format:**

```markdown
## PRD Council — Final Delivery (Multi-PRD Bundle)

**Documents processed**: [count]
**Relationship**: [independent | related]
**Rounds Completed**: 6 (0: Intake → 1: Review → 2: Debate → 3: Arbitration → 4: Draft → 5: Sign-off)
**Issues Processed**: [total] ([resolved by council] + [resolved by human] + [dismissed])

### Per-PRD Results
| PRD | File | Readiness |
|-----|------|-----------|
| [PRD title] | `.prd-council/[slug]/final/[prd-slug]-PRD.md` | [checklist results] |

### Bundle
- **PRD Bundle**: `.prd-council/[slug]/final/PRD-BUNDLE.md`
- **Issue Audit Trail**: `.prd-council/[slug]/final/ISSUES.md`

### Recommended Next Step
Each PRD is independently ready for Epic Decomposition. Do not modify during decomposition —
if gaps are found, return to a new council session.
```
```

**Step 3: Verify**

Run: `Grep pattern="PRD-BUNDLE" path="skills/prd-council/SKILL.md"`
Expected: 3 matches (workspace tree, Round 5 protocol, delivery format)

**Step 4: Commit**

```bash
git add skills/prd-council/SKILL.md
git commit -m "feat(prd-council): update Round 5 for per-PRD finals and bundle delivery"
```

---

### Task 5: Update Round 0 in ceremony-flow.md for multi-PRD intake

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md`

**Step 1: Add multi-PRD handling to Step 2 (input reading)**

Find Step 2 in Round 0 detailed protocol. After the existing bullet points (`If file`, `If pasted text`, `If URL`, `If multiple sources`), replace the `If multiple sources` line:

Find:
```
   - If multiple sources: combine into a single workspace file, noting sources
```

Replace with:
```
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
```

**Step 2: Add PRD Inventory to intake report steps**

Find Step 6 ("Write the Intake Report"). After that step, add:

```markdown
   - **Multi-PRD addition**: Include a **PRD Inventory** section in the intake report:
     ```markdown
     ### PRD Inventory
     | # | PRD Title | Slug | Classification | Key Focus |
     |---|-----------|------|---------------|-----------|
     | 1 | [title] | [slug] | [classification per PRD] | [focus] |

     **Relationship Mode**: [to be determined by human in step 7]
     ```
```

**Step 3: Update AskUserQuestion step for multi-PRD**

Find Step 7 (the AskUserQuestion confirmation). After the existing 3 options, add:

```markdown

   **Multi-PRD mode** — replace the above options with:
   - Option 1: "Proceed — PRDs are independent" (Recommended)
   - Option 2: "Proceed — PRDs are related (cross-reference for consistency)"
   - Option 3: "Adjust focus areas before proceeding"
   - Option 4: "I need to provide additional context first"

   Record the chosen relationship mode in the intake report's PRD Inventory section.
```

**Step 4: Verify**

Run: `Grep pattern="combined-input.md" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

Run: `Grep pattern="PRD Inventory" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 1+ matches

**Step 5: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): add multi-PRD intake protocol to ceremony-flow Round 0"
```

---

### Task 6: Update Round 1 spawn prompt in ceremony-flow.md for multi-PRD

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md`

**Step 1: Update the spawn prompt document path**

Find the spawn prompt template in ceremony-flow.md (the block starting with `ASSIGNMENT: Round 1`). Find the line:

```
DOCUMENT TO REVIEW: Read the file at .prd-council/[slug]/input/original.md
```

Replace with:

```
DOCUMENT TO REVIEW: Read the file at .prd-council/[slug]/input/original.md
(Multi-PRD mode: Read .prd-council/[slug]/input/combined-input.md instead — this contains all PRDs with <!-- PRD: [slug] --> markers. Tag your findings by PRD slug when referencing specific sections.)
```

**Step 2: Verify**

Run: `Grep pattern="combined-input" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 2+ matches (Round 0 + spawn prompt)

**Step 3: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): update Round 1 spawn prompt for multi-PRD combined input"
```

---

### Task 7: Update Round 4 in ceremony-flow.md for per-PRD drafting

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md`

**Step 1: Add multi-PRD writing protocol to Round 4**

Find the "### Writing Protocol" subsection in Round 4. After the existing writing rules list (ending with "Use RFC 2119 language"), add:

```markdown

#### Multi-PRD Writing Protocol

When in multi-PRD mode (2+ input documents detected at Round 0):

1. Read each individual input file from `input/[prd-slug].md` (not just the combined file)
2. **For each PRD in the inventory**, write a separate draft: `round-4/draft-[prd-slug]-prd.md`
   - Use `references/prd-template.md` for each draft
   - Include only requirements from that PRD's source + cross-PRD decisions affecting it
   - For related mode: add the Cross-PRD Dependencies section (see prd-template.md)
   - Cross-references to other PRDs use: *"Depends on: [other-prd-slug] Section X.Y"*
3. Write `round-4/draft-prd-bundle.md` — concatenation of all per-PRD drafts:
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
4. Send the **bundle file path** to teammates for stress testing (not individual draft paths)
```

**Step 2: Update stress test message for multi-PRD**

Find the stress test message template (the block starting with `STRESS TEST — Final Pass`). Find the line:

```
DRAFT PRD: Read the file at round-4/draft-prd.md
```

Replace with:

```
DRAFT PRD: Read the file at round-4/draft-prd.md
(Multi-PRD mode: Read round-4/draft-prd-bundle.md instead — contains all PRDs. Tag each finding with the PRD slug in bold brackets, e.g., **[auth-system]** Finding 1: ...)
```

**Step 3: Verify**

Run: `Grep pattern="draft-prd-bundle" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 2+ matches

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): add per-PRD drafting and bundled stress test to ceremony-flow Round 4"
```

---

### Task 8: Update Round 5 in ceremony-flow.md for per-PRD output

**Files:**
- Modify: `skills/prd-council/references/ceremony-flow.md`

**Step 1: Add multi-PRD output generation to Round 5**

Find the "### Output Generation" subsection in Round 5. After step 2 ("Copy the Issue Register"), add a multi-PRD alternative:

After the line:
```
2. Copy the Issue Register from `round-1/issue-register.md` to `final/ISSUES.md` (audit trail)
```

Insert:
```markdown

**Multi-PRD output generation** (replaces steps 1-2 above when in multi-PRD mode):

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
```

**Step 2: Add multi-PRD delivery presentation**

Find the delivery presentation format (the markdown block starting with `## PRD Council — Final Delivery`). After the closing ` ``` `, add:

```markdown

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

### Recommended Next Step
Each PRD is independently ready for Epic Decomposition. Do not modify during decomposition —
if gaps are found, return to a new council session.
```
```

**Step 3: Verify**

Run: `Grep pattern="PRD-BUNDLE" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 2+ matches

Run: `Grep pattern="Multi-PRD" path="skills/prd-council/references/ceremony-flow.md"`
Expected: 4+ matches (Round 0 + Round 4 + Round 5 output + Round 5 delivery)

**Step 4: Commit**

```bash
git add skills/prd-council/references/ceremony-flow.md
git commit -m "feat(prd-council): add per-PRD output and bundle delivery to ceremony-flow Round 5"
```

---

### Task 9: Add Cross-PRD Dependencies section to prd-template.md

**Files:**
- Modify: `skills/prd-council/references/prd-template.md`

**Step 1: Add the Cross-PRD Dependencies section**

Find the section `## 10. External Dependencies & Integrations [CONDITIONAL]`. Insert BEFORE it:

```markdown
## [N]. Cross-PRD Dependencies [CONDITIONAL — multi-PRD related mode only]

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

```

Note: Use `[N]` — the PM Lead assigns the actual section number based on which conditional sections are included.

**Step 2: Add a note to the Template Usage Notes**

Find the `## Template Usage Notes` section at the end. Add a new bullet:

```markdown
- **Cross-PRD Dependencies**: Only include in multi-PRD related mode. This section documents what this PRD needs from other PRDs in the same bundle — it's critical for decomposition teams to understand inter-PRD sequencing.
```

**Step 3: Verify**

Run: `Grep pattern="Cross-PRD" path="skills/prd-council/references/prd-template.md"`
Expected: 2+ matches (section + usage note)

**Step 4: Commit**

```bash
git add skills/prd-council/references/prd-template.md
git commit -m "feat(prd-council): add Cross-PRD Dependencies section to PRD template"
```

---

### Task 10: Final verification across all files

**Step 1: Verify all multi-PRD markers landed**

Run these checks:

1. `Grep pattern="Multi-PRD" path="skills/prd-council/SKILL.md"` → 4+ matches
2. `Grep pattern="Multi-PRD" path="skills/prd-council/references/ceremony-flow.md"` → 4+ matches
3. `Grep pattern="combined-input" path="skills/prd-council/"` → 4+ matches (SKILL.md + ceremony-flow.md)
4. `Grep pattern="draft-prd-bundle" path="skills/prd-council/"` → 3+ matches
5. `Grep pattern="PRD-BUNDLE" path="skills/prd-council/"` → 4+ matches
6. `Grep pattern="PRD Inventory" path="skills/prd-council/"` → 2+ matches (SKILL.md + ceremony-flow.md)
7. `Grep pattern="Cross-PRD Dependencies" path="skills/prd-council/"` → 3+ matches (SKILL.md or ceremony-flow + prd-template.md)
8. `Grep pattern="prd-slug" path="skills/prd-council/"` → 10+ matches (used throughout)

**Step 2: Check file sizes haven't bloated**

```bash
wc -l skills/prd-council/SKILL.md skills/prd-council/references/ceremony-flow.md skills/prd-council/references/prd-template.md
```

Expected: SKILL.md under 450 lines, ceremony-flow.md under 650 lines, prd-template.md under 310 lines.

**Step 3: Final commit (if any fixups needed)**

If any verification fails, fix and commit. Otherwise, no action needed.

---

## Post-Implementation Notes

- **No agent role file changes** — agents review whatever document they're given
- **Single-PRD mode is untouched** — all additions are conditional on 2+ input docs
- **The `combined-input.md` approach** means Rounds 1-3 need zero structural changes — the merge happens at input, the split at output
