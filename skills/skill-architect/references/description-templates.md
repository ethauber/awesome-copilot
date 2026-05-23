# Description Templates

Ready-to-use description formulas for common skill categories. Copy, fill in the blanks, and customize.

## Formula

```
[WHAT — one sentence of capabilities]. Use when [WHEN — 3-8 trigger scenarios]. Triggers: [KEYWORDS — natural-language phrases].
```

---

## Template 1: Code Generation Skill

```
Generate [artifact type] for [technology/framework] projects. Use when asked to create [artifact], scaffold [artifact], build [artifact], or set up [technology]. Supports [languages/platforms]. Covers [capabilities 1, 2, 3]. Triggers: "create [artifact]", "scaffold", "generate [artifact]", "set up [technology]", "new [artifact]".
```

**Example** (MCP server generator):
```
Generate a complete MCP server project in Python with tools, resources, and proper configuration. Use when asked to create an MCP server, scaffold a Model Context Protocol project, or set up a Python MCP server. Supports stdio and HTTP transports. Triggers: "create MCP server", "MCP server Python", "scaffold MCP", "Model Context Protocol".
```

---

## Template 2: Code Review / Analysis Skill

```
[Analysis type] for [domain/codebase type]. Use when asked to review, audit, check, validate, or verify [specific aspects]. Covers [categories 1, 2, 3]. Never modifies code — only reports findings. Triggers: "review", "audit", "check [aspect]", "validate", "is this [quality]?", "[domain] review".
```

**Example** (security review):
```
AI-powered codebase security scanner that traces data flows, understands component interactions, and catches vulnerabilities pattern-matching tools miss. Use when asked to scan code for security vulnerabilities, find bugs, check for SQL injection, XSS, hardcoded secrets, or any request like "is my code secure?". Covers injection, auth, secrets, crypto, dependencies, business logic. Triggers: "security review", "audit", "/security-review", "check for vulnerabilities".
```

---

## Template 3: Workflow / Process Skill

```
[Process description] for [context]. Use when asked to [action 1], [action 2], or [action 3]. Produces [output artifacts]. Includes [sub-capabilities]. Triggers: "[verb] [noun]", "[alternative verb]", "[domain phrase]", "[slash command]".
```

**Example** (git commit):
```
Execute git commit with conventional commit message analysis, intelligent staging, and message generation. Use when user asks to commit changes, create a git commit, or mentions "/commit". Supports auto-detecting type and scope, generating messages from diff, interactive commit with overrides, intelligent file staging. Triggers: "commit", "git commit", "/commit".
```

---

## Template 4: Azure / Cloud Service Skill

```
[What it does with which Azure service]. Use when [specific cloud tasks: provisioning, configuring, deploying, diagnosing, optimizing]. Covers [capabilities]. Triggers: "[service name]", "[task verb] [service]", "[CLI command]", "Azure [service]".
```

---

## Template 5: Learning / Mentoring Skill

```
[Teaching approach] for [audience]. Guides through [methodology], never [anti-behavior]. Use when users say [trigger phrases covering: confusion, learning, stuck, beginner, explain, teach]. Triggers: "[help phrase 1]", "[help phrase 2]", "[question phrase]", "[symptom phrase]", "[domain term]".
```

---

## Template 6: DevOps / Infrastructure Skill

```
[Infrastructure task] for [platform/tool]. Use when asked to [deploy], [configure], [monitor], [optimize], or [troubleshoot] [systems]. Covers [capability areas]. Requires [prerequisites]. Triggers: "[tool name]", "[deploy verb]", "[configure verb]", "[platform name]", "[infra noun]".
```

---

## Template 7: Meta / Creation Skill

```
[Create/design/evaluate] [artifact type]. Use when asked to "[create verb] [artifact]", "[improve verb] [artifact]", "[debug verb] [artifact]", or when [artifact] is [symptom]. Produces [output files]. Triggers: "create [artifact]", "make [artifact]", "fix my [artifact]", "[artifact] not working", "design [artifact]", "improve [artifact]".
```

---

## Description Length Guide

| Quality | Chars | Triggers | Example |
|---------|-------|----------|---------|
| F | < 50 | 0 | "Web testing helpers" |
| D | 50-100 | 1 | "Create a README.md for the project" |
| C | 100-200 | 2-3 | "Generate commit messages. Use when committing." |
| B | 200-400 | 4-6 | Good trigger coverage, missing synonyms |
| A | 400-800 | 7-15 | Full capability + triggers + keywords + scope |

**Target**: 200-600 characters. Beyond 800, you're approaching the 1024-char limit and should prioritize the highest-frequency triggers.
