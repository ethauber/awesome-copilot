# Pre-Ship Checklist

Complete every check before publishing a skill. Items marked REQUIRED must pass; items marked RECOMMENDED are strongly advised.

## Structural Checks (REQUIRED)

- [ ] Folder name is lowercase with hyphens (regex: `^[a-z0-9]+(-[a-z0-9]+)*$`)
- [ ] Folder contains SKILL.md file
- [ ] `name` field in frontmatter matches folder name exactly
- [ ] `name` field is 3-64 characters
- [ ] `description` field is 10-1024 characters
- [ ] `description` field is wrapped in single quotes in YAML
- [ ] All referenced files exist (check every relative link in SKILL.md)
- [ ] All bundled assets are under 5MB each
- [ ] SKILL.md body is under 400 lines (target: 100-300)

## Description Quality Checks (REQUIRED)

- [ ] Description starts with WHAT the skill does (capability statement)
- [ ] Description contains "Use when" or equivalent trigger context
- [ ] Description contains at least 3 trigger scenarios
- [ ] Description contains at least 5 action keywords
- [ ] Description does not use jargon users wouldn't know

## Content Quality Checks (REQUIRED)

- [ ] Has "When to Use This Skill" section (or equivalent)
- [ ] Has "When NOT to Use This Skill" section (or equivalent)
- [ ] Has multi-step workflow with numbered steps
- [ ] Steps use imperative mood ("Run", "Create", not "You should run")
- [ ] Steps include exact commands or decision criteria
- [ ] No references to non-existent tools or APIs
- [ ] No "consider" or "you might want to" language

## Progressive Loading Checks (RECOMMENDED)

- [ ] If SKILL.md > 300 lines, deep content is in references/
- [ ] Every reference file is linked from SKILL.md
- [ ] Reference files have descriptive names (not ref1.md, notes.md)
- [ ] Core workflow is self-sufficient without reading reference files

## Validation Checks (RECOMMENDED)

- [ ] Has Validation or Troubleshooting section
- [ ] Troubleshooting table covers 3+ common failure modes
- [ ] Expected output format is explicitly defined

## Trigger Test (REQUIRED)

Write 5 realistic user prompts that should activate this skill:

1. Prompt: ________________________________ → Keywords matched: _____ → PASS / FAIL
2. Prompt: ________________________________ → Keywords matched: _____ → PASS / FAIL
3. Prompt: ________________________________ → Keywords matched: _____ → PASS / FAIL
4. Prompt: ________________________________ → Keywords matched: _____ → PASS / FAIL
5. Prompt: ________________________________ → Keywords matched: _____ → PASS / FAIL

**Pass threshold**: 4 out of 5 prompts must match keywords in the description.

## Anti-Pattern Audit (REQUIRED)

- [ ] NOT a dressed-up prompt (has multi-step workflow, not just a role statement)
- [ ] NOT an always-on instruction (is on-demand, not applicable to all files)
- [ ] NOT scope-creeping (does one job, not three)
- [ ] NOT a monolith (SKILL.md under 400 lines for body content)
- [ ] NOT vague-triggered (every trigger maps to a specific workflow step)

## Final Sign-Off

| Check | Status |
|-------|--------|
| `npm run skill:validate` passes | ☐ |
| PR base branch is `staged` (not `main`) | ☐ |
| `docs/README.skills.md` updated (directly or via `npm run build`) | ☐ |
| `npm run build` completed successfully | ☐ |
| `bash scripts/fix-line-endings.sh` completed | ☐ |
| All REQUIRED checks above pass | ☐ |
| Trigger test passes (4/5+) | ☐ |
| Anti-pattern audit clean | ☐ |
| Self-evaluation score ≥ 70 (B grade) | ☐ Score: ___ |
