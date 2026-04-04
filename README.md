# Gemini/Claude/Codex CLI Skills

A collection of specialized "skills" for the Gemini/Claude/Codex CLI to enhance software engineering workflows with expert guidance, standardized practices, and automated tasks.

## Available Skills

### [commit](./commit/SKILL.md)
Provides a comprehensive workflow for creating high-quality, atomic commits following the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### [cr](./cr/SKILL.md)
Perform a thorough code review of changes, focusing on correctness, security, design, performance, and test coverage.

### [plan](./plan/SKILL.md)
Create a comprehensive, structured plan for complex tasks, ensuring all requirements, dependencies, and success criteria are identified before implementation.

## Usage

To add a skill from this repository to your local Claude/Gemini/Codex CLI environment, use the `skillfish` tool:

```shell
npx skillfish add <owner/repo>
```

## Contributing

For information on the project structure and how to add new skills, please refer to [GEMINI.md](./GEMINI.md)/[CLAUDE.md](CLAUDE.md)/[AGENTS.md](AGENTS.md)
