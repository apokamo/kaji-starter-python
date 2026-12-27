# kaji Workflow

workflow と profile の使い分け・公式資材の扱い・skill lifecycle。

## 初回セットアップ（template から作った直後に一度だけ）

1. `.kaji/config.toml` の `provider.github.repo` を自分の repo に書き換える。`AGENTS.md` の `<project-name>` を埋める。LICENSE は自分のプロジェクトのものに差し替えてよい（starter は 0BSD で帰属義務なし）。package を rename する場合はここで行う
2. `uv sync` → `make check` を実行（rename すると `uv.lock` が再生成される）
3. 上記をまとめて `git commit` して main へ反映する（`uv sync` の後に commit することで `uv.lock` 差分も含まれる。未 commit のまま workflow を回すと最初の feature PR に混入する）
4. `scripts/setup_labels.sh` で workflow が使う `type:*`、`epic`、`incident:*` ラベルを作成する（GitHub ラベルは template 複製されないため）
5. `uv run kaji doctor` で設定・ラベル・agent CLI を点検する（何も変更しない）

## workflow の使い分け

| workflow | 用途 |
|----------|------|
| `.kaji/wf/official/dev.yaml` | 開発作業の標準。Issue → 設計 → baseline → 実装 → レビュー → PR → close |
| `.kaji/wf/official/docs.yaml` | docs-only 変更。doc-update → doc-review → 最終チェック → PR → close |
| `.kaji/wf/official/incident.yaml` | 失敗の原因調査（任意）。`/kaji-incident-cycle` が起動する |

```bash
uv run kaji run .kaji/wf/official/dev.yaml <issue-id>
uv run kaji run .kaji/wf/official/dev.yaml <issue-id> --from <step>   # 途中 step から再開
```

PR 作成後の `review-poll` step は Codex の自動レビューを待つ。bot を導入していない repository では約 1 分で
`BACK_FALLBACK` になり、`/kaji-review` skill によるレビューへ進む。

## profile の使い分け

公式 workflow の step は `tier` だけを宣言し、agent / model / effort は `.kaji/config.toml` の `[profiles]` が決める。

| profile | 構成 |
|---------|------|
| `claude-only`（この repository の既定） | すべて Claude Code |
| `codex-only` | すべて Codex |
| `default` | Claude Code が作り、Codex が確かめる |
| `thorough` | すべて Claude Code。作る側の effort を上げた品質優先 |

```bash
uv run kaji run .kaji/wf/official/dev.yaml <issue-id> --profile thorough   # この run だけ
uv run kaji validate --show-resolved .kaji/wf/official/dev.yaml            # 各 step の対応を表示
```

自分だけの既定は `.kaji/config.local.toml` の `[execution] profile`、全員の既定は `.kaji/config.toml` の同じ key に書く。
Antigravity は `resume:` を持たないため、`resume:` を使う公式の dev / docs workflow では使えない。

## 公式資材と自分の資材

| 配置 | 所有者 |
|------|--------|
| `.kaji/wf/official/`、公式 skill（`.claude/skills/`）、`.claude/agents/`、`.kaji/docs/` | kaji。kaji の配布物の無改変コピー |
| `.kaji/wf/custom/`、自作 skill、`AGENTS.md`、`docs/`、`.kaji/config.toml` | この repository |

公式 skill は、この repository の規約・テスト・品質 gate を [AGENTS.md](../../AGENTS.md) の
Development procedures から読む。gate を変えるときは skill ではなく AGENTS.md の行を変える。

step の構成を変えたい場合は、公式 workflow を `.kaji/wf/custom/<category>/` へコピーし、`name:` を新しい filename stem に
合わせてから validate する。記法は [workflow-authoring.md](../../.kaji/docs/dev/workflow-authoring.md) を参照。

複数 Issue の直列実行計画は `/kaji-series-create` で `.kaji/series/<id>.yaml` を生成し、`uv run kaji run-series` で
実行する。skill は validate と dry-run まで行い、実行自体は開始しない。

## skill lifecycle

| フェーズ | skill |
|---------|--------|
| 起票 | `/kaji-issue-create` |
| 着手前の interview（任意・明示起動・どちらか一方） | `/kaji-grill-me`（terminal のみ） / `/show-and-grill`（質問ごとに図表のページを表示） |
| 着手前ゲート | `/kaji-issue-review-ready` → (`/kaji-issue-fix-ready`) |
| 着手 | `/kaji-issue-start` |
| 設計 | `/kaji-issue-design` → `/kaji-issue-review-design` → (`/kaji-issue-fix-design` → `/kaji-issue-verify-design`) |
| Baseline | `kaji-baseline-precheck`（設計レビュー後、agentless） |
| 実装 | `/kaji-issue-implement` → `/kaji-issue-review-code` → (`/kaji-issue-fix-code` → `/kaji-issue-verify-code`) |
| docs-only | `/kaji-i-doc-update` → `/kaji-i-doc-review` → (`/kaji-i-doc-fix` → `/kaji-i-doc-verify`) → `/kaji-i-doc-final-check` |
| PR 作成 | `/kaji-i-pr` |
| PR レビュー | `/kaji-review` → (`/kaji-pr-fix` → `/kaji-pr-verify`)、手動の再開は `/kaji-review-cycle` |
| 完了 | `/kaji-issue-close` |
| incident 調査（任意） | `/kaji-incident-cycle` |

完了条件と各 step の証跡の分担は
[workflow_completion_criteria.md](../../.kaji/docs/dev/workflow_completion_criteria.md)、baseline の判定は
[baseline-check.md](../../.kaji/docs/dev/baseline-check.md) を正本とする。

failure triage は既定で有効で、失敗分類・証跡コメント・incident 集約を package 側で行う。自動再開は
`execution.auto_recover = true` の明示 opt-in。

## AI 単独で達成不能な検証の扱い

admin 権限・外部 secret・専用環境が必要な検証は Issue の完了条件（merge 阻害条件）に
含めない。AI フェーズでは静的検証（schema validation / lint / diff レビュー）で代替し、
手順を docs に残して user 側の運用タスクとして位置付ける。
