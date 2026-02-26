# CLAUDE.md — AI Assistant Guide for myLearning

This file provides context and conventions for AI assistants (e.g. Claude Code) working in this repository.

---

## Repository Overview

**Status:** Newly initialized repository — no source code has been added yet.

**Purpose:** `myLearning` is a personal learning repository. As content is added, update this file to reflect the actual project structure and conventions.

---

## Repository Structure

```
myLearning/
└── CLAUDE.md          # This file — AI assistant guide
```

As the project grows, document new top-level directories here. Common patterns to follow:

```
myLearning/
├── CLAUDE.md          # AI assistant guide (this file)
├── README.md          # Human-facing project overview
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
└── scripts/           # Utility/build scripts
```

---

## Development Workflow

### Branching Strategy

- **Main branch:** `main` (or `master`) — stable, production-ready code
- **Feature branches:** `feature/<short-description>`
- **Bug fix branches:** `fix/<short-description>`
- **AI-generated branches:** `claude/<task-description>-<session-id>` (auto-created by Claude Code)

### Making Changes

1. Create or switch to the appropriate branch
2. Make focused, atomic commits
3. Write clear commit messages (see format below)
4. Push and open a pull request for review

### Commit Message Format

Use concise, imperative-mood messages:

```
<type>: <short summary>

[Optional body explaining why, not what]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Examples:
```
feat: add user authentication module
fix: resolve null pointer in config loader
docs: update CLAUDE.md with project structure
```

---

## AI Assistant Guidelines

### General Principles

- **Read before editing:** Always read a file fully before modifying it.
- **Minimal changes:** Make only the changes necessary for the task — do not refactor, add comments, or "improve" unrelated code.
- **No speculative features:** Do not add error handling, logging, or abstractions for scenarios not explicitly requested.
- **Security first:** Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.

### Confirmations Required

Always ask the user before:
- Deleting files or directories
- Force-pushing or resetting git history
- Pushing to `main`/`master`
- Modifying CI/CD pipelines
- Sending messages, creating issues/PRs, or posting to external services

### Commit & Push

- Commit all changes to the designated feature branch, never directly to `main`.
- Use `git push -u origin <branch-name>`.
- Branch names must match the format `claude/<task>-<session-id>` for Claude Code sessions.

---

## Testing

*(Update this section once a testing framework is chosen.)*

- Run tests before committing: `<test command here>`
- All tests must pass before merging to `main`
- Add tests for new functionality

---

## Code Style & Linting

*(Update this section once a language and linter are configured.)*

- Follow the style enforced by the project's linter/formatter
- Run the formatter before committing
- Do not disable linting rules without a documented reason

---

## Environment & Configuration

*(Update this section as configuration files are added.)*

- Copy `.env.example` to `.env` for local development (never commit `.env`)
- Document required environment variables here as they are introduced

---

## Updating This File

This file should be updated whenever:
- New top-level directories or modules are added
- Build, test, or lint commands change
- New conventions are established by the team
- A major dependency is added or removed

Last updated: 2026-02-26
