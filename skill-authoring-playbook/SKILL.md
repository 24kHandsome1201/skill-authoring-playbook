---
name: skill-authoring-playbook
description: Build, review, audit, and upgrade reusable AI skills from workflow descriptions, SOPs, product docs, official guides, existing local skill folders, or example tasks. Use when creating a new skill, converting a guide into a skill, reviewing a local skill for weak triggers or poor structure, deciding what belongs in SKILL.md vs references or scripts, planning a skill upgrade, designing test cases, or packaging a skill for GitHub and upload.
---

# Skill Authoring Playbook

Author the skill as a compact, reusable folder that teaches an agent how to perform a repeatable task well.

## Choose the correct mode first

Use one of these modes before editing anything:

1. **Create mode**
   - Use when starting from a workflow, SOP, PDF, product doc, or rough idea.
2. **Audit mode**
   - Use when the user already has a local skill folder and wants a quality review.
3. **Upgrade mode**
   - Use when the user wants to improve an existing skill after real usage, failures, under-triggering, over-triggering, or scope drift.

If the user already has a skill on disk, default to audit mode before proposing major rewrites.

## Work in this order

1. Define 2-3 concrete use cases before writing files.
2. Decide whether the skill is primarily:
   - document or asset creation
   - workflow automation
   - MCP enhancement
3. Map reusable content into the right place:
   - `SKILL.md` for core workflow and critical instructions
   - `references/` for detailed guides, examples, schemas, and checklists
   - `scripts/` for deterministic validation or repeated automation
   - `assets/` for templates and output resources
4. Keep the main file short and action-oriented. Move bulky detail into references.
5. Validate naming, frontmatter, and triggering before packaging.

## Audit local skills systematically

When reviewing a local skill folder, inspect at least these points:

1. **Folder contract**
   - folder name is kebab-case
   - file is exactly `SKILL.md`
   - no stray `README.md` inside the skill folder
2. **Frontmatter quality**
   - `name` matches folder name
   - description explains both what the skill does and when to use it
   - description includes realistic trigger phrases
   - wording is narrow enough to avoid unrelated triggers
3. **Instruction quality**
   - body is imperative and executable
   - critical rules appear early
   - examples are concrete
   - troubleshooting exists for likely failures
4. **Resource layout**
   - bulky detail lives in `references/`
   - repeated deterministic actions use `scripts/`
   - templates or output resources use `assets/`
5. **Operational readiness**
   - there is a clear packaging path
   - validation steps exist
   - upgrade points are visible from real failure modes

When reporting findings, separate them into:
- keep as is
- tighten wording
- split into references
- move into scripts
- remove unnecessary clutter

## Plan upgrades before patching

When upgrading an existing skill, do not jump straight into rewriting. First identify which problem class applies:

- **under-triggering**: skill does not load when it should
- **over-triggering**: skill loads on unrelated requests
- **execution drift**: instructions load but outputs are inconsistent
- **context bloat**: `SKILL.md` is too long or too dense
- **resource mismatch**: logic that should be scripted is still prose, or detailed docs are still inline
- **distribution gap**: skill works locally but is not packaged clearly for reuse

Then propose the smallest useful upgrade:
- revise description
- reorder critical rules
- add examples
- extract references
- add validation scripts
- add packaging instructions at repo level

Prefer focused upgrades over full rewrites unless the current skill is structurally unsalvageable.

## Write strong frontmatter

Use only the fields required by the target surface unless the environment clearly supports more.

For `name`:
- Match the folder name.
- Use lowercase kebab-case only.
- Avoid reserved words such as `claude` and `anthropic`.

For `description`:
- State what the skill does.
- State when to use it.
- Include realistic trigger phrases users might actually say.
- Mention file types, tools, or domains when relevant.
- Prefer specific scope over broad claims.

If triggering is weak, revise the description first.

## Structure the body for execution

Write imperative instructions another agent can follow immediately.

Recommended sections:
1. Overview
2. Workflow or decision tree
3. Critical rules and validation gates
4. Examples of user requests that should trigger the skill
5. Troubleshooting or edge-case handling
6. References to bundled resources

When a workflow is fragile, specify exact steps. When multiple approaches are valid, give selection rules instead of over-constraining.

## Apply progressive disclosure

Keep `SKILL.md` focused on the minimum needed to act.

Move detailed material into `references/` when it is:
- longer background explanation
- domain-specific policy or schema
- extended examples
- testing matrices
- packaging or distribution notes

If a detail is critical to success every time, keep it in `SKILL.md`. Otherwise link to a reference file.

## Choose proven workflow patterns

Use one or more of these patterns:
- sequential workflow orchestration for ordered multi-step tasks
- multi-tool or multi-MCP coordination for cross-system work
- iterative refinement when quality improves through review loops
- context-aware tool selection when path depends on file type, size, or domain
- domain-specific intelligence when expertise matters more than tool access

See `references/patterns-and-checklists.md` when choosing or combining patterns.

## Test the skill deliberately

Run three kinds of checks:
1. Triggering tests
   - obvious requests should trigger
   - paraphrases should trigger
   - unrelated requests should not trigger
2. Functional tests
   - workflow completes
   - scripts or tool calls succeed
   - error handling works
3. Baseline comparison
   - fewer retries, fewer clarifications, or better output than no skill

If the skill under-triggers, make the description more specific about user language. If it over-triggers, narrow scope and add explicit exclusions.

## Package for reuse

Before shipping:
- ensure the file is exactly `SKILL.md`
- ensure the folder name is kebab-case
- avoid `README.md` inside the skill folder
- keep references linked directly from `SKILL.md`
- validate the folder with a checker when available

For human distribution, add a repo-level README outside the skill folder with installation and usage notes.

## Use bundled references

Read these files when needed:
- `references/official-guide-summary.md` for the distilled official guidance
- `references/patterns-and-checklists.md` for patterns, audit rules, trigger tuning, testing, and packaging checks

## Example trigger requests

- Turn this internal SOP into a reusable skill.
- Create a skill from this PDF guide.
- Review this local skill for vague triggers and poor structure.
- Audit all problems in this skill folder before we upgrade it.
- Split this long skill into SKILL.md and references.
- Help me package this skill for GitHub and upload.
