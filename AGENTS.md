# AGENTS.md

## Project

<project-name> — a Python application/library (created from the kaji-starter-python template).
Issue-driven development workflow with [kaji](https://github.com/apokamo/kaji) / TDD-first / Docs-as-Code.

This file is the **source of truth** for the instructions given to agents working in this repository.
Explanations for outside readers belong in README.md.

## Always-Apply Rules (apply in every turn, including turns outside a skill)

- Code changes (`src/` / `tests/` / `Makefile` / `pyproject.toml` and so on) go through a
  feature branch (worktree) → `--no-ff` merge. Committing directly to main is forbidden
  (exceptions: docs / minor settings → [docs/dev/git-workflow.md](docs/dev/git-workflow.md))
- Before a commit that includes code changes, always pass `source .venv/bin/activate && make check`
  (may be skipped for docs-only commits)
- Conventional Commits (feat/fix/docs/test/refactor/chore). Merge only with `--no-ff` (no squash)
- Do not hardcode secrets. Put them in `.env` (gitignored)
- Before writing code, load the conventions in [docs/reference/python-standards.md](docs/reference/python-standards.md)
  (the source of truth for conventions is docs + the ruff/mypy settings. `make check` is the backstop)

## Routing (kind of work → entry point)

- Development work: skill lifecycle (/issue-create → … → /issue-close)
  → [docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md)
- Issue / PR operations: `uv run kaji issue` / `uv run kaji pr` (delegates to the `gh` CLI internally)
- Documentation index: [docs/README.md](docs/README.md)

## Minimum kaji workflow assumptions

- kaji is installed per project. Run the CLI as `uv run kaji ...`
- Run a workflow: `uv run kaji run .kaji/wf/official/dev.yaml <issue-id>` (how to choose among the 3 workflows:
  [docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md))
- To use the interactive terminal runner, set `interactive_terminal_backend = "herdr"` and run inside a Herdr 0.8.2+
  pane (the tmux backend was removed in kaji v0.24.0. `headless` needs no terminal)
- Agents write Issue comments, Issue / PR bodies, design documents, and verdict text in the language set by
  `[output] language` in `.kaji/config.toml` (rules: [.claude/skills/_shared/output-language.md](.claude/skills/_shared/output-language.md))

## Development Skills

Skills live in `.claude/skills/` (non-Claude agents reference the same files through `.agents/skills/`).
They manage the lifecycle from `/issue-create` to `/issue-close` and the review convergence cycle after a PR is created.

The standalone skill `/series-create` generates a validated series YAML and a dry-run plan from an explicitly ordered
list of GitHub Issues, and stops before execution starts.

`/grill-me` is an optional interview that a person starts explicitly before a workflow, for an Issue that may contain a
one-way door. After it pins the open decisions in the Issue body, go on to the normal review-ready.

The source of truth for the skill lifecycle (the phase → skill table) is
[docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md) § skill lifecycle.
It is not duplicated here, to avoid drift.
