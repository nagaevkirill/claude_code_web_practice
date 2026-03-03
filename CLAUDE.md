# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Name:** claude_code_web_practice
**Owner:** nagaevkirill
**Purpose:** Practice repository for Claude Code on the web — used to explore and validate AI-assisted development workflows.

This repository was initialized empty. As code is added, update this file to reflect the actual project structure, tech stack, and conventions.

## Repository State

> Last updated: 2026-03-03
> Status: **Empty — no source files yet.**

When the project is populated, document the following sections below and remove this notice.

---

## Development Workflow

### Branch Strategy

- All development happens on feature branches prefixed with `claude/`
- Branch naming convention: `claude/<description>-<session-id>`
- Never push directly to `main` or `master`
- Always create a branch before making changes

```bash
git checkout -b claude/<feature-name>-<id>
```

### Commit Convention

Use clear, imperative commit messages that describe what changes were made and why:

```
Add authentication middleware for API routes
Fix race condition in async file processor
Refactor database connection pooling logic
```

- Present tense, imperative mood ("Add" not "Added")
- Keep the subject line under 72 characters
- Reference issue numbers when relevant: `Fix login redirect (#42)`

### Git Push

Always push with the upstream flag:

```bash
git push -u origin <branch-name>
```

Retry on network failures with exponential backoff (2s, 4s, 8s, 16s). Do not retry on 403 errors — check branch name and permissions instead.

---

## Project Structure

> To be filled in once source files exist.

When adding code, document the directory layout here:

```
/
├── src/          # Source code
├── tests/        # Test files
├── docs/         # Documentation
└── CLAUDE.md     # This file
```

---

## Tech Stack

> To be filled in once source files exist.

Document the languages, frameworks, and key libraries used.

---

## Build & Test Commands

> To be filled in once build scripts exist.

Document how to install dependencies, build, and run tests:

```bash
# Install dependencies
npm install   # or: pip install -r requirements.txt / cargo build / etc.

# Run tests
npm test

# Build
npm run build
```

---

## Code Conventions

### General Principles

- Write clear, self-documenting code — avoid unnecessary comments
- Keep functions small and focused on a single responsibility
- Prefer explicit over implicit behavior
- Do not add error handling for scenarios that cannot occur
- Avoid over-engineering; solve the current problem, not hypothetical future ones

### Security

- Never commit secrets, tokens, or credentials
- Validate all user input at system boundaries
- Sanitize data before rendering in templates (prevent XSS)
- Use parameterized queries to prevent SQL injection
- Follow the principle of least privilege

### AI Assistant Guidelines

When working as an AI in this repository:

1. **Read before editing** — always read a file before modifying it
2. **Minimal changes** — only change what is necessary to complete the task
3. **No speculative improvements** — do not refactor, add docstrings, or clean up code beyond the scope of the request
4. **No invented abstractions** — do not create helpers or utilities for one-off operations
5. **Preserve existing style** — match the formatting and conventions of surrounding code
6. **Check reversibility** — confirm with the user before destructive actions (deleting files, force pushes, dropping data)
7. **Update this file** — when the project structure evolves significantly, update CLAUDE.md to reflect the current state

---

## Git Configuration

- **Remote:** `http://local_proxy@127.0.0.1:44319/git/nagaevkirill/claude_code_web_practice`
- **Signing:** SSH key signing is enabled — commits will be signed automatically
- **GC Auto:** Disabled (managed externally)

---

## Session Start

When beginning work in this repository:

1. Fetch the latest changes: `git fetch origin`
2. Check out the correct feature branch
3. Read CLAUDE.md (this file) to understand the current state
4. Read any relevant source files before making changes
5. Verify tests pass before committing: run the test command documented above
