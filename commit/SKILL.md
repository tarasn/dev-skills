---
name: commit
description: Create high-quality, atomic commits following the Conventional Commits specification. Use when asked to commit changes, write a commit message, prepare a commit, or describe changes for version control.
---

# Committing Changes

Make small, atomic commits with clear messages that follow the Conventional Commits specification. This provides an easy set of rules for creating an explicit commit history and makes it easier to write automated tools.

## Workflow

### 1. Understand the Changes

If you don't already understand the changes, review them first:

```bash
git diff HEAD
git status --short
```

### 2. Stage and Commit

Make small, atomic commits—each commit should address one logical change. If your work spans multiple concerns (e.g., a refactor and a bug fix), break it into separate commits.

```bash
# Stage entire files
git add <files>

# Or stage specific hunks for finer control
git hunks list                            # List all hunks with IDs
git hunks add 'file:@-old,len+new,len'    # Stage specific hunks by ID

git commit -m "type(scope): description" -m "body" -m "BREAKING CHANGE: description"
```

## Conventional Commits Specification

The commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Structural Elements

1.  **fix:** Patches a bug in your codebase (correlates with `PATCH` in SemVer).
2.  **feat:** Introduces a new feature to the codebase (correlates with `MINOR` in SemVer).
3.  **BREAKING CHANGE:** A commit that has a footer `BREAKING CHANGE:`, or appends a `!` after the type/scope, introduces a breaking API change (correlates with `MAJOR` in SemVer). Can be part of any type.
4.  **Other types:** `build:`, `chore:`, `ci:`, `docs:`, `style:`, `refactor:`, `perf:`, `test:`, etc. are RECOMMENDED.
5.  **Scope:** A scope MAY be provided after a type to provide additional contextual information, e.g., `feat(parser): add ability to parse arrays`.
6.  **Footers:** Other than `BREAKING CHANGE:`, footers follow a convention similar to the [git trailer format](https://git-scm.com/docs/git-interpret-trailers).

### Rules

1.  Commits MUST be prefixed with a type (`feat`, `fix`, etc.), followed by the OPTIONAL scope, OPTIONAL `!`, and REQUIRED terminal colon and space.
2.  The type `feat` MUST be used when a commit adds a new feature.
3.  The type `fix` MUST be used when a commit represents a bug fix.
4.  A scope MUST consist of a noun describing a section of the codebase surrounded by parenthesis.
5.  A description MUST immediately follow the colon and space after the type/scope prefix. It is a short summary of the code changes.
6.  A commit body MUST begin one blank line after the description.
7.  One or more footers MAY be provided one blank line after the body. Each footer MUST consist of a word token, followed by either a `:<space>` or `<space>#` separator, followed by a string value.
8.  A footer's token MUST use `-` in place of whitespace characters, e.g., `Acked-by`. `BREAKING CHANGE` is also an allowed token.
9.  Breaking changes MUST be indicated in the type/scope prefix (with `!`), or as an entry in the footer.
10. If included as a footer, a breaking change MUST consist of the uppercase text `BREAKING CHANGE`, followed by a colon, space, and description.

## Examples

### Commit message with description and breaking change footer
```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

### Commit message with `!` to draw attention to breaking change
```
feat!: send an email to the customer when a product is shipped
```

### Commit message with scope and `!` to draw attention to breaking change
```
feat(api)!: send an email to the customer when a product is shipped
```

### Commit message with no body
```
docs: correct spelling of CHANGELOG
```

### Commit message with scope
```
feat(lang): add Polish language
```

### Commit message with multi-paragraph body and multiple footers
```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123
```
