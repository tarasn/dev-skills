---
name: plan
description: Create a comprehensive, structured plan for complex tasks. Use when asked to plan a change, design a new feature, or break down a large request into actionable steps before implementation.
model: claude-opus-4-6
---

# Task planning

Use this skill only for work that benefits from explicit sequencing: large changes, ambiguous requests, cross-cutting refactors, new features, migrations, or tasks with meaningful risk. Do not produce a heavyweight plan for a trivial one-file change that can be executed directly.

Plan from the actual repository and current task, not from generic best practices alone. Read enough of the codebase to understand existing patterns before proposing changes.

## Workflow

### 1. Clarify the request

Identify:
- The concrete outcome the user wants.
- What is in scope and out of scope.
- Constraints such as deadlines, compatibility requirements, rollout limits, or tooling restrictions.
- Any assumptions you must make because the request is incomplete.

If a key requirement is missing and planning around the wrong assumption would materially change the solution, call that out explicitly.

### 2. Inspect the existing system

Ground the plan in the current implementation:
- Find related files, modules, commands, or workflows already in the repo.
- Look for existing patterns to extend instead of inventing a parallel design.
- Identify the likely change surface: code, config, docs, infra, tests, scripts, or data.
- Note dependencies, integration points, and ownership boundaries.

Summarize only the findings that affect the plan.

### 3. Choose the approach

State the implementation strategy in a few concrete points:
- What will be added, changed, or removed.
- Why this approach fits the existing system better than obvious alternatives.
- Where the main risks are: regressions, migrations, performance, security, or operational complexity.
- What can be deferred to keep the first pass focused.

If multiple valid approaches exist, recommend one and briefly explain the tradeoff.

### 4. Break the work into execution steps

Produce a sequence of atomic steps that someone can actually execute. Each step should:
- Change one logical thing.
- Name the likely files or areas involved when known.
- Leave the system in a coherent state.
- Build on earlier steps in the right order.

Separate implementation work from validation, rollout, or cleanup work when that improves clarity.

### 5. Define validation

Tie verification directly to the planned changes:
- Automated checks: unit, integration, end-to-end, lint, typecheck, build, or migration checks.
- Manual verification: user flows, CLI commands, API calls, or edge cases worth spot-checking.
- Failure signals: what would indicate the change is incomplete or unsafe to ship.

If tests are missing today, say what should be added and what must be verified manually in the meantime.

## Output format

Use a concise structure like this:

```markdown
# Plan: [task]

## Goal
- [Desired outcome]

## Current-state findings
- [Relevant observation from the repo or environment]

## Assumptions and risks
- [Important assumption]
- [Main regression or delivery risk]

## Implementation strategy
- [Recommended technical approach]

## Execution steps
1. [First concrete step]
2. [Next concrete step]
3. [Next concrete step]

## Validation
- [Automated check]
- [Manual verification]
```

Keep the plan high signal:
- Do not restate obvious parts of the user request.
- Do not include filler steps like "write code" or "test everything".
- Do not prescribe files or components you have not inspected unless you clearly mark them as likely targets.
- Prefer 5 to 9 meaningful steps over an exhaustive task dump.

## Planning checklist

Before finalizing the plan, verify:
- [ ] The goal is concrete and scoped.
- [ ] The plan reflects the current codebase, not a hypothetical architecture.
- [ ] The recommended approach is justified against at least one plausible alternative when the choice matters.
- [ ] The steps are ordered and executable.
- [ ] Validation covers the primary risk areas.
- [ ] Assumptions and unknowns are explicit.
