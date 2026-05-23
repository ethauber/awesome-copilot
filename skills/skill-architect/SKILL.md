---
name: skill-architect
description: 'Design, create, evaluate, and iteratively improve GitHub Copilot Agent Skills. Use when asked to "create a skill", "improve a skill", "evaluate a skill", "review a skill", "fix my skill", "why is my skill not triggering", "write a SKILL.md", "skill not working", "scaffold a skill", "skill quality", "skill description", or "skill triggers". Produces SKILL.md files and support files aligned to GitHub Copilot skills guidance and awesome-copilot repository standards.'
---

# Skill Architect

Design and maintain high-quality Agent Skills with strict scope control, strong trigger descriptions, progressive loading, and repository-ready validation.

Authoritative sources:
- [About agent skills (GitHub Docs)](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Adding agent skills for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- [Creating Effective Skills (awesome-copilot learning hub)](https://awesome-copilot.github.com/learning-hub/creating-effective-skills/)

## When to Use This Skill

- Create a new skill from scratch
- Improve a skill that is not triggering
- Audit an existing skill before shipping
- Decide if work belongs in `SKILL.md` vs `references/` vs `scripts/`
- Reduce skill bloat and enforce line-budget discipline

## When NOT to Use This Skill

- Creating `.prompt.md` files
- Creating `.instructions.md` files
- Creating `.agent.md` files
- General coding requests unrelated to skill authoring

## Operating Modes

1. **Create mode**: Build a new skill
2. **Audit mode**: Review/fix an existing skill

If user intent is "evaluate", "review", or "why isn't this triggering", use Audit mode and skip greenfield-only interview steps.

---

## Phase 0: Artifact Classification

Before writing anything, decide if this should be a skill at all.

| Question | If YES | If NO |
|----------|--------|-------|
| Multi-step, on-demand workflow needed? | Skill | Instruction or prompt |
| Bundled resources materially improve reliability? | Skill | Instruction or prompt |
| Single-shot reusable prompt template? | Prompt | Skill or instruction |
| Always-on coding standard across files? | Instruction | Skill |

Hard rule: If the content would be under ~30 lines and needs no bundled resources, do not create a skill.

---

## Phase 1: Capture Inputs

### Create Mode Inputs

1. Purpose: exact workflow outcome
2. Trigger scenarios: at least 5 realistic user phrasings
3. Scope boundaries: what this skill must not do
4. Outputs: concrete artifacts/files/reports
5. Dependencies: tools, CLIs, MCP servers

### Audit Mode Inputs

1. Read existing `SKILL.md` and support files
2. Score against [evaluation-rubric.md](./references/evaluation-rubric.md)
3. Identify trigger, scope, and structure failures
4. Propose concrete edits (not generic advice)

---

## Phase 2: Engineer the Description

Description quality determines discovery quality.

Formula:

```
[WHAT capability]. Use when [WHEN scenarios]. Triggers: [keywords users actually say].
```

Quality gates:

- [ ] Includes capability statement (WHAT)
- [ ] Includes trigger context (WHEN)
- [ ] Includes 5+ practical keywords
- [ ] Uses user language, not internal jargon
- [ ] Fits 10-1024 chars

Use [description-templates.md](./references/description-templates.md) for category-specific templates.

---

## Phase 3: Package Architecture

| Content | Location | Rule |
|--------|----------|------|
| Core workflow | `SKILL.md` | Keep focused and executable |
| Deep reference material | `references/` | Move lookup-heavy content out of SKILL.md |
| Deterministic automation | `scripts/` | Prefer scripts for repeatable operations |
| Starter scaffolds | `templates/` | Put modifiable boilerplate here |
| Static resources | `assets/` | Use for non-modified artifacts |

Progressive loading model:

1. Discovery: `name` + `description`
2. Activation: `SKILL.md`
3. On demand: `references/`, `scripts/`, `templates/`, `assets/`

Line budget:

- Target: 100-300 lines for `SKILL.md`
- Hard max: 400 lines
- If over 300, extract reference content

---

## Phase 4: Write the Skill Body

Required sections:

1. `When to Use This Skill`
2. `When NOT to Use This Skill`
3. `Prerequisites`
4. `Workflow` (numbered steps with decisions)
5. `Validation`
6. `Troubleshooting`
7. `References`

Execution rules:

- Use imperative, specific steps
- Include exact commands/criteria where relevant
- Avoid vague placeholders in final content
- Link every support file from `SKILL.md`

Use [body-templates.md](./references/body-templates.md).

---

## Phase 5: Validate Before Shipping

### Automated

- Run `npm run skill:validate`

### Repository gates for `github/awesome-copilot`

- PR base branch is `staged` (never `main`)
- `docs/README.skills.md` updated (directly or via build)
- Run `npm run build`
- Run `bash scripts/fix-line-endings.sh`

Closed-PR baseline query:

`gh pr list --search 'is:merged base:staged skill in:title'`

### Manual quality checks

Use [pre-ship-checklist.md](./references/pre-ship-checklist.md).

---

## Phase 6: Iterate After Use

After at least 3 real uses:

1. Trigger audit: did expected prompts activate the skill?
2. Workflow audit: where did the model improvise due to missing steps?
3. Scope audit: where did it overreach?
4. Context audit: what should move from `SKILL.md` to `references/`?
5. Size audit: keep `SKILL.md` under 400 lines

---

## Source of Truth References

- [evaluation-rubric.md](./references/evaluation-rubric.md) (single scoring source)
- [pre-ship-checklist.md](./references/pre-ship-checklist.md)
- [skill-patterns.md](./references/skill-patterns.md)
- [description-templates.md](./references/description-templates.md)
- [body-templates.md](./references/body-templates.md)
