# CLAUDE.md

This file provides context and guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Name:** propio-desarrollo-Maui
**Description:** Un experimento con proposito de concluirlo, granito a granito
*(An experiment with the purpose of concluding it, grain by grain)*

This is a personal, incremental development project. The philosophy is intentional: build slowly, commit often, and finish what you start. There is no rush — each small contribution ("granito" = grain of sand) counts.

## Current State

The project is in its **initial stage**. As of now, the repository contains:

- `README.md` — project title and description
- `CLAUDE.md` — this file

No technology stack, build system, or source code has been established yet.

## Development Philosophy

- **Incremental progress**: Small, focused commits over large sweeping changes
- **Finish what you start**: Prioritize completing features over adding new ones
- **Keep it simple**: Avoid over-engineering; prefer the simplest solution that works

## Git Conventions

### Branches

- `master` / `main` — stable, production-ready code
- Feature branches should be named descriptively: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- `claude/` prefix is used for AI-assisted branches

### Commit Messages

Write clear, descriptive commit messages in the imperative mood:

```
Add user authentication module
Fix broken navigation on mobile
Update README with setup instructions
```

- Keep the subject line under 72 characters
- Use the body for *why*, not *what* (the diff already shows what changed)
- Reference issues when relevant: `Fixes #42`

## Workflow Guidelines for AI Assistants

### Before Making Changes

1. Read any existing relevant files before modifying them
2. Understand the context and purpose of a file before editing
3. Prefer editing existing files over creating new ones
4. Do not create unnecessary boilerplate or placeholder files

### When Adding Code

- Match the style and conventions already present in the codebase
- Keep changes minimal and focused on the task at hand
- Do not add features, refactors, or "improvements" beyond what was asked
- Do not add comments unless the logic is genuinely non-obvious

### When the Tech Stack Is Established

Once a language/framework is chosen, update this file with:
- Build commands (install, run, test, lint)
- Project structure overview
- Key conventions (naming, file organization, etc.)
- How to run the test suite

## Future Sections (to be filled in as the project grows)

### Tech Stack
*To be defined.*

### Project Structure
*To be defined.*

### Setup & Installation
*To be defined.*

### Running the App
*To be defined.*

### Running Tests
*To be defined.*

### Linting & Formatting
*To be defined.*
