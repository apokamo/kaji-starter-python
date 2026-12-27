# Documentation Index

この repository の開発規約・運用ドキュメントの索引。
agent 向けの最小ルールは [AGENTS.md](../AGENTS.md) にあり、詳細は本索引から辿る。

## dev — 開発の進め方

| ドキュメント | 内容 |
|-------------|------|
| [change-types-and-gates.md](dev/change-types-and-gates.md) | 変更種別ごとの required gate（`make check` / `make verify-docs` 等） |
| [testing-convention.md](dev/testing-convention.md) | Small / Medium / Large テスト規約と恒久テスト追加の判断基準 |
| [git-workflow.md](dev/git-workflow.md) | branch / commit / merge 運用 |
| [kaji-workflow.md](dev/kaji-workflow.md) | workflow と profile の使い分け・skill lifecycle・公式資材の扱い |

## kaji の規約（`.kaji/docs/`、kaji の配布物の無改変コピー）

| ドキュメント | 内容 |
|-------------|------|
| [baseline-check.md](../.kaji/docs/dev/baseline-check.md) | 変更前 pytest artifact・停止基準・regression 比較 |
| [workflow_completion_criteria.md](../.kaji/docs/dev/workflow_completion_criteria.md) | 完了条件・事後確認・各 step の証跡責務 |
| [shared_skill_rules.md](../.kaji/docs/dev/shared_skill_rules.md) | skill 間の責務境界と verdict 出力規約 |
| [documentation_update_criteria.md](../.kaji/docs/dev/documentation_update_criteria.md) | docs 更新要否の判断基準 |
| [workflow_overview.md](../.kaji/docs/dev/workflow_overview.md) / [docs_maintenance_workflow.md](../.kaji/docs/dev/docs_maintenance_workflow.md) | dev / docs workflow の流れ |
| [workflow-authoring.md](../.kaji/docs/dev/workflow-authoring.md) / [skill-authoring.md](../.kaji/docs/dev/skill-authoring.md) | workflow YAML / skill の書き方 |

## reference — 設定・規約の正本

| ドキュメント | 内容 |
|-------------|------|
| [configuration.md](reference/configuration.md) | `.kaji/config.toml` と `.env` の責務（[English](reference/configuration.en.md)） |
| [python-standards.md](reference/python-standards.md) | Python コーディング規約（style / naming / typing / error handling / logging）（[English](reference/python-standards.en.md)） |

## 外部ドキュメント

- kaji 本体（CLI 仕様・workflow 記法の正本）: <https://github.com/apokamo/kaji>
- starter の利用ガイド（セットアップ・カスタマイズ）:
  <https://github.com/apokamo/kaji/blob/main/docs/guides/python-starter.md>
  （[日本語](https://github.com/apokamo/kaji/blob/main/docs/guides/python-starter.ja.md)）
