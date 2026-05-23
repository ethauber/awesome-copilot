---
name: skill-architect
description: 'Design, create, evaluate, and iteratively improve GitHub Copilot Agent Skills. Use when asked to "create a skill", "design a skill", "improve a skill", "evaluate a skill", "review a skill", "fix my skill", "why is my skill not triggering", "write a SKILL.md", "skill not working", "scaffold a skill", "skill quality", "skill description", "skill triggers", "make a better skill", or any request about building or debugging Agent Skills. Produces SKILL.md files, reference docs, scripts, and templates that follow the Agent Skills specification at agentskills.io.'
---

# Skill Architect

Expert system for designing, creating, evaluating, and iterating on GitHub Copilot Agent Skills. Transforms vague ideas into high-quality, discoverable, production-ready skill packages.

This skill embeds design patterns extracted from analysis of 271 community skills across the awesome-copilot repository. It enforces quality standards that distinguish A-grade skills from the 30% of skills that pass validation but fail in practice.

Authoritative sources used by this skill:
- [Agent Skills specification](https://agentskills.io/specification)
- [About agent skills (GitHub Docs)](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- [Awesome Copilot learning hub: Creating Effective Skills](https://awesome-copilot.github.com/learning-hub/creating-effective-skills/)

## When to Use This Skill

- Creating a new skill from scratch
- Improving an existing skill that isn't triggering
- Evaluating whether something should be a skill, instruction, or prompt
- Writing high-quality trigger descriptions
- Deciding what to put in SKILL.md vs references/ vs scripts/
- Reviewing a skill for quality before shipping
- Debugging why a skill never activates
- Breaking a bloated skill into modular pieces

## When NOT to Use This Skill

- Creating `.prompt.md` files (use prompt-builder skill)
- Creating `.instructions.md` files (use agent-customization skill)
- Creating `.agent.md` files (use agent-customization skill)
- General coding tasks unrelated to skill authoring

---

## Phase 0: Classify the Request

Before creating a skill, determine if a skill is the right artifact. Ask these questions:

| Question | If YES → | If NO → |
|----------|----------|---------|
| Does the user need a **multi-step workflow** with specialized knowledge? | Skill | Instruction or prompt |
| Will the capability be used **on demand** (not always-on)? | Skill | Instruction |
| Does it benefit from **bundled resources** (scripts, templates, references)? | Skill | Instruction or prompt |
| Is it a **single-shot task** with no workflow? | Prompt | Skill |
| Is it a **coding standard** applied to all matching files? | Instruction | Skill |
| Is it **generic context-gathering** with no domain knowledge? | Instruction | Skill |

**Hard rule**: If the body would be under 30 lines and needs no bundled resources, it is NOT a skill. Convert to an instruction or prompt file instead.

**Red flags that something is not a skill**:
- Description contains only "Do X" with no trigger context
- Body is just a role statement + one paragraph of instructions
- References tools that don't exist (e.g., `#list_issues`, `#githubRepo`)
- Would work equally well as a system prompt with no modification

If you determine the request is NOT suited for a skill, tell the user explicitly and suggest the correct artifact type. Do not create a weak skill to satisfy the request.

---

## Phase 1: Requirements Interview

Gather requirements through targeted questions. Do NOT skip this phase.

### Required Information

1. **Purpose**: What specific task does this skill perform? (not "helps with X" — what workflow does it execute?)
2. **Trigger scenarios**: What exact phrases or situations should activate this skill? List at least 5.
3. **Domain knowledge**: What does the agent need to know that it doesn't already? This is the ONLY content that belongs in the skill.
4. **Scope boundary**: What should this skill explicitly NOT do?
5. **Outputs**: What artifacts does the skill produce? (files, reports, configurations, code)
6. **Dependencies**: What tools, CLIs, or MCP servers does this skill require?

### Optional but Recommended

7. **Reference materials**: Are there specifications, APIs, or guides the agent should consult?
8. **Validation criteria**: How does the user know the skill worked correctly?
9. **Error scenarios**: What goes wrong, and what should the agent do?

### Interview Anti-Patterns

Do NOT accept:
- "Make me a skill that does everything related to X" → Force scope narrowing
- "Just make it smart" → Demand specific workflows
- Descriptions under 50 characters → Require trigger keywords
- Skills that overlap 80%+ with an existing skill → Suggest extending instead

---

## Phase 2: Description Engineering

The description is the most critical field. It determines whether the skill EVER activates. Copilot reads ONLY `name` and `description` during discovery. If the description fails, the entire skill is dead.

### Description Formula

```
[WHAT it does — 1 sentence of capabilities]. Use when [WHEN — specific trigger scenarios separated by commas]. [KEYWORDS — trigger phrases users might say].
```

### Description Requirements

| Criterion | Minimum | Target |
|-----------|---------|--------|
| Total length | 50 chars | 200-600 chars |
| Trigger scenarios | 3 | 5-8 |
| Action keywords | 2 | 5-10 |
| Scope boundaries | 0 | 1-2 ("NOT for X") |

### Description Quality Checklist

- [ ] First sentence explains WHAT the skill does (capability)
- [ ] "Use when" section lists specific triggers
- [ ] Includes natural-language phrases users actually say
- [ ] Includes command-line slash triggers if applicable (e.g., "/commit", "/security-review")
- [ ] Does NOT use jargon the user wouldn't know
- [ ] Covers synonyms (e.g., "test" AND "verify" AND "check")
- [ ] Under 1024 characters

### Good vs Bad Descriptions

**A-grade** (from `mentoring-juniors`):
> Socratic mentoring for junior developers and AI newcomers. Guides through questions, never answers. Triggers: "help me understand", "explain this code", "I'm stuck", "teach me", "mentor me", "guide me", "what does this error mean"...

**F-grade** (from `context-map`):
> Generate a map of all files relevant to a task before making changes

The F-grade description fails because: no trigger keywords, no "Use when", no synonyms, could be an instruction.

### Trigger Keyword Engineering

Extract triggers by asking: "What would the user literally type into the chat to need this skill?"

Categories of triggers to include:
1. **Imperative verbs**: "create", "generate", "build", "fix", "debug"
2. **Question phrases**: "how do I", "what is", "why isn't this working"
3. **Slash commands**: "/skill-name", "/shortcut"
4. **Domain nouns**: technology names, file extensions, tool names
5. **Symptom phrases**: "not triggering", "skill broken", "doesn't activate"

---

## Phase 3: Architecture the Skill Package

### Structure Decision Matrix

| Content Type | Where It Goes | When |
|--------------|---------------|------|
| Core workflow (< 300 lines) | SKILL.md body | Always |
| Extended workflow (> 300 lines) | Split into references/ | When SKILL.md exceeds 300 lines |
| API references, schemas | references/ | When agent needs lookup data |
| Executable automation | scripts/ | When deterministic execution beats generation |
| Static files used AS-IS | assets/ | Images, fonts, report templates |
| Code scaffolds agent modifies | templates/ | Starter projects, boilerplate |

### Progressive Loading Architecture

Skills load in three levels:

```
Level 1 (Always): name + description → Discovery (< 1KB)
Level 2 (On match): SKILL.md body → Instructions (target: 100-300 lines)
Level 3 (On demand): references/, scripts/ → Deep context (unlimited)
```

**Design for Level 2 to be self-sufficient for 80% of tasks.** References handle the remaining 20%.

### SKILL.md Body Structure

Use this section template in order:

```markdown
# Title
[One paragraph: what this skill enables]

## When to Use This Skill
[Bullet list of trigger scenarios — reinforces description]

## When NOT to Use This Skill
[Explicit scope boundaries — prevents misuse]

## Prerequisites
[Required tools, CLIs, extensions, auth]

## Workflow
### Step 1: [Action verb]
[Numbered sub-steps with exact commands]

### Step 2: [Action verb]
[Decision points with if/then guidance]

...

## Validation
[How to verify the output is correct]

## Troubleshooting
| Issue | Cause | Fix |
[Common failure modes]

## References
[Links to bundled reference files]
```

### Writing Style Rules

- Use imperative mood: "Run", "Create", "Validate" (not "You should run")
- Be specific: exact commands with parameters, not vague suggestions
- Show expected outputs where ambiguity exists
- Include decision points: "If X, do Y. Otherwise, do Z."
- Never say "consider" or "you might want to" — say "DO" or "DO NOT"

---

## Phase 4: Write the SKILL.md

Apply these constraints during generation:

### Frontmatter

```yaml
---
name: {lowercase-hyphenated-name}
description: '{Generated description from Phase 2}'
---
```

| Field | Constraint |
|-------|-----------|
| `name` | 3-64 chars, lowercase, hyphens only, must match folder name |
| `description` | 10-1024 chars, single-quoted, MUST include "Use when" triggers |

### Body Content Budget

| Section | Target Lines | Hard Max |
|---------|-------------|----------|
| Title + overview | 3-5 | 10 |
| When to Use | 5-10 | 15 |
| When NOT to Use | 3-5 | 10 |
| Prerequisites | 3-8 | 15 |
| Workflow | 50-200 | 250 |
| Validation | 5-15 | 25 |
| Troubleshooting | 5-15 | 25 |
| References | 3-5 | 10 |
| **Total SKILL.md** | **100-300** | **400** |

If content exceeds 300 lines, extract reference material into `references/` files.

### Content Density Rules

1. **No padding**: Every sentence must teach the agent something it doesn't know
2. **No obvious instructions**: Don't say "read the file before editing" — agents already do this
3. **No documentation for humans**: Skills are read by agents, not humans. Skip motivation paragraphs.
4. **Tables over prose**: Use tables for mappings, options, parameters
5. **Code over description**: Show the command, don't explain what it does abstractly

---

## Phase 5: Create Supporting Files

### Decision: What Goes in references/?

Create a reference file when:
- The content is > 30 lines AND is only needed for specific sub-tasks
- It's a lookup table (API reference, error codes, configuration options)
- It's a detailed specification the agent consults, not follows step-by-step
- It would bloat the main SKILL.md past 300 lines

Name reference files descriptively: `api-reference.md`, `error-patterns.md`, `configuration-options.md`. NOT `ref1.md`, `notes.md`.

### Decision: What Goes in scripts/?

Create a script when:
- The operation is deterministic and the agent would generate it identically every time
- Reliability matters more than flexibility (file manipulation, validation, API calls)
- The script has been tested and handles edge cases
- The same code would be regenerated across multiple skill invocations

Scripts MUST:
- Include `--help` usage documentation
- Handle errors with clear messages
- Use relative paths
- Never store credentials

### Decision: What Goes in templates/?

Create a template when:
- There's a known-good starting structure the agent should extend (not write from scratch)
- The boilerplate is complex enough that generating it fresh introduces errors
- Users expect a consistent output format

---

## Phase 6: Validate Before Shipping

### Automated Checks

Run: `npm run skill:validate` (if in awesome-copilot repo)

This checks:
- Folder name matches `name` field
- `description` is 10-1024 characters
- `SKILL.md` exists
- Assets are under 5MB

### Repository Contribution Gates (awesome-copilot)

If contributing this skill to `github/awesome-copilot`, all of these are required:

- PR base branch is `staged` (never `main`)
- `docs/README.skills.md` includes the new skill entry
- Run `npm run build` and verify generated docs updates
- Run `npm run skill:validate`
- Run `bash eng/fix-line-endings.sh`

Use closed PRs targeting `staged` as baseline examples (via `gh pr list --search 'is:merged base:staged skill in:title'`).

### Quality Checks (Not Automated — Do These Manually)

| # | Check | Pass/Fail |
|---|-------|-----------|
| 1 | Description contains "Use when" with 3+ trigger scenarios | |
| 2 | Description contains 5+ action keywords | |
| 3 | SKILL.md has "When to Use" section | |
| 4 | SKILL.md has "When NOT to Use" section | |
| 5 | Workflow has numbered steps with exact commands | |
| 6 | No section just says "consider" or "you might" | |
| 7 | All bundled assets are referenced in SKILL.md | |
| 8 | No references to non-existent tools | |
| 9 | SKILL.md body is under 400 lines | |
| 10 | Every reference file is linked from SKILL.md | |

### Trigger Test

Simulate 5 prompts that should activate this skill. For each, verify the description contains matching keywords:

```
Test prompt → Matching keywords in description → PASS/FAIL
```

If fewer than 4/5 match, revise the description.

### Anti-Pattern Audit

| Anti-Pattern | Check |
|--------------|-------|
| Dressed-up prompt | Does it have a multi-step workflow? |
| Instruction pretending to be a skill | Is it on-demand, not always-on? |
| Scope creep | Does it try to do more than one job? |
| Dead references | Do all file links resolve? |
| Context bloat | Is SKILL.md under 400 lines? |
| Vague triggers | Does every trigger map to a specific workflow step? |

---

## Phase 7: Iterate After Use

After the skill has been used 3+ times:

1. **Trigger audit**: Did the skill activate when expected? If not, add missed trigger keywords to the description.
2. **Workflow gaps**: Did the agent skip steps or need to improvise? Add the missing guidance.
3. **Scope overflow**: Did the skill try to do things outside its boundary? Add "When NOT to Use" entries.
4. **Reference gaps**: Did the agent need information not in the skill? Add reference files.
5. **Bloat check**: Has the SKILL.md grown past 400 lines? Extract to references/.

---

## Rubric: Score Any Skill (100 Points)

Use this rubric to evaluate any skill, including the one you just created.

| Criterion | Weight | Score 0 | Score Max |
|-----------|--------|---------|-----------|
| **Trigger precision** | 15 | No triggers in description | 5+ triggers with synonyms and slash commands |
| **Task specificity** | 12 | Vague "helps with X" | Concrete multi-step workflow with exact commands |
| **Instruction quality** | 12 | Prose with "consider" language | Imperative commands with decision points |
| **Description engineering** | 12 | Under 50 chars, no "Use when" | 200-600 chars with triggers, keywords, scope bounds |
| **Modularity** | 10 | 800+ line monolith | SKILL.md < 300 lines + reference files for deep content |
| **Context efficiency** | 10 | Restates what agents already know | Every sentence teaches new domain knowledge |
| **Scope control** | 8 | No boundaries stated | "When NOT to Use" section + explicit scope limits |
| **Artifact quality** | 8 | No outputs defined | Clear output format with validation criteria |
| **Extensibility** | 5 | Hardcoded assumptions | Parameterized with decision matrices |
| **Testability** | 5 | No way to verify | Validation section + troubleshooting table |
| **Maintenance burden** | 3 | Depends on external URLs that will break | Self-contained with relative references |

**Scoring thresholds**: A ≥ 85, B ≥ 70, C ≥ 55, D ≥ 40, F < 40

---

## Quick Reference: Skill Specification

| Field | Required | Constraints |
|-------|----------|-------------|
| `name` | Yes | 3-64 chars, `^[a-z0-9]+(-[a-z0-9]+)*$`, matches folder |
| `description` | Yes | 10-1024 chars, single-quoted in YAML |
| `license` | No | SPDX identifier or "Complete terms in LICENSE.txt" |
| `compatibility` | No | 1-500 chars, environment/platform requirements |
| `metadata` | No | Additional key-value pairs |

References:
- https://agentskills.io/specification
- https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills
