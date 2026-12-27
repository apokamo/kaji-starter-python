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
- Conventional Commits (feat/fix/docs/test/refactor/chore). Merge only with `--no-ff` (no squash)
- Do not hardcode secrets. Put them in `.env` (gitignored)
- Follow the [Development procedures](#development-procedures) below for conventions, tests, the commit gate, and
  worktrees

## Development procedures

The kaji skills find these four categories through `.claude/skills/_shared/project-procedures.md`; people follow the
same lines. When you change a gate, change these lines too.

- develop: before writing code, read [docs/reference/python-standards.md](docs/reference/python-standards.md) (the
  source of truth is docs + the ruff/mypy settings). Activate the environment with `source .venv/bin/activate`; it also
  puts the `kaji` that the skills call on `PATH`.
- test: `source .venv/bin/activate && pytest` (by size: `pytest -m small` / `pytest -m medium` / `pytest -m large`).
  Size definitions and strategy: [docs/dev/testing-convention.md](docs/dev/testing-convention.md). Checks for a kind of
  change: docs → `make verify-docs`, workflow YAML → `make validate-workflows`
- commit: before a commit that includes code changes, pass `source .venv/bin/activate && make check`. It may be skipped
  for commits that contain only markdown / design documents; run `make verify-docs` when they change `docs/`, README, or
  AGENTS.md. When the baseline artifact is `known_failures`, run `make lint format typecheck validate-workflows` and
  replace pytest with the comparison in
  [.kaji/docs/dev/baseline-check.md](.kaji/docs/dev/baseline-check.md#before-commit-and-in-later-reviews).
  Commit messages and merges: [docs/dev/git-workflow.md](docs/dev/git-workflow.md)
- worktree: no preparation is needed; `kaji issue start` links the `.venv` of the main checkout and the config overlay

## Routing (kind of work → entry point)

- Development work: skill lifecycle (/kaji-issue-create → … → /kaji-issue-close)
  → [docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md)
- Issue / PR operations: `uv run kaji issue` / `uv run kaji pr` (delegates to the `gh` CLI internally)
- Documentation index: [docs/README.md](docs/README.md). kaji's own rules that the skills read: `.kaji/docs/`

## Minimum kaji workflow assumptions

- kaji is installed per project. Run the CLI as `uv run kaji ...`
- Run a workflow: `uv run kaji run .kaji/wf/official/dev.yaml <issue-id>` (how to choose a workflow and a
  profile: [docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md))
- `.kaji/wf/official/`, the official skills in `.claude/skills/`, `.claude/agents/`, and `.kaji/docs/` are unmodified
  copies of the assets that kaji ships. Put project rules in this file and `docs/`, and your own workflows in
  `.kaji/wf/custom/`
- To use the interactive terminal runner, set `interactive_terminal_backend = "herdr"` and run inside a Herdr 0.8.2+
  pane (the tmux backend was removed in kaji v0.24.0. `headless` needs no terminal)
- Agents write Issue comments, Issue / PR bodies, design documents, and verdict text in the language set by
  `[output] language` in `.kaji/config.toml` (rules: [.claude/skills/_shared/output-language.md](.claude/skills/_shared/output-language.md))

## Development Skills

Skills live in `.claude/skills/` (non-Claude agents reference the same files through `.agents/skills/`).
They manage the lifecycle from `/kaji-issue-create` to `/kaji-issue-close` and the review convergence cycle after a PR is created.

The standalone skill `/kaji-series-create` generates a validated series YAML and a dry-run plan from an explicitly ordered
list of GitHub Issues, and stops before execution starts.

`/kaji-grill-me` (terminal only) and `/show-and-grill` (browser pages with figures and tables) are optional interviews
that a person starts explicitly before a workflow, for an Issue that may contain a one-way door. Pick one. After it pins the open decisions in the Issue body, go on to the normal review-ready.

The source of truth for the skill lifecycle (the phase → skill table) is
[docs/dev/kaji-workflow.md](docs/dev/kaji-workflow.md) § skill lifecycle.
It is not duplicated here, to avoid drift.
