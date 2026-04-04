# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A collection of CLI "skills" — Markdown-based instruction sets consumed by AI CLI tools (Claude Code, Gemini CLI, Codex, etc.). Skills are installed into local environments via `npx skillfish add <owner/repo>`.

## Structure

Each skill lives in its own top-level directory as `/<skill-name>/SKILL.md`. There is no build pipeline — all work is Markdown authoring.

### `SKILL.md` format

Every skill file must start with YAML frontmatter followed by instructional Markdown:

```markdown
---
name: <skill-name>
description: <one-line description of when to trigger this skill>
---

# <Skill Title>
...
```

## Adding a New Skill

1. Create `/<skill-name>/SKILL.md` using the format above.
2. Add an entry to the `## Available Skills` section in `README.md`.
3. Add a summary entry under `### Key Skills` in `GEMINI.md`.
4. Keep the directory name lowercase, short, and noun-based (e.g., `commit`, `release`).

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary` or `type: summary`.

Common types: `feat`, `fix`, `docs`, `refactor`, `chore`. Use a scope when it adds clarity (e.g., `feat(commit): ...`). Keep each commit atomic — separate new skills, content restructuring, and wording fixes into distinct commits.

## Validation

No automated tests. Manually verify by:
- Checking Markdown renders correctly.
- Running `npx skillfish add <owner/repo>` to confirm install path.
- Confirming all example commands in a skill are runnable and internally consistent.
