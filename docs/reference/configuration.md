# Configuration

> English: [configuration.en.md](configuration.en.md)

`.kaji/config.toml` と `.env` の責務分担。

## `.kaji/config.toml`（tracked）

kaji の repository 共通設定。設定仕様の正本は kaji 本体の
[configuration.md](https://github.com/apokamo/kaji/blob/main/docs/reference/configuration.md)。

| key | 本 repository の値 | 備考 |
|-----|-------------------|------|
| `paths.artifacts_dir` | `.kaji-artifacts` | 実行ログ・run 記録の出力先（gitignored。§ 実行ログの出力先） |
| `paths.skill_dir` | `.claude/skills` | skill 正本の置き場 |
| `paths.design_dir` | 未指定（`draft/design`） | 設計書の置き場（repository 相対 path）。変更する場合は `.kaji/config.toml` のコメント例を有効化する |
| `output.language` | `en` | agent が書く Issue コメント・Issue / PR 本文・設計書・verdict の文章の言語（BCP 47 形式の tag。例: `ja`）。kaji 自身が書く報告は常に英語。手動起動の skill は `uv run kaji config output-language` で実効値を得る。`.kaji/config.local.toml` では上書きできない |
| `execution.default_timeout` | `2400` | step あたりの timeout 秒 |
| `execution.profile` | `claude-only` | workflow の step の `tier` を agent / model / effort に対応づける profile。`kaji run --profile` と `.kaji/config.local.toml` で上書きできる（`make validate-workflows` は全 profile を検査する） |
| `profiles.<name>.tiers` | `default` / `claude-only` / `codex-only` / `thorough` | tier ごとの agent / model / effort。`.kaji/config.toml` にだけ書ける |
| `execution.agent_runner` | `headless` | `interactive_terminal` に変えると terminal pane で agent が動く（`herdr` backend は Herdr 0.8.2+ の pane 内で実行。`headless` は terminal 不要） |
| `execution.interactive_terminal_backend` | 未指定（`herdr`） | `agent_runner = "interactive_terminal"` のときの backend。値は `herdr` のみ（既定。Herdr 0.8.2+ の pane 内でのみ起動可。tmux は不要）。**tmux backend は kaji v0.24.0 で廃止**され、`.kaji/config.toml` / `.kaji/config.local.toml` のどちらかに `"tmux"` があると headless 実行でも設定読込エラーになる。両方から削除するか `herdr` に変える。詳細は kaji 本体の [Migrating from tmux](https://github.com/apokamo/kaji/blob/main/docs/cli-guides/interactive-terminal-runner.md#migrating-from-tmux) を参照 |
| `execution.failure_triage` | `true`（既定） | ERROR / 対象 ABORT を分類し、証跡コメント・artifact・incident 集約を行う |
| `execution.auto_recover` | `false`（既定） | recovery chain ごと1回の自動再開を許可する opt-in |
| `incident.kind_label` / `initial_status_label` / `transient_label` | `incident` / `incident:investigating` / `incident:cause:transient` | triage が起票する incident Issue のラベル名。kaji v0.21.0 の既定名は `kaji:incident` 系に変わったため、`scripts/setup_labels.sh` が作る旧名を明示している |
| `provider.type` | `github` | repository 既定の provider。kaji は `github` のみをサポートする（`local` は kaji v0.23.0 で削除され、指定すると設定エラー） |
| `provider.github.repo` | `<owner>/<repo>` | **template 利用時に必ず書き換え、workflow を回す前に commit する**（未 commit のまま実行すると設定変更が最初の feature PR に混入する） |
| `provider.github.default_branch` | `main` | |
| `provider.github.git_remote` | `origin` | skill 内 git push / fetch の対象 remote。`default_branch` と組み合わせた `<git_remote>/<default_branch>`（`git fetch` 後）が、`kaji-issue-start` の worktree の基点、レビュー系 skill の差分範囲の基点、baseline check の実装 commit 判定の基点になる |

## 実行ログの出力先

`kaji run` の実行記録は **`.kaji-artifacts/<issue>/`（gitignored）** に構造化して出力される。
出力先は `paths.artifacts_dir` で定義する（既定 `.kaji-artifacts`）。

| パス | 内容 |
|------|------|
| `runs/<timestamp>/run.log` | その run の完全なログ |
| `runs/<timestamp>/steps/<step>/attempt-NNN/console.log` / `stdout.log` | step ごとの agent 出力 |
| `runs/<timestamp>/steps/<step>/attempt-NNN/verdict.yaml` | step の verdict |
| `progress.md` / `session-state.json` | 進捗・再開用 state |

- `kaji run` は進捗を **stdout にも** 流す。`.kaji-artifacts/` に完全なログが残るため、
  通常はリダイレクト不要
- stdout を別途ファイルに残したい場合は、**repository 直下に置かない**。repo 直下の未追跡
  ファイルは `kaji-issue-close` の安全ガードが検知して merge を中断する。scratch 用の `tmp/`
  （gitignored）か repository 外に出力する。念のため `.gitignore` は `*.log` も無視する

failure triage は既定で有効だが、自動再開は無効。`scripts/setup_labels.sh` は triage が GitHub Issue を集約できるよう `incident` ラベル群も作成する。詳細は kaji 本体の [Failure Triage / Recovery guide](https://github.com/apokamo/kaji/blob/main/docs/cli-guides/failure-recovery.md) を参照。

## `.kaji/config.local.toml`（gitignored）

per-user な overlay。マシン固有の値が必要なときに手書きで作成し、`[execution]` / `[provider]` の
値だけを key 単位で上書きする。`[paths]` / `[incident]` は overlay の対象外（tracked の
`.kaji/config.toml` のみ読む）。commit 禁止。`git worktree add` では worktree に転写されないため、
`kaji-issue-start` が main 側の overlay を worktree へ symlink する。

## `.env` / `.env.example`

- アプリケーションが使う secret・環境変数は `.env`（gitignored）に置く
- 雛形は `.env.example`（tracked）に置き、実際の値は書かない
- secret をコード・設定ファイルにハードコードしない

## `.kaji/` 配下の tracked / ignored

| パス | 扱い | 理由 |
|------|------|------|
| `.kaji/config.toml` / `.kaji/wf/` | tracked | repository 共通設定・workflow 定義 |
| `.kaji-artifacts/` | ignored | 実行ログ（肥大化する） |
| `.kaji/config.local.toml` | ignored | per-user overlay |
