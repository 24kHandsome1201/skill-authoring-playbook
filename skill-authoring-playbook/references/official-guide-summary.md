# Official Guide Summary

Source: The Complete Guide to Building Skills for Claude, fetched from the Anthropic resources site on 2026-03-09.

## Core idea

A skill is a folder that teaches an agent how to handle a repeatable task or workflow. The basic layout is:

- `SKILL.md` required
- `scripts/` optional
- `references/` optional
- `assets/` optional

## Design principles

### Progressive disclosure

Use three layers:
1. frontmatter metadata for triggering
2. SKILL.md body for core instructions
3. linked files for details loaded only when needed

### Composability

Assume other skills may also be active. Do not write instructions that depend on being the only loaded capability.

### Portability

Prefer structures that travel cleanly between surfaces. Note environment-specific needs only when necessary.

## Planning guidance

Start with 2-3 concrete use cases.

For each use case, identify:
- the user outcome
- the sequence of steps
- which tools are needed
- which best practices or domain knowledge should be embedded

Observed skill categories:
1. document and asset creation
2. workflow automation
3. MCP enhancement

## Frontmatter guidance

Minimum shape:

```yaml
---
name: skill-name
description: What it does and when to use it.
---
```

Rules:
- use kebab-case for the name
- match the folder name
- include both what and when in the description
- include realistic trigger phrases
- mention file types when relevant
- keep the description specific enough to avoid false triggers
- avoid angle brackets in frontmatter
- avoid reserved names using claude or anthropic

## Instruction-writing guidance

Write clear, actionable steps.

Prefer:
- numbered workflows
- validation gates
- concrete examples
- troubleshooting for common failures
- direct references to bundled resources

Move large detail into `references/` instead of bloating `SKILL.md`.

## Testing guidance

Test three layers:
1. triggering
2. functional correctness
3. comparison against doing the same task without the skill

Watch for:
- under-triggering, solved by improving description specificity
- over-triggering, solved by narrowing scope and adding exclusions
- execution issues, solved by clearer instructions or scripts

## Distribution guidance

Current guidance in the source document says to:
- host the skill in a GitHub repo
- keep a human README at repo level, not inside the skill folder
- provide installation and quick-start instructions
- test in real conversations after upload and iterate

## Practical takeaway

A strong skill is narrow enough to trigger correctly, specific enough to execute reliably, and small enough to keep context efficient.
