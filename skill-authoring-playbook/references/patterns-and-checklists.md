# Patterns and Checklists

## Choose a framing

### Problem-first

Use when the user describes the outcome and expects the skill to choose the right workflow.

### Tool-first

Use when the user already has tool access and needs best-practice guidance for using it effectively.

## Common patterns

### 1. Sequential workflow orchestration

Use for ordered procedures with dependencies.

Include:
- explicit step order
- required inputs and outputs per step
- validation before advancing
- rollback or recovery guidance

### 2. Multi-system coordination

Use when the workflow spans multiple tools or MCP servers.

Include:
- clear phase boundaries
- data handoff rules
- validation between systems
- centralized error handling

### 3. Iterative refinement

Use when quality improves through review loops.

Include:
- initial draft step
- review or validation step
- refinement loop
- stopping condition

### 4. Context-aware tool selection

Use when one goal can be solved in different ways depending on the input.

Include:
- decision criteria
- fallback behavior
- brief explanation of why a path was chosen

### 5. Domain-specific intelligence

Use when the skill must apply policy, compliance, or specialized heuristics before taking action.

Include:
- pre-check rules
- approval or exception path
- audit or documentation requirements

## Trigger checklist

A good description should answer:
- what does the skill do
- when should it load
- what phrases might users say
- what files, tools, or domains does it cover
- what should it not cover if confusion is likely

## Local skill audit checklist

### Folder contract
- folder name is kebab-case
- file is exactly `SKILL.md`
- no `README.md` inside the skill folder
- optional directories are used intentionally, not by habit

### Frontmatter review
- `name` matches folder name
- description contains both what and when
- trigger phrases sound like real user language
- scope is specific enough to avoid accidental triggering

### Body review
- opening section tells the agent how to operate
- critical rules appear near the top
- examples are realistic rather than generic
- troubleshooting covers likely breakpoints
- references are linked directly from `SKILL.md`

### Resource review
- long background material is moved to `references/`
- repeated deterministic tasks are moved to `scripts/`
- templates or boilerplate are moved to `assets/`
- no duplicated content across files unless repetition is intentional and critical

## Upgrade decision tree

### If the skill under-triggers
- add realistic trigger phrases
- mention concrete file types, systems, or domains
- replace abstract claims with user outcomes

### If the skill over-triggers
- narrow the domain
- state exclusions explicitly
- replace vague verbs like help, manage, support with concrete tasks

### If execution is inconsistent
- move critical instructions upward
- replace vague guidance with checklists
- add validation or helper scripts for fragile logic

### If the file is bloated
- shrink `SKILL.md`
- move long examples and deep detail into `references/`
- keep only always-needed instructions in the main file

### If distribution is weak
- add repo-level README
- provide install path and zip instructions
- package only the actual skill folder for upload

## Quick validation checklist

### Before drafting
- identify 2-3 real use cases
- decide the main pattern
- choose which details belong in references or scripts

### During drafting
- folder name is kebab-case
- file is exactly `SKILL.md`
- frontmatter is valid YAML
- description contains both what and when
- body is imperative and actionable
- examples are realistic
- troubleshooting exists for likely failures

### Before packaging
- obvious trigger tests pass
- paraphrase trigger tests pass
- unrelated queries stay out of scope
- functional workflow works end to end
- large detail is moved out of SKILL.md
- no README is inside the skill folder
