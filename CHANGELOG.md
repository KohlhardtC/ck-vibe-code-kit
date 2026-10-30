# Changelog

Each version says what changed and why. Projects record the version they follow in their `AGENTS.md`.

## v0.2 (2026-10-30)

- Added `templates/AGENTS.template.md`, `templates/CLAUDE.template.md` and install steps in the README.
- Each project's `AGENTS.md` now carries a copy of the rules instead of a pointer to the kit. Why: a pointer only works if the agent can open the kit, and cloud sessions and other tools often can't see files outside the project.
- Templates are named `*.template.md` so tools don't load them as live instructions when working inside the kit.
- Added this changelog.

## v0.1 (2026-10-30)

- First version: the README, with the core rule, roles, process, rules, budgets and roadmap. Why: the balancing-robot firmware showed what building with an AI agent and no process produces.
