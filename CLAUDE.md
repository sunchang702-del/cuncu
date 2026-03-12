# CLAUDE.md

This file provides guidance to AI assistants working in this repository.

## Repository Overview

- **Name**: cuncu
- **Status**: New / empty repository — no source files exist yet.
- **Remote**: `http://127.0.0.1/git/sunchang702-del/cuncu`

This document should be updated as the project evolves to reflect the actual
codebase structure, tooling, and conventions.

---

## Codebase Structure

> _To be filled in once the project is initialized._

When source files are added, document the top-level layout here, for example:

```
cuncu/
├── src/          # Application source code
├── tests/        # Test suites
├── docs/         # Documentation
├── scripts/      # Build / utility scripts
└── CLAUDE.md     # This file
```

---

## Development Workflow

### Branching Strategy

- `main` — stable, production-ready code; never push directly.
- `dev` / `develop` — integration branch for feature work.
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted branches must follow the pattern: `claude/<task-id>`

### Creating a Branch

```bash
git checkout -b feature/my-feature
```

### Commits

- Write concise, imperative commit messages: `Add login endpoint`, not `Added login endpoint`.
- One logical change per commit.
- Reference issue numbers when applicable: `Fix null pointer in parser (#42)`.

### Push & Pull Requests

```bash
git push -u origin <branch-name>
```

- Open a PR against `main` (or `dev` if an integration branch exists).
- Keep PRs small and focused; one concern per PR.
- PRs must pass all CI checks before merging.

---

## Running Tests

> _To be filled in once a test framework is configured._

Document the test command here once available, e.g.:

```bash
# Example — update with actual command
npm test
# or
pytest
# or
go test ./...
```

All tests must pass before committing or pushing.

---

## Code Style & Conventions

### General

- Prefer clarity over brevity; name variables and functions descriptively.
- Keep functions small and single-purpose.
- Avoid dead code — delete rather than comment out.
- Do not add comments that merely restate what the code does; only comment
  on *why* something is done if the reason is non-obvious.

### Language-Specific

> _Fill in once the primary language(s) are decided._

| Language   | Formatter  | Linter     |
|------------|------------|------------|
| TypeScript | Prettier   | ESLint     |
| Python     | Black      | Ruff/Flake8|
| Go         | gofmt      | golangci-lint |

Run formatters and linters before every commit.

---

## Environment & Configuration

- Store secrets and environment-specific values in `.env` (never committed).
- Provide `.env.example` with all required keys documented (no real values).
- Use environment variables for any value that changes between environments
  (dev / staging / prod).

---

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before editing** — always read a file before modifying it.
2. **Minimal changes** — make only the changes required by the task; do not
   refactor unrelated code.
3. **No speculative additions** — do not add error handling, abstractions, or
   features not explicitly requested.
4. **Security** — never introduce command injection, SQL injection, XSS, or
   other OWASP Top 10 vulnerabilities. Fix any spotted immediately.
5. **No secrets** — never commit API keys, passwords, tokens, or credentials.
6. **Branch discipline** — develop on the branch specified in the task;
   never push to `main` without explicit permission.
7. **Commit messages** — follow the conventions in the *Commits* section above.
8. **Confirm before destructive actions** — deleting files, force-pushing,
   dropping data, or any hard-to-reverse operation requires explicit user
   confirmation.
9. **Update this file** — when significant new structure, tooling, or
   conventions are introduced, update this CLAUDE.md to reflect them.

---

## Updating This File

This file should be kept current. After any significant change to the project
(new language, new framework, new CI pipeline, directory restructure), update
the relevant section above and commit the change alongside the code change.
