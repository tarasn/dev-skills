# Gemini CLI Skills Repository (dev-skills)

This repository is a collection of "skills" for the Gemini CLI. Each skill provides specialized instructions, workflows, and expert guidance to help Gemini perform software engineering tasks more effectively.

## Directory Overview

The project is organized into individual skill directories. Each directory contains a `SKILL.md` file that defines the skill's behavior and instructions.

### Key Skills
- **commit**: Provides a comprehensive workflow for creating high-quality, atomic commits following the Conventional Commits specification. It includes instructions for understanding changes, staging specific hunks, and formatting commit messages.
- **cr**: Performs a thorough code review of changes, evaluating correctness, security, design, performance, and test coverage with structured, actionable feedback.
- **plan**: Create a comprehensive, structured plan for complex tasks. It includes steps for requirement analysis, codebase research, task breakdown, and validation strategies.

## Project Structure

- **`/<skill-name>/SKILL.md`**: The primary file for each skill. It contains:
    - **YAML Frontmatter**: Metadata like the skill's `name` and `description`.
    - **Markdown Content**: Detailed instructions, commands, and best practices for the specific task.

## Usage

These skills are intended to be consumed by the Gemini CLI to enhance its capabilities. To add a skill from a GitHub repository, you can use the `skillfish` tool:

```shell
npx skillfish add <owner/repo>
```

When working in this repository, ensure that any new skills follow the established directory structure and `SKILL.md` format.
