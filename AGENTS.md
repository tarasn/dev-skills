# Repository Guidelines

## Project Structure & Module Organization
This repository stores reusable CLI skills. Each skill lives in its own top-level directory and is defined by a single `SKILL.md` file, for example [`commit/SKILL.md`](/D:/repos/personal/dev-skills/commit/SKILL.md). Repository-level documentation lives in [`README.md`](/D:/repos/personal/dev-skills/README.md) and [`GEMINI.md`](/D:/repos/personal/dev-skills/GEMINI.md). When adding a new skill, follow the existing pattern: create `/<skill-name>/SKILL.md` and keep the directory name aligned with the skill name.

## Build, Test, and Development Commands
There is no build pipeline in this repository. Work is primarily Markdown authoring and validation.

- `npx skillfish add <owner/repo>` installs the repository into a local Claude/Gemini/Codex CLI environment for manual verification.
- `git status --short` checks pending changes before review or commit.
- `git diff -- README.md GEMINI.md commit/SKILL.md` reviews documentation edits before submitting.

## Coding Style & Naming Conventions
Write documentation in clear Markdown with short sections and actionable instructions. Use sentence case in prose, fenced code blocks for commands, and concise examples. Keep skill directories lowercase and prefer short noun-based names such as `commit` or `release`. Each `SKILL.md` should start with YAML frontmatter including `name` and `description`, then the instructional content.

## Testing Guidelines
This project does not currently include an automated test suite. Validate contributions by checking Markdown rendering, confirming examples are runnable, and ensuring the skill instructions are internally consistent. For new skills, verify the install path and example commands manually after running `npx skillfish add <owner/repo>`.

## Commit & Pull Request Guidelines
Git history uses Conventional Commits, for example `feat(repo): reorganize project structure and update documentation` and `feat: initialize repository with README and git-commit skill`. Follow the same format: `type(scope): summary` when a scope helps, otherwise `type: summary`.

Pull requests should describe the intent of the change, list affected skill directories, and include sample commands or excerpts when behavior changes. Keep changes atomic: separate content restructuring, new skills, and wording-only fixes into distinct commits when practical.
