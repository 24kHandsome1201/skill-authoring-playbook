# Skill Authoring Playbook

This repository packages the official Anthropic PDF guide into a reusable skill.

- Source PDF: `sources/The-Complete-Guide-to-Building-Skill-for-Claude.pdf`
- Source URL: https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
- Captured on: 2026-03-09

## Repo layout

- `skill-authoring-playbook/` - the actual skill folder to zip or install
- `sources/` - source PDF and extracted text for provenance

## What the skill does

Use the skill to:
- create a new skill from a workflow, SOP, or guide
- convert an existing document into a skill structure
- review a skill for trigger quality, structure, and packaging readiness
- tighten SKILL.md vs references vs scripts boundaries

## Install

### Claude.ai
1. Zip the `skill-authoring-playbook/` folder.
2. Upload it in Skills settings.

### Claude Code or compatible local setup
1. Copy `skill-authoring-playbook/` into your skills directory.
2. Enable or invoke it when creating or reviewing skills.

## Suggested prompts

- Turn this SOP into a skill using the skill-authoring-playbook.
- Review this skill for under-triggering and over-triggering.
- Convert this guide into a compact SKILL.md plus references.
