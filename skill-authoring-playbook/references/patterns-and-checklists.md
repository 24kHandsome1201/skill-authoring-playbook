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

## Tuning rules

### If the skill under-triggers
- add more realistic trigger phrases
- mention relevant file types or systems
- clarify the exact user outcome

### If the skill over-triggers
- narrow the domain
- state exclusions explicitly
- replace vague verbs like help or manage with concrete tasks

### If execution is inconsistent
- bring critical rules higher in the file
- replace vague guidance with checklists
- convert fragile logic into scripts when possible
