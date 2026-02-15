---
name: revise-math-paper
description: Revises a paragraph or section of a mathematical paper to fix English errors, improve flow, enliven prose, vary sentence structure, and check notation consistency while strictly preserving mathematical content. Notation changes require user approval. Use when the user asks to revise a paragraph, section, or passage of a math paper.
---

# Revise Mathematical Paper (Paragraph/Section)

## Scope

Revise a **paragraph or section** of a mathematical paper. Goals:

- Fix English errors (grammar, punctuation, word choice)
- Improve writing flow (clarity, sentence structure, transitions)
- Make language vivid and engaging where appropriate
- Vary sentence structures—avoid repeating the same grammatical patterns
- Check notation consistency within the passage
- **Critical:** Do NOT change any mathematical content (definitions, statements, proofs, equations)

## Notation handling

- **Consistency check:** During revision, verify that each symbol, variable, and piece of notation is used consistently throughout the passage.
- **If notation must be changed** (e.g., to fix inconsistency): do **not** apply changes automatically. Instead:
  - Present the inconsistencies to the user
  - Propose one or more notation options for the user to choose
  - Wait for user approval (or explicit choice) before modifying notation
- **If multiple places need modification:** ask the user whether to fix **one place at a time** or **all places at once** before applying any notation changes.

## Workflow

### 1. Generate the revision

Produce a revised version of the target paragraph or section. Improve English and flow, make the prose vivid, and vary sentence structures (avoid monotonous repetition of the same patterns). Do not:

- Change, add, or remove mathematical definitions
- Alter notation, variable names, or symbols (without user approval; see Notation handling)
- Modify logical statements, theorem statements, or proof steps
- Change the meaning of any mathematical content


### 2. Compare original vs revised

Create a side-by-side or diff-style comparison showing what changed between the original and the revision.

### 3. Check notation consistency

- Scan the passage for inconsistent notation (same concept with different symbols, or same symbol with different meanings)
- If inconsistencies are found: report them and follow **Notation handling**—do not auto-fix

### 4. Verify mathematical content preservation

Systematically check that:

- [ ] Every mathematical symbol, notation, and variable is unchanged in meaning
- [ ] No definitions, hypotheses, or conclusions were added, removed, or altered
- [ ] All equations, formulas, and mathematical statements are identical in content
- [ ] Proof structure and logical steps are preserved

### 5. Produce revision report

Write a report **on the revision itself** (not instructions for fixing it). Format:

```markdown
# Revision Report

## Verdict
- **Pass**: Mathematical content is preserved; revision is acceptable.
- **Fail**: Mathematical content was altered; revision must be redone.

## Comparison Summary
[Brief description of what changed: English fixes, flow improvements, etc.]

## Notation Consistency
[Any notation inconsistencies found; if so, list proposed options and await user choice per Notation handling]

## Math-Content Verification
- [Item-by-item verification result for each mathematical element]
- [List any changes that affect math content, if any]

## Conclusion
[One sentence: Pass or Fail, with reason if Fail]
```

### 6. Redo if failed

If the report verdict is **Fail**:

1. Use the revision report (especially "Math-Content Verification" and "Conclusion") as an **additional prompt**
2. Redo the revision **starting from the current revised version** (not the original), fixing the points where math content was altered
3. Return to step 2: compare the new revision against the original, verify, and produce a new report
4. Repeat until the report verdict is **Pass**

### 7. Apply the revision

Once the report verdict is **Pass** and any notation changes have user approval, apply the revised text to the LaTeX file. Do not apply revisions that have not passed the verification or notation changes without explicit user consent.

## Output Expectations

- The report assesses the revision (pass/fail), not how to correct future revisions
- Be explicit about what changed and whether it affects mathematical content
- If math content was altered, the report must state exactly what was changed and why it fails
- Do not skip the verification step or apply a revision that failed
- For notation changes: always seek user approval and, when multiple fixes exist, ask whether to fix one place at a time or all at once
