# kaji-starter-python

Language: English | [Japanese](README.ja.md)

A Python starter repository that is ready to run [kaji](https://github.com/apokamo/kaji)'s
issue-driven development workflow (design → implement → review → PR) from the start.

- Python project skeleton (`src/` layout / `uv` / `ruff` / `mypy` / `pytest` / `Makefile`)
- kaji preinstalled (as a dev dependency; run it with `uv run kaji`)
- kaji's official workflows (`.kaji/wf/official/`: dev / docs / incident) and skills (`.claude/skills/`; non-Claude
  agents reference them via `.agents/skills/`), unmodified, plus `/kaji-series-create` for validated sequential Issue plans
- Profiles that choose the agent and model of each step (default: `claude-only`)

Supported environments: Linux / macOS / WSL2 (native Windows is not supported — use WSL2).

## Quickstart

Prerequisites: [uv](https://docs.astral.sh/uv/) / [gh](https://cli.github.com/) /
[jq](https://jqlang.org/) (the workflow skills call it from shell steps; check with `jq --version`) /
an agent CLI (the default is [Claude Code](https://claude.com/claude-code)). To use another setup, choose a profile
of `.kaji/config.toml`: `codex-only`, `default` (Claude Code creates, Codex reviews), or `thorough` (Claude Code with
higher effort). Pass it once with `kaji run --profile <name>`, or set `[execution] profile` in `.kaji/config.toml`
(everyone) or `.kaji/config.local.toml` (only you).

The default `headless` runner needs no terminal. To use the interactive terminal runner
(`execution.agent_runner = "interactive_terminal"`), set `interactive_terminal_backend = "herdr"` and
run kaji inside a Herdr 0.8.2+ pane (tmux is not needed). Herdr is the default and only backend: the
tmux backend was removed in kaji v0.24.0, and `interactive_terminal_backend = "tmux"` fails config
loading even for headless runs. With the interactive terminal runner, agent steps publish their verdict with
`kaji verdict publish` from the first `kaji` on the PATH of the agent's shell, which can load your shell profile.
If you also have a global `kaji` (for example from `uv tool install kaji`), keep it at the same or a newer
version than the kaji pinned in `pyproject.toml`; an older one fails with `invalid choice: 'verdict'`.
`which -a kaji` lists the `kaji` executables on your PATH.

Agent instructions live only in `AGENTS.md` (there is no `CLAUDE.md`). Claude Code reads `AGENTS.md` from v2.1.277
(v2.1.281 for some sessions, such as Amazon Bedrock or with telemetry disabled). With the default Project instructions
setting in `/config` (`claude-md-or-agents-md`), it does not read `AGENTS.md` when a `CLAUDE.md` (including
`CLAUDE.local.md` and `.claude/CLAUDE.md`) exists in the working folder or a folder above it; remove that file or choose
`claude-md-and-agents-md`. See kaji's [README § Prerequisites](https://github.com/apokamo/kaji#prerequisites).

Agents write Issue comments, Issue / PR bodies, design documents, and verdict text in English by default. To use
another language, set `[output] language` in `.kaji/config.toml` (for example `language = "ja"`). Reports that kaji
writes itself are always in English.

```bash
# 1. On GitHub, click "Use this template" to create your own repository, then clone it

# 2. Edit the setup values
#    - .kaji/config.toml: set [provider.github] repo = "<owner>/<repo>" to your repo
#    - AGENTS.md: fill in the <project-name> placeholder
#    - LICENSE: replace it with your project's license if you like — the starter is 0BSD,
#      so there is no attribution obligation
#    - (optional) rename the project: pyproject.toml `name`, src/starter_app/, tests

# 3. Set up and run the quality gate (this regenerates uv.lock if you renamed the package)
uv sync
source .venv/bin/activate && make check   # passes right after creation

# 4. Initial setup commit (land it on main BEFORE running any workflow)
git add -A && git commit -m "chore: initial setup"
#    ^ Commit after `uv sync` so uv.lock is included. If left uncommitted, these setup
#      changes leak into your first feature PR.

# 5. Disable "Auto-close issues with merged linked pull requests"
#    in GitHub Settings > General > Features > Issues. The workflow links PRs to
#    Issues but closes Issues explicitly in its final step.

# 6. GitHub auth and label creation
gh auth status
scripts/setup_labels.sh                    # create type:*, epic, and incident labels (first time only)

# 7. Run the first workflow
uv run kaji issue create --title "..." --body-file issue.md --label type:feature
uv run kaji run .kaji/wf/official/dev.yaml <issue-id>
```

`uv run kaji doctor` checks the setup without changing anything. After the PR is created, the workflow waits up to about
a minute for a Codex auto-review (`chatgpt-codex-connector[bot]`); without that bot it continues with the bundled
`/kaji-review` skill.

GitHub labels (`type:*`, `epic`, and `incident:*`) are not copied by "Use this template", so create them once with
`scripts/setup_labels.sh` (the workflow's issue creation depends on these labels).

## Documentation

- Setup details, development flow, and customization:
  [Python Starter Guide](https://github.com/apokamo/kaji/blob/main/docs/guides/python-starter.md)
- Development conventions for this repository: [docs/README.md](docs/README.md)
- Agent instructions: [AGENTS.md](AGENTS.md)
