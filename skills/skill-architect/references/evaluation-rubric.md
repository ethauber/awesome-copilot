# Skill Evaluation Rubric

Score any GitHub Copilot Agent Skill on a 100-point scale. Each criterion has a weight and clear scoring anchors.

## Rubric

### 1. Trigger Precision (15 points)

How reliably will this skill activate when a user needs it?

| Score | Criteria |
|-------|----------|
| 0-3 | Description has no trigger keywords; relies entirely on `name` match |
| 4-7 | 1-2 generic triggers; will miss most user requests |
| 8-11 | 3-5 specific triggers; covers primary use cases |
| 12-15 | 6+ triggers including synonyms, slash commands, and question phrases; covers 90% of user phrasings |

**Test**: Write 5 plausible user prompts. Count how many match keywords in the description. Score = (matches/5) × 15.

---

### 2. Description Engineering (12 points)

How well-crafted is the discovery metadata?

| Score | Criteria |
|-------|----------|
| 0-3 | Under 50 chars; no "Use when"; no keywords |
| 4-6 | 50-150 chars; has some triggers but missing capabilities |
| 7-9 | 150-400 chars; has "Use when" + capabilities + keywords |
| 10-12 | 400-800 chars; full formula: WHAT + WHEN + KEYWORDS + scope bounds |

---

### 3. Task Specificity (12 points)

Does the skill define concrete workflows, or is it vague?

| Score | Criteria |
|-------|----------|
| 0-3 | No workflow; just a role statement and vague instructions |
| 4-6 | Some structure but missing steps or decision points |
| 7-9 | Multi-step workflow with numbered phases |
| 10-12 | Multi-step workflow with decision points, conditional branches, and exact commands |

---

### 4. Instruction Quality (12 points)

Are instructions actionable and unambiguous?

| Score | Criteria |
|-------|----------|
| 0-3 | Uses "consider", "you might want to", passive voice |
| 4-6 | Mix of imperative and passive; some specifics |
| 7-9 | Consistently imperative; includes parameters and expected outputs |
| 10-12 | All imperative; every step has exact commands, decision criteria, and output format |

---

### 5. Modularity (10 points)

Is the skill right-sized with appropriate progressive loading?

| Score | Criteria |
|-------|----------|
| 0-2 | Monolith > 500 lines with no reference files |
| 3-5 | Reasonable size but no reference file delegation |
| 6-8 | SKILL.md under 300 lines with reference files for deep content |
| 9-10 | Clean separation: core workflow in SKILL.md, deep content in references/, scripts for automation |

---

### 6. Context Efficiency (10 points)

Does every line add domain knowledge the agent doesn't already have?

| Score | Criteria |
|-------|----------|
| 0-2 | Restates general knowledge ("always write clean code"); heavy padding |
| 3-5 | Some unique knowledge mixed with obvious statements |
| 6-8 | Mostly domain-specific; minimal padding |
| 9-10 | Every sentence teaches the agent something it wouldn't know without this skill |

---

### 7. Scope Control (8 points)

Are boundaries explicitly defined?

| Score | Criteria |
|-------|----------|
| 0-2 | No scope boundaries; could match anything |
| 3-5 | Has implicit scope through workflow focus |
| 6-8 | Explicit "When NOT to Use" section + scope limits in description |

---

### 8. Artifact Quality (8 points)

Does the skill define clear output expectations?

| Score | Criteria |
|-------|----------|
| 0-2 | No output format defined; agent improvises |
| 3-5 | General output guidance |
| 6-8 | Explicit output format, file names, validation criteria, and examples |

---

### 9. Extensibility (5 points)

Can the skill adapt to variations without rewriting?

| Score | Criteria |
|-------|----------|
| 0-1 | Hardcoded to one language/framework/scenario |
| 2-3 | Some parameterization |
| 4-5 | Decision matrices, configurable parameters, works across variations |

---

### 10. Testability (5 points)

Can someone verify the skill works?

| Score | Criteria |
|-------|----------|
| 0-1 | No validation section |
| 2-3 | Basic validation guidance |
| 4-5 | Validation section + troubleshooting table + expected outputs |

---

### 11. Maintenance Burden (3 points)

How much work to keep the skill current?

| Score | Criteria |
|-------|----------|
| 0 | Depends on external URLs or APIs that will break |
| 1 | Some external dependencies |
| 2-3 | Self-contained; all references are bundled or version-stable |

---

## Scoring Summary

| Grade | Score | Meaning |
|-------|-------|---------|
| **A** | 85-100 | Production-ready; exemplar quality |
| **B** | 70-84 | Good; minor improvements needed |
| **C** | 55-69 | Functional but needs significant improvement |
| **D** | 40-54 | Weak; consider restructuring |
| **F** | 0-39 | Not viable as a skill; convert to instruction/prompt or delete |

---

## Quick Evaluation (5-Minute Check)

For rapid triage, check these 5 items:

1. ☐ Description > 100 chars with "Use when" triggers? → If no, **F on trigger precision**
2. ☐ Has numbered workflow steps? → If no, **F on task specificity**
3. ☐ SKILL.md under 400 lines? → If no, **needs modularization**
4. ☐ Has "When NOT to Use"? → If no, **loses scope control points**
5. ☐ All referenced files exist? → If no, **broken skill**

If any check fails, the skill is C or below regardless of other criteria.
