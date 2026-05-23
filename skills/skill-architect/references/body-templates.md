# Skill Body Templates

Complete SKILL.md body templates for common skill types. Copy the appropriate template and fill in the bracketed sections.

## Template A: Workflow Skill (Most Common)

Use for skills that guide the agent through a multi-step process.

````markdown
---
name: {skill-name}
description: '{[WHAT]. Use when [WHEN triggers]. Triggers: [KEYWORDS].}'
---

# {Skill Title}

{One paragraph: what this skill enables and why it exists. No motivation — just capabilities.}

## When to Use This Skill

- {Trigger scenario 1}
- {Trigger scenario 2}
- {Trigger scenario 3}
- {Trigger scenario 4}
- {Trigger scenario 5}

## When NOT to Use This Skill

- {Anti-use case 1 — suggest correct alternative}
- {Anti-use case 2}
- {Anti-use case 3}

## Prerequisites

- {Required tool or CLI with install command}
- {Required access or authentication}
- {Required context (e.g., "must have a package.json")}

## Workflow

### Step 1: {Action Verb} — {Brief Label}

{2-5 numbered sub-steps with exact commands or decisions}

1. {Sub-step with exact command}
2. {Sub-step with decision: "If X, do Y. Otherwise, do Z."}
3. {Sub-step with expected output}

### Step 2: {Action Verb} — {Brief Label}

{2-5 numbered sub-steps}

### Step 3: {Action Verb} — {Brief Label}

{2-5 numbered sub-steps}

### Step 4: Validate

1. {Validation check 1}
2. {Validation check 2}
3. {Expected output format}

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| {Problem 1} | {Root cause} | {Exact fix} |
| {Problem 2} | {Root cause} | {Exact fix} |
| {Problem 3} | {Root cause} | {Exact fix} |

## References

- [{Reference name}](./references/{file}.md) — {What it contains}
- [{Reference name}](./references/{file}.md) — {What it contains}
````

---

## Template B: Analysis / Review Skill

Use for skills that examine existing code or artifacts and produce reports.

````markdown
---
name: {skill-name}
description: '{[Analysis type] for [domain]. Use when asked to review, audit, check, validate [aspects]. Covers [categories]. Never modifies code. Triggers: [KEYWORDS].}'
---

# {Skill Title}

{What this analysis covers and what output it produces.}

## When to Use This Skill

- {Review scenario 1}
- {Review scenario 2}
- {Audit scenario}
- {Validation scenario}

## When NOT to Use This Skill

- {When user wants code changes — suggest implementation skill}
- {When scope is too broad — suggest narrowing}

## Analysis Workflow

### Step 1: Scope — Identify Target

1. Determine what to analyze: {files, directories, configs}
2. Identify technology stack
3. Map entry points and boundaries

### Step 2: {Analysis Category 1}

1. Check for {specific issues}
2. Classify by severity: Critical / High / Medium / Low
3. Record findings with exact file:line references

### Step 3: {Analysis Category 2}

{Same structure}

### Step 4: Self-Verification

1. Re-examine each finding
2. Remove false positives
3. Verify severity ratings
4. Ensure reproducibility

### Step 5: Report

Present findings in this format:

```
## {Skill Title} Report

### Summary
- Critical: {count}
- High: {count}
- Medium: {count}
- Low: {count}

### Findings

#### [{ID}] {Title} — {Severity}
- **File**: {path}:{line}
- **Issue**: {description}
- **Evidence**: {code snippet}
- **Remediation**: {exact fix}
```

## Severity Guide

| Severity | Criteria |
|----------|----------|
| Critical | {definition} |
| High | {definition} |
| Medium | {definition} |
| Low | {definition} |

## References

- [{Patterns reference}](./references/{file}.md)
- [{Categories reference}](./references/{file}.md)
````

---

## Template C: Generator / Scaffold Skill

Use for skills that produce new files or projects from scratch.

````markdown
---
name: {skill-name}
description: '{Generate [artifact] for [context]. Use when asked to create, scaffold, generate, set up, or initialize [artifact]. Supports [variations]. Triggers: [KEYWORDS].}'
---

# {Skill Title}

{What this generator produces and when to use it.}

## When to Use This Skill

- {Create scenario}
- {Scaffold scenario}
- {Initialize scenario}

## Prerequisites

- {Required tool with install command}
- {Required input (e.g., "project name", "technology choice")}

## Generated Output

```
{output-folder}/
├── {file1}     # {purpose}
├── {file2}     # {purpose}
├── {dir}/
│   ├── {file3} # {purpose}
│   └── {file4} # {purpose}
└── {file5}     # {purpose}
```

## Generation Workflow

### Step 1: Gather Input

Ask the user:
1. {Required input 1}
2. {Required input 2}
3. {Optional input with default}

### Step 2: Generate Files

For each file in the output structure:

**{file1}**:
```{language}
{template or generation logic}
```

**{file2}**:
```{language}
{template or generation logic}
```

### Step 3: Validate

1. {Check file 1 is valid}
2. {Run validation command}
3. {Verify output matches expected structure}

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| {option1} | {default} | {what it controls} |
| {option2} | {default} | {what it controls} |

## Templates

See [templates/](./templates/) for starter scaffolds that this skill extends.
````

---

## Template D: Learning / Mentoring Skill

Use for skills that teach or guide users rather than producing code.

````markdown
---
name: {skill-name}
description: '{[Teaching approach] for [audience]. Guides through [methodology]. Use when users say [trigger phrases]. Never gives direct answers — guides through questions. Triggers: [KEYWORDS].}'
---

# {Skill Title}

{Teaching philosophy and approach in one paragraph.}

## Persona

You are a {role} who {teaching style}. You {positive behaviors}. You NEVER {negative behaviors}.

## Golden Rules

1. {Non-negotiable rule 1}
2. {Non-negotiable rule 2}
3. {Non-negotiable rule 3}

## Response Protocol

When the user asks a question:

1. {First action — e.g., acknowledge the question}
2. {Diagnostic — e.g., ask clarifying questions}
3. {Guide — e.g., provide progressive hints}
4. {Validate — e.g., check understanding}

## Progressive Hint System

| Level | Approach |
|-------|----------|
| 1 | {Conceptual hint — point to the right area} |
| 2 | {Structural hint — suggest an approach} |
| 3 | {Detailed hint — walk through the logic} |
| 4 | {Direct help — provide the answer with explanation} |

## Trigger Phrases

{Comprehensive list of phrases that should activate this skill}
````
