# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Current state

**This repository is currently empty.** As of the last update to this file it
contains no source code, no build configuration, and no commit history — only
this `CLAUDE.md` and the git metadata. There is no application, library, or
tooling to describe yet.

Because there is nothing to analyze, the sections below document the *conventions
and workflows* to follow, not an existing architecture. **When real code is
added, update this file** to describe the actual structure, build/test commands,
and project-specific conventions. Treat the placeholders below as a template to
fill in, not as a description of something that exists.

## Repository

- **Remote:** `hkhk23c-png/hkhk23c` (GitHub)
- **Primary working directory:** repository root

## Git workflow

- **Develop on feature branches.** The active feature branch for documentation
  work is `claude/claude-md-docs-cthx1c`. Create branches locally if they do not
  exist yet.
- **Never push directly to the default branch** without explicit permission.
- **Push with upstream tracking:** `git push -u origin <branch-name>`.
- On transient network failures, retry with exponential backoff (2s, 4s, 8s,
  16s) up to 4 times.
- **Do not open a pull request** unless the user explicitly asks for one.
- Write clear, descriptive commit messages explaining the *why*, not just the
  *what*.

## Project structure

_To be documented once code exists._ When adding the first code, record here:

- The top-level directory layout and what each directory is responsible for.
- Entry points (e.g. `main`, server bootstrap, CLI command).
- Where configuration, assets, and tests live.

## Build, test, and run

_To be documented once a toolchain is chosen._ When set up, record the exact
commands an assistant should run, for example:

- Install dependencies: `<command>`
- Build: `<command>`
- Run the app/dev server: `<command>`
- Run tests: `<command>`
- Lint / format / type-check: `<command>`

Prefer running the full check suite (lint + types + tests) before committing.

## Conventions

_To be documented as the codebase establishes patterns._ Capture here things an
assistant cannot infer from a single file, such as:

- Language(s), framework(s), and minimum runtime versions.
- Code style and formatting rules (and the tool that enforces them).
- Naming conventions, directory organization, and module boundaries.
- Testing approach (framework, where tests live, coverage expectations).
- Error handling, logging, and configuration patterns.

## Maintaining this file

Keep `CLAUDE.md` in sync with the codebase. Whenever you add a build system,
introduce a new top-level area, or establish a convention, reflect it here in the
same change so future assistants have accurate guidance.
