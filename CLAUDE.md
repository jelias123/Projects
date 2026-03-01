# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** `jelias123/Projects`
**Status:** Newly initialized — no source code committed yet.

This file will be updated as the project evolves. Until then, the sections below establish the foundational conventions AI assistants should follow when contributing to this repository.

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Claude-initiated branches: `claude/<task-slug>-<session-id>`

### Commits
- Write clear, imperative commit messages (e.g. "Add user authentication module")
- Keep commits focused — one logical change per commit
- Never amend published commits; create a new commit instead
- Never skip pre-commit hooks (`--no-verify`)

### Pushing
- Always use `git push -u origin <branch-name>` for first push
- Never force-push to `main`/`master`
- Open a pull request for review before merging to the default branch

---

## Development Conventions

### General Principles
- Prefer editing existing files over creating new ones
- Avoid over-engineering: implement only what is required for the current task
- Do not add docstrings, comments, or type annotations to unchanged code
- Remove dead code rather than commenting it out
- Only validate at system boundaries (user input, external APIs)

### Security
- Never commit secrets, credentials, or `.env` files
- Sanitize all user input; avoid SQL injection, XSS, command injection
- Follow OWASP Top 10 guidelines when writing web-facing code

---

## Testing

*(Update this section when a testing framework is chosen.)*

- All new functionality should be covered by tests
- Run the full test suite before committing
- Tests live alongside source code or in a dedicated `tests/` directory

---

## Code Style & Linting

*(Update this section when linters/formatters are configured.)*

- Follow the style enforced by the project's linter/formatter
- Run linting as part of the pre-commit workflow
- Do not suppress linting warnings without a documented reason

---

## CI/CD

*(Update this section when CI is configured.)*

- All commits must pass CI before merging
- Do not merge branches with failing checks

---

## File & Directory Layout

*(Update this section as the project structure emerges.)*

```
Projects/
├── CLAUDE.md        # This file
└── ...              # Source code to be added
```

---

## Updating This File

Whenever significant project decisions are made — new frameworks adopted, directory structure established, CI configured, coding standards agreed upon — update this file to reflect the current state of the repository so that AI assistants always have accurate context.
