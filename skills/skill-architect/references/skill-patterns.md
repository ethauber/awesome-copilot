# Skill Patterns: What Makes A-Grade Skills

Patterns extracted from the top 20 skills in the awesome-copilot repository (271 skills analyzed).

## The 8 Patterns of A-Grade Skills

### 1. Multi-Phase Executable Workflows

Every A-grade skill has numbered phases that an agent can step through mechanically.

**Example** (`quality-playbook`, 479 lines):
- Phase 1: Explore → Read codebase, identify specs, map architecture
- Phase 2: Generate → Create quality constitution, functional tests, review protocols
- Phase 3: Verify → Run spec audit, multi-model review (Council of Three)
- Phase 4: Present → Structured report with confidence tiers

**Example** (`security-review`, 168 lines):
- Step 1: Scope → Identify entry points, tech stack
- Step 2: Dependency Audit → Check for vulnerable packages
- Step 3: Secrets Scan → Pattern-match for leaked credentials
- Step 4-7: Deep vulnerability analysis by category
- Step 8: Self-Verification → Filter false positives before reporting

**Anti-pattern**: Single-step skills ("Review the code and suggest improvements") provide no structure and produce inconsistent results.

### 2. Progressive Loading via References

A-grade skills keep SKILL.md under 300 lines and delegate deep content to `references/` files that load only when needed.

**Example** (`quality-playbook`):
```
references/
├── constitution.md        # Quality constitution template
├── defensive_patterns.md  # State machine completeness analysis
├── functional_tests.md    # Spec-traced test generation
├── review_protocols.md    # Code review + regression tests
├── spec_audit.md          # Multi-model spec audit (Council of Three)
└── verification.md        # Verification benchmarks
```

**Example** (`threat-model-analyst`):
```
references/
├── orchestrator.md
├── incremental-orchestrator.md
├── analysis-principles.md
├── stride-categories.md
├── report-template.md
├── html-comparison-template.md
└── incremental-report-template.md
```

**Anti-pattern**: 800+ line monolith SKILL.md (`copilot-sdk` at 850 lines) that loads entirely into context even when the user only needs one subsection.

### 3. Trigger-Rich Descriptions

A-grade descriptions include 5-15 trigger keywords covering verbs, nouns, questions, symptoms, and slash commands.

**Best in repo** (`mentoring-juniors` — 15+ triggers):
> Triggers: "help me understand", "explain this code", "I'm stuck", "Im stuck", "I'm confused", "teach me", "mentor me", "guide me", "what does this error mean", "why doesn't this work", "I'm a beginner", "walk me through", "step by step", "ELI5"...

**Diminishing returns**: Beyond 15 triggers, the description approaches the 1024-char limit. Prioritize high-frequency phrases.

### 4. Self-Verification Passes

A-grade skills include an explicit step where the agent reviews its own output before presenting it.

**Example** (`security-review`, Step 6):
> Re-examine each finding: Is it reachable? Is the severity accurate? Could it be a false positive? Remove anything that doesn't survive scrutiny.

**Example** (`quality-playbook`, Confidence Tiers):
> Label each requirement as: Formal (spec-stated), User-confirmed (validated in interview), or Inferred (agent assumption). Never present inferred requirements as facts.

### 5. Decision Matrices

A-grade skills provide lookup tables for conditional logic instead of prose explanations.

**Example** (`microsoft-skill-creator`):
| Technology Type | Template |
|-----------------|----------|
| Client library, NuGet/npm | SDK/Library |
| Azure resource | Azure Service |
| App development framework | Framework/Platform |
| REST API, protocol | API/Protocol |

### 6. Troubleshooting Tables

A-grade skills anticipate failure modes and provide structured remediation.

**Example** (`make-skill-template`):
| Issue | Solution |
|-------|----------|
| Skill not discovered | Improve description with more keywords and triggers |
| Validation fails on name | Ensure lowercase, no consecutive hyphens, matches folder |
| Assets not found | Use relative paths from skill root |

### 7. Scope Boundaries

A-grade skills explicitly state what they do NOT do.

**Example** (`autoresearch`):
> DO NOT USE FOR: one-shot tasks, simple bug fixes, code review, or tasks without a measurable metric.

**Example** (`security-review`):
> Never modifies code. Only reports findings.

### 8. Consistent Output Format

A-grade skills define exactly what format their output takes.

**Example** (`git-commit`):
> Format: `<type>(<scope>): <description>` — conventional commit specification.

**Example** (`quality-playbook`):
> Produces: QUALITY.md, functional test files, code review protocol, integration test protocol, spec audit report, AGENTS.md.

---

## Common Failure Modes (Bottom 30% of Skills)

### 1. The Dressed-Up Prompt (25% of weak skills)
A skill that is really just a role statement + one instruction. No workflow, no decision points, no references.
- **Example**: `finalize-agent-prompt` (20 lines) — "Polish the prompt for the end user"
- **Fix**: Convert to a `.prompt.md` file or merge into another skill

### 2. The Always-On Instruction (20% of weak skills)
A skill that provides generic guidance applicable to all files, not a specific on-demand capability.
- **Example**: `context-map` (40 lines) — "Generate a map of all files relevant to a task"
- **Fix**: Convert to `.instructions.md` with appropriate `applyTo` pattern

### 3. The Broken Reference (15% of weak skills)
A skill that references tools, APIs, or files that don't exist.
- **Example**: `my-issues` (6 lines) — references `#list_issues` which doesn't exist
- **Fix**: Remove non-existent references or replace with working alternatives

### 4. The Vague Description (30% of weak skills)
A description that doesn't contain trigger keywords, "Use when", or capabilities.
- **Example**: "Web testing helpers" / "Create a README.md for the project"
- **Fix**: Apply the Description Formula from Phase 2

### 5. The Monolith (10% of weak skills)
A skill that inlines everything (800+ lines) instead of using progressive loading.
- **Example**: `copilot-sdk` (850 lines) with no reference files
- **Fix**: Extract sub-topics into `references/` files

---

## Skill Size Benchmarks (From 271 Skills)

| Percentile | SKILL.md Lines | Quality Correlation |
|------------|---------------|---------------------|
| p10 | 19 | Likely too minimal; check if should be instruction |
| p25 | 70 | Acceptable for narrow, focused skills |
| p50 (median) | 156 | Good target for most skills |
| p75 | 274 | Upper end; consider extracting to references/ |
| p90 | 480 | Likely needs modularization |
| Max | 2187 | Definitely too large |

**Sweet spot**: 100-300 lines for SKILL.md body + reference files as needed.
