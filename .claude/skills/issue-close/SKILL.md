---
description: イシュー完了時に使用。PRマージ・worktree削除・ブランチ安全削除・Issue の一時作業ディレクトリ削除を一括実行
name: issue-close
---

# Issue Close

イシュー対応完了後のクリーンアップを実行します。
PR マージ、worktree 削除、ブランチ削除、Issue クローズ、Issue の一時作業ディレクトリ削除を一括実行します。

## いつ使うか

| タイミング | このスキルを使用 |
|-----------|-----------------|
| PRが承認済みでマージ可能（承認の正本は下表） | ✅ 使用 |
| PRレビュー待ち | ❌ 待機 |
| 作業途中 | ❌ 不要 |

承認の正本は起動経路で決まる。

| 起動経路 | 承認の正本 | close 側の確認 |
|---------|-----------|---------------|
| ハーネス経由 | workflow の遷移（`review` / `pr-verify` の PASS） | 再判定しない |
| 手動起動（`[verdict_path]` なし） | 起動した人間 | 再判定しない |

self-PR では GitHub が自分の PR への承認レビューを受け付けないため、`reviewDecision` が空・`reviews` が 0 件に
なるのは正常であり、未承認を意味しない。

**ワークフロー内の位置**: implement → review-code → i-dev-final-check → i-pr → **close**

## 入力

### ハーネス経由（コンテキスト変数）

**常に注入される変数:**

| 変数 | 型 | 説明 |
|------|-----|------|
| `issue_id` | str | 正規化済み Issue ID（GitHub 数値） |
| `issue_ref` | str | 人間可読の Issue 参照（GitHub では `#<issue_id>`） |
| `step_id` | str | 現在のステップ ID |

**provider 解決時に追加で注入される変数:**

| 変数 | 型 | 説明 |
|------|-----|------|
| `provider_type` | str | `github`（現行唯一の provider） |
| `default_branch` | str | ベースブランチ名（`main` 等）。branch 削除判定と `git pull` の引数に使用 |
| `branch_name` | str | フィーチャーブランチ名（`feat/<id>` 等） |
| `worktree_dir` | str | worktree 絶対パス |

### 手動実行（スラッシュコマンド）

```
$ARGUMENTS = <issue_id>
```

### 解決ルール

コンテキスト変数 `issue_id` が存在すればそちらを使用。
なければ `$ARGUMENTS` の第1引数を `issue_id` として使用。

`issue_ref` はハーネス経由ではプロンプトに自動注入される（`prompt.py` 側で provider 別に整形）。手動実行時は `issue_id` から `#<issue_id>` を導出する。

## 前提条件

- `/i-pr` でPRが作成済みであること
- Merge commit方式を使用（ブランチ履歴を保持）

## 実行手順

Step 1〜6 を順に実行する（`uv run kaji pr merge` / worktree 削除 / branch 削除 /
`git pull` / `uv run kaji issue close` / `tmp/kaji/[issue_id]/` 削除 / 報告）。

## 共通: ワークフロー完了後の確認項目の移管

親 Issue を close する直前に、provider に関係なく本手順を実行する。
正本は
[`docs/dev/workflow_completion_criteria.md`](../../../docs/dev/workflow_completion_criteria.md)
§ follow-up Issue への移管、確認できる時期の書式の正本は同ファイル § 確認できる時期の書き方、
本文 template は [`templates/follow-up-issue.md`](templates/follow-up-issue.md) とする。

### 1. 未完了項目の抽出

親本文の `## 完了条件` 内にある末尾サブセクション
`### ワークフロー完了後の確認項目` だけを対象にし、次の `## ` 見出しまたは本文末尾までから
`- [ ]` の項目を抽出する。

同サブセクション内の小見出し `#### 確認できる時期` から次の見出し（または本文末尾）までの行は
確認項目の抽出対象から除く。同ブロックの `- ` で始まる行を `TIMING_LINES` として取り出し、
§ 3 の `[check_timing]` に使う。

| 状態 | 処理 |
|------|------|
| セクションなし | follow-up なしで close 手順を続行 |
| `- なし`、または未チェック項目 0 件 | follow-up なしで close 手順を続行 |
| 未チェック項目 1 件以上 | 以降の検索・作成・マーカー追記を実行 |
| 見出し重複（`#### 確認できる時期` の重複を含む）、チェックリストとして解釈不能 | 項目喪失を避けるため `ABORT` |

`i-dev-final-check` / `i-doc-final-check` が同サブセクションを更新対象外としているため、
ここに残る `[ ]` は未完了のまま follow-up へ移す。`[x]` は移さない。

未チェック項目が 1 件以上ある場合は、§ 2 の検索より前に
[`_shared/skill-tmp-resolve.md`](../_shared/skill-tmp-resolve.md) で一時ファイルの置き場
`[skill_tmp_dir]` を 1 回だけ解決し、§ 2〜§ 4 の一時ファイルはすべてその配下に置く。
解決に失敗した場合（終了コードが非 0、または出力が空）は `ABORT` とし、親 Issue の close を実行しない。

### 2. 親マーカーと既存 Issue の確認

follow-up のタイトルは次の完全一致形式に固定する。

```text
[follow-up] [parent_title] ([issue_ref])
```

まず親本文に次のマーカーがあるか確認する。

```text
<!-- kaji-follow-up-issue: [follow_up_issue_id] -->
```

follow-up の Issue ID は Bash 呼び出しをまたいで使う。Bash tool は呼び出しごとに別の shell
プロセスで実行するため、前の呼び出しで設定したシェル変数（`FOLLOW_UP_ID` 等）は次の呼び出しに残らない。
ID を得たら文脈変数 `follow_up_issue_id` に記録し、後続ブロック冒頭の `[follow_up_issue_id]` を
その実値に置き換えて実行する。各ブロックは ID が空・非数値（placeholder 未置換を含む）なら
副作用の前に `ABORT` する。

- マーカーが 1 件ある場合: 値を文脈変数 `follow_up_issue_id` に記録して `uv run kaji issue view` で確認し、
  次の 3 点をすべて満たすときだけ再利用する
  1. `state` が `open` である
  2. title が完全一致形式である
  3. 本文に `<!-- kaji-follow-up-parent: [issue_ref] -->` が 1 件ある
- マーカーが複数、値が空、参照先が存在しない場合: `ABORT`
- マーカーの参照先が close 済みの場合: `ABORT`。未チェック項目が親に残っているのに
  追跡先が閉じている状態であり、close 済み follow-up を再利用すると追跡が失われる。
  同名タイトルの open Issue 検索へフォールバックしてもマーカーとの不整合が残るため、
  自動復旧はしない。人間が (a) 完了済みの項目を親本文で `[x]` に更新する、
  (b) follow-up Issue を reopen する、(c) 親のマーカー行を削除して再作成させる、
  のいずれかを選んだうえで再実行する
- マーカーがない場合: open Issue を完全一致タイトルで検索する

```bash
FOLLOW_UP_ID='[follow_up_issue_id]'
case $FOLLOW_UP_ID in
  '' | *[!0123456789]*)
    echo "ABORT: follow-up Issue ID is empty or not numeric: [$FOLLOW_UP_ID]"
    exit 1
    ;;
esac
FOLLOW_UP_STATE=$(uv run kaji issue view "$FOLLOW_UP_ID" --json state -q '.state')
# 大文字小文字の揺れに依存しないよう小文字化して比較する
case "$(printf '%s' "$FOLLOW_UP_STATE" | tr '[:upper:]' '[:lower:]')" in
  open) : ;;
  *)
    echo "ABORT: marked follow-up Issue $FOLLOW_UP_ID is not open (state=$FOLLOW_UP_STATE)"
    exit 1
    ;;
esac
```

```bash
PARENT_TITLE=$(uv run kaji issue view [issue_id] --json title -q '.title')
FOLLOW_UP_TITLE="[follow-up] $PARENT_TITLE ([issue_ref])"
uv run kaji issue list --state open --limit 1000 --json number,title > "[skill_tmp_dir]/kaji-open-issues.json"
jq -r --arg title "$FOLLOW_UP_TITLE" \
  '.[] | select(.title == $title) | .number' \
  "[skill_tmp_dir]/kaji-open-issues.json" > "[skill_tmp_dir]/kaji-follow-up-candidates.txt"
```

| 完全一致件数 | 処理 |
|-------------|------|
| 0 | 新規作成 |
| 1 | 候補の `.number` を文脈変数 `follow_up_issue_id` に記録し、既存 open Issue を再利用 |
| 2 以上 | 対象を一意に決められないため `ABORT` |

作成後にマーカー追記だけが失敗した場合も、再実行時は完全一致検索で作成済み Issue を
再利用する。これにより重複起票を防ぐ。

### 3. follow-up Issue の作成

完全一致候補がない場合だけ、`templates/follow-up-issue.md` を読み、以下を実値へ置換して
`[skill_tmp_dir]/kaji-follow-up-body.md` を作る。テンプレートはファイル全体がそのまま follow-up 本文であり
（1 行目は `<!-- kaji-follow-up-parent: [parent_issue_ref] -->`）、placeholder 以外の置換・追記・削除をしない。
見出しや説明文、コードフェンスを本文に加えない。

- `[parent_issue_ref]` / `[parent_issue_title]`
- `[unchecked_items]`: 抽出した未チェック項目だけ
- `[check_timing]`: § 1 の `TIMING_LINES` から次の表で決める
- `[reference_docs]`: 親本文の `docs/...` 参照。なければ正本
  `docs/dev/workflow_completion_criteria.md`

`[check_timing]` の決め方（書式は
[`workflow_completion_criteria.md`](../../../docs/dev/workflow_completion_criteria.md)
§ 確認できる時期の書き方 の表を正本とし、ここに表を複製しない）:

| `TIMING_LINES` の状態 | `[check_timing]` |
|-----------------------|------------------|
| 全行が正本の書き方に合う | 各行をそのまま（行末の注記ごと）転記 |
| 一部の行が正本の書き方に合わない | 合う行はそのまま、合わない行は `- その他: 親の記載「<元の行の本文>」は標準の書き方ではない` に置き換えて転記 |
| `#### 確認できる時期` がない、または `- ` 行が 0 行 | `- その他: 親 Issue [issue_ref] に確認できる時期の記載がない。未完了の確認項目から判断する` |

- 「正本の書き方に合う」とは、正本表の書き方のパラメータ部分（`YYYY-MM-DD` / `#<n>` / `vX.Y.Z` /
  `<自由記述>`）を値に置き換えた形と一致することをいう。行末の全角括弧注記はあってもなくてもよい
- `- 即時` を既定値にしない。親に記載がないことは待つ条件がないことを意味せず、`即時` にすると
  release 待ちの項目が見回りで時期が来たと誤判定される。`その他:` なら人の判断に倒れる
- 親の記載から AI が時期を推測して `release:` / `close:` / `日付:` などの機械判定できる行を新たに作らない。
  推測を書く場合は `その他:` の自由記述にする
- 既存 follow-up を再利用する場合（§ 2）は本文を変更せず、時期の追記もしない

§ 2 のシェル変数はこのブロックに残らないため、タイトルはブロック内で組み立て直す。
作成後に出力される `follow_up_issue_id=<ID>` の値を文脈変数 `follow_up_issue_id` に記録し、§ 4 で使う。

```bash
PARENT_TITLE=$(uv run kaji issue view [issue_id] --json title -q '.title')
[ -n "$PARENT_TITLE" ] || {
  echo "ABORT: parent Issue title is empty"
  exit 1
}
FOLLOW_UP_TITLE="[follow-up] $PARENT_TITLE ([issue_ref])"
CREATE_OUTPUT=$(uv run kaji issue create \
  --title "$FOLLOW_UP_TITLE" \
  --body-file "[skill_tmp_dir]/kaji-follow-up-body.md") || {
    echo "ABORT: follow-up Issue creation failed"
    exit 1
  }
CREATE_OUTPUT=$(printf '%s' "$CREATE_OUTPUT" | tr -d '[:space:]')
FOLLOW_UP_ID=${CREATE_OUTPUT##*/}
case $FOLLOW_UP_ID in
  '' | *[!0123456789]*)
    # 作成済みの Issue は再実行時に § 2 の完全一致検索で再利用される
    echo "ABORT: cannot parse follow-up Issue ID from create output: [$CREATE_OUTPUT]"
    exit 1
    ;;
esac
echo "follow_up_issue_id=$FOLLOW_UP_ID"

# github provider では --commit は無視される（CLI 互換のため付与を維持）。
uv run kaji issue edit "$FOLLOW_UP_ID" --commit \
  --body-file "[skill_tmp_dir]/kaji-follow-up-body.md" || {
    echo "ABORT: follow-up Issue persistence failed"
    exit 1
  }
```

### 3.5. follow-up Issue の `state:needs-maintainer`（`[watch]` 宣言 repo のみ）

§ 2 / § 3 で follow-up Issue ID を得た直後（作成・再利用のどちらでも）に、決定的な script で
ラベルを付ける。`[watch]` を宣言していない repo では script が `watch labels: skipped (no [watch])`
を出して exit 0 で何もしない（skill は TOML を読まない。正本: kaji 本体の [`docs/cli-guides/watch.md`](https://github.com/apokamo/kaji/blob/main/docs/cli-guides/watch.md)）。

```bash
uv run python -m kaji_harness.scripts.watch_labels mark-follow-up '[follow_up_issue_id]' || {
  echo "ABORT: watch_labels mark-follow-up failed; parent Issue remains open"
  exit 1
}
```

exit 2（契約ラベルの不足）/ 3（GitHub の書き込み失敗）のときは `ABORT` とし、親 Issue の close を実行しない。

### 4. 親本文へのマーカー追記

親本文に有効なマーカーがなかった場合だけ、新規作成・既存検索で得た Issue ID の
マーカーを親本文末尾へ 1 件追記する。Step 2 で有効なマーカーを確認済みの場合は追記を
スキップし、既存の 1 件を維持する。

ブロック冒頭の `[follow_up_issue_id]` は § 2 / § 3 で記録した文脈変数の実値に置き換える
（前の Bash 呼び出しの `FOLLOW_UP_ID` は残っていない）。

```bash
FOLLOW_UP_ID='[follow_up_issue_id]'
case $FOLLOW_UP_ID in
  '' | *[!0123456789]*)
    echo "ABORT: follow-up Issue ID is empty or not numeric: [$FOLLOW_UP_ID]; parent Issue remains open"
    exit 1
    ;;
esac
FOLLOW_UP_MARKER="<!-- kaji-follow-up-issue: $FOLLOW_UP_ID -->"

CURRENT_BODY=$(uv run kaji issue view [issue_id] --json body -q '.body') || {
  echo "ABORT: parent Issue body fetch failed; parent Issue remains open"
  exit 1
}
{
  printf '%s\n\n' "$CURRENT_BODY"
  printf '%s\n' "$FOLLOW_UP_MARKER"
} > "[skill_tmp_dir]/kaji-parent-body-with-follow-up.md"

uv run kaji issue edit [issue_id] --commit \
  --body-file "[skill_tmp_dir]/kaji-parent-body-with-follow-up.md" || {
    echo "ABORT: parent follow-up marker update failed; parent Issue remains open"
    exit 1
  }

# 追記後確認: マーカーは全体で 1 件、かつ有効な ID を持つ同じマーカーであること
UPDATED_BODY=$(uv run kaji issue view [issue_id] --json body -q '.body') || {
  echo "ABORT: parent Issue body re-fetch failed; parent Issue remains open"
  exit 1
}
MARKER_COUNT=$(printf '%s\n' "$UPDATED_BODY" | grep -cF '<!-- kaji-follow-up-issue:' || true)
MATCH_COUNT=$(printf '%s\n' "$UPDATED_BODY" | grep -cxF "$FOLLOW_UP_MARKER" || true)
if [ "$MARKER_COUNT" != 1 ] || [ "$MATCH_COUNT" != 1 ]; then
  echo "ABORT: parent follow-up marker check failed (markers=$MARKER_COUNT, matched=$MATCH_COUNT); parent Issue remains open"
  exit 1
fi
```

ID の検証、作成・再利用、マーカー追記、追記後確認（有効な ID を持つ同じマーカーが 1 件だけ
存在すること）のいずれかが失敗した場合は `ABORT` とし、親 Issue の close を実行しない。

> **結果を記録**: `follow_up_result` = 「対象なし」/「作成: [follow_up_issue_id]」/
> 「既存再利用: [follow_up_issue_id]」。完了報告に含める。

### provider=github の場合

### Step 1: Worktree情報の取得

Issue本文からWorktree情報を取得します:

```bash
uv run kaji issue view [issue_id] --json body -q '.body'
```

以下の情報を抽出:
- `> **Worktree**: \`../kaji-[prefix]-[issue_id]\`` → worktree パス
- `> **Branch**: \`[prefix]/[issue_id]\`` → ブランチ名

### Step 2: メインリポジトリのパスを特定

`git worktree list` の最初の行が常に main worktree（bare repository のルート）を示す:

```bash
MAIN_REPO=$(git worktree list | head -1 | cut -d' ' -f1)
```

> **注意**: `git rev-parse --show-toplevel` は現在の worktree のルートを返すため、
> worktree 内から実行すると main repo を取得できない。必ず `git worktree list` を使うこと。

worktree 内にいる場合は main repo に移動:

```bash
cd "$MAIN_REPO"
```

### Step 3: PRのマージ

```bash
uv run kaji pr merge [branch_name]
```

マージコミットを作成してブランチ履歴を保持する。ブランチ削除は worktree 削除後に Step 4.5 で行う。

> **結果を記録**: `pr_merge_result` = 「マージ済み」。この値は Step 6 で使用する。

### Step 4: worktree削除

```bash
git worktree remove "$MAIN_REPO/../kaji-[prefix]-[issue_id]"
```

> `$MAIN_REPO` は Step 2 で取得済み。

> **結果を記録**: `worktree_result` = 「削除済み」。この値は Step 6 で使用する。

### Step 4.5: ブランチ削除

worktree 削除後にローカル・リモートブランチを削除する。
`git fetch [git_remote]` で `[git_remote]/[default_branch]` を最新化してから、`merge-base --is-ancestor` でマージ済み判定を行い、安全に削除する。
ローカル削除とリモート削除は独立して実行し、片方の失敗がもう片方をブロックしない。
ブランチが既に存在しない場合はスキップする。

```bash
# 1. fetch して [git_remote]/[default_branch] を更新
git fetch [git_remote]

# 2. ローカルブランチ削除: 存在確認 → マージ済み判定 → 安全な -D
if git show-ref --verify --quiet refs/heads/[branch_name]; then
    if git merge-base --is-ancestor [branch_name] [git_remote]/[default_branch]; then
        git branch -D [branch_name]
    else
        echo "WARNING: branch not merged into [git_remote]/[default_branch], skipping local delete"
    fi
fi

# 3. リモートブランチ削除（ローカル削除の成否に依存しない）
git ls-remote --exit-code --heads [git_remote] [branch_name] >/dev/null 2>&1
LS_EXIT=$?
if [ "$LS_EXIT" -eq 0 ]; then
    if ! git push [git_remote] --delete [branch_name]; then
        echo "ERROR: git push [git_remote] --delete failed"
        exit 1
    fi
elif [ "$LS_EXIT" -eq 2 ]; then
    echo "INFO: remote branch already deleted"
else
    echo "ERROR: git ls-remote failed (exit $LS_EXIT)"
    exit 1
fi

# 4. stale remote-tracking ref を掃除
git fetch --prune [git_remote]
```

> **結果を記録**:
> - `local_branch_result` = 「削除済み」/「未存在を確認」/「未マージのためスキップ」
> - `remote_branch_result` = 「削除済み」/「未存在を確認」/「削除失敗（要手動対応）」
>
> これらの値は Step 6 で使用する。

### Step 5: mainを最新化

```bash
git pull [git_remote] [default_branch]
```

> **結果を記録**: `pull_result` = 「最新化済み」。この値は Step 6 で使用する。

### Step 5.4: ワークフロー完了後の確認項目を移管

「共通: ワークフロー完了後の確認項目の移管」を実行する。失敗時は `ABORT` とし、
Step 5.5 へ進まない。

### Step 5.5: Issue クローズ

```bash
uv run kaji issue close [issue_id] --reason completed
```

> **結果を記録**: `close_result` = 「クローズ済み」/「クローズ失敗（要手動対応）」。この値は Step 6 で使用する。
>
> **重要**: `uv run kaji issue close` が失敗した場合は verdict を **ABORT** にすること。Issue が未クローズのまま残ることは許容しない。

### Step 5.5.1: `state:done` の付与（`[watch]` 宣言 repo のみ）

Step 5.5 で Issue をクローズできた場合だけ、決定的な script で `state:done` を付け、ほかの
`state:*`（`planned` / `running` / `aborted` / `hold` / `needs-maintainer`）をすべて外す。
`[watch]` を宣言していない repo では `watch labels: skipped (no [watch])` を出して exit 0 で何もしない。

```bash
uv run python -m kaji_harness.scripts.watch_labels mark-done [issue_id]
```

exit 2 / 3 のときは `ABORT` とする。close は済んでいるので、報告に「`python -m
kaji_harness.scripts.watch_labels mark-done [issue_id]` の再実行で `mark-done` だけをやり直せる」と書く。

> **結果を記録**: `watch_labels_result` = 「skipped」/「mark-done 済み」/「失敗（要再実行）」。Step 6 で使用する。

### Step 5.6: Issue の一時作業ディレクトリ削除

Step 5.5 で Issue をクローズできた場合だけ、その Issue の一時作業ディレクトリ
`<main checkout>/tmp/kaji/[issue_id]/`（runner が attempt ごとに作る `KAJI_TMP_DIR` の親。
正本: kaji 本体の [`docs/ARCHITECTURE.md`](https://github.com/apokamo/kaji/blob/main/docs/ARCHITECTURE.md) § attempt 固有の一時作業ディレクトリ）を削除する。
Step 5.5 までに ABORT した場合は実行しない（調査用に残す）。

- 基点は `git worktree list --porcelain` のうち `branch refs/heads/[default_branch]` を持つ checkout
  （ちょうど 1 件）。Step 2 の `$MAIN_REPO` は使わない（bare 構成では `.bare` になるため）
- harness 経由では、実行中の close step 自身の `$KAJI_TMP_DIR` と、Issue dir からそこへ至る親 dir を残し、
  それ以外を削除する。手動起動（`KAJI_TMP_DIR` 未設定）では Issue dir ごと削除する
- 安全条件を満たさない場合は何も削除しない: `issue_id` が数字以外、default branch の checkout を 1 件に
  特定できない、`tmp` / `tmp/kaji` / `tmp/kaji/[issue_id]` のいずれかが symlink または dir でない、
  `KAJI_TMP_DIR` が設定済みなのに解決できない・Issue dir 自身またはその祖先を指す、harness 経由なのに
  `KAJI_TMP_DIR` が未設定、削除を始める前に辿る dir を列挙できない（読取権限がない等）
- 一部を削除した後で辿る dir を列挙できなくなった場合は、その dir を一部削除失敗として報告する
- 削除の失敗・スキップで close 全体を **ABORT にしない**。結果を記録して Step 6 へ進む

ブロックの冒頭 3 行のプレースホルダーを実値に置き換えて実行する。`[close_via_harness]` は、プロンプトに
`[verdict_path]` があるなら `1`、ない手動起動なら `0` にする。
cwd は main checkout など repo 内の既存 dir にする（Step 4 で削除した worktree 内では git が失敗し、
スキップになる）。本体は POSIX sh で実行する（GNU / BSD 両対応。`realpath` / `readlink -f` を使わない）。

```sh
# kaji-issue-tmp-cleanup
ISSUE_ID='[issue_id]' \
DEFAULT_BRANCH='[default_branch]' \
CLOSE_VIA_HARNESS='[close_via_harness]' \
sh -s <<'KAJI_TMP_CLEANUP_EOF'
cleanup() {
  case $ISSUE_ID in
    '' | *[!0123456789]*) RESULT="スキップ（issue_id が数字でない: $ISSUE_ID）"; return ;;
  esac
  case $CLOSE_VIA_HARNESS in
    0 | 1) ;;
    *) RESULT="スキップ（CLOSE_VIA_HARNESS が 0 / 1 でない）"; return ;;
  esac
  MAINS=$(git worktree list --porcelain 2>/dev/null | while IFS= read -r line || [ -n "$line" ]; do
    case $line in
      'worktree '*) wt=${line#worktree } ;;
      "branch refs/heads/$DEFAULT_BRANCH") printf '%s\n' "$wt" ;;
    esac
  done)
  case $MAINS in
    '') RESULT="スキップ（$DEFAULT_BRANCH の checkout が見つからない）"; return ;;
    *"$NL"*) RESULT="スキップ（$DEFAULT_BRANCH の checkout が複数ある）"; return ;;
  esac
  # 基点は default branch checkout の物理パスだけを信頼し、下の各段は実 dir であることを要求する
  BASE=$(CDPATH= cd -P -- "$MAINS" 2>/dev/null && pwd -P) || {
    RESULT="スキップ（main checkout を解決できない: $MAINS）"; return
  }
  TARGET=$BASE/tmp/kaji/$ISSUE_ID
  if [ ! -e "$TARGET" ] && [ ! -L "$TARGET" ]; then RESULT="対象なし"; return; fi
  for p in "$BASE/tmp" "$BASE/tmp/kaji" "$TARGET"; do
    if [ -L "$p" ] || [ ! -d "$p" ]; then
      RESULT="スキップ（symlink または dir でない: $p）"; return
    fi
  done
  TARGET_REAL=$(CDPATH= cd -P -- "$TARGET" 2>/dev/null && pwd -P)
  if [ "$TARGET_REAL" != "$TARGET" ]; then
    RESULT="スキップ（物理パスが一致しない: $TARGET）"; return
  fi
  KEEP=""
  if [ -n "${KAJI_TMP_DIR+set}" ]; then
    KEEP=$( [ -n "$KAJI_TMP_DIR" ] && CDPATH= cd -P -- "$KAJI_TMP_DIR" 2>/dev/null && pwd -P) || {
      RESULT="スキップ（KAJI_TMP_DIR を解決できない: $KAJI_TMP_DIR）"; return
    }
    case $TARGET/ in
      "${KEEP%/}"/*) RESULT="スキップ（KAJI_TMP_DIR が Issue dir 自身または祖先: $KEEP）"; return ;;
    esac
    case $KEEP in
      "$TARGET"/*) ;;
      *) KEEP="" ;;   # Issue dir の外なので影響しない
    esac
  elif [ "$CLOSE_VIA_HARNESS" = 1 ]; then
    RESULT="スキップ（harness 経由なのに KAJI_TMP_DIR が未設定）"; return
  fi
  # KEEP の祖先を Issue dir から 1 段ずつ辿り、各段で次の祖先以外の子を消す
  FAILED=""
  REMOVED=""
  DIR=$TARGET
  while :; do
    NEXT=""
    if [ -n "$KEEP" ]; then
      REST=${KEEP#"$DIR"/}
      NEXT=$DIR/${REST%%/*}
    fi
    # 読めない dir では glob が展開されず子が見えないため、列挙できることを先に確かめる
    if ! ls -A -- "$DIR" >/dev/null 2>&1; then
      if [ -z "$REMOVED" ]; then RESULT="スキップ（列挙できない: $DIR）"; return; fi
      FAILED="$FAILED${FAILED:+, }$DIR"
      break
    fi
    for child in "$DIR"/* "$DIR"/.[!.]* "$DIR"/..?*; do
      if [ ! -e "$child" ] && [ ! -L "$child" ]; then continue; fi
      [ "$child" = "$NEXT" ] && continue
      REMOVED=1
      rm -rf -- "$child" || FAILED="$FAILED${FAILED:+, }$child"
    done
    if [ -z "$NEXT" ] || [ "$NEXT" = "$KEEP" ]; then break; fi
    DIR=$NEXT
  done
  if [ -z "$KEEP" ] && [ -z "$FAILED" ]; then
    rmdir -- "$TARGET" || FAILED=$TARGET
  fi
  if [ -n "$FAILED" ]; then
    RESULT="一部削除失敗（要手動対応: $FAILED）"
  elif [ -n "$KEEP" ]; then
    RESULT="削除済み（実行中 attempt dir を保持: $KEEP）"
  else
    RESULT="削除済み"
  fi
}
NL='
'
RESULT=""
cleanup
printf 'TMP_CLEANUP_RESULT=%s\n' "$RESULT"
exit 0
KAJI_TMP_CLEANUP_EOF
```

> **結果を記録**: `tmp_cleanup_result` = 出力された `TMP_CLEANUP_RESULT=` の値。この値は Step 6 で使用する。
>
> | 値 | 意味 |
> |----|------|
> | `削除済み` | Issue dir を丸ごと削除した（手動起動、または `KAJI_TMP_DIR` が Issue dir の外） |
> | `削除済み（実行中 attempt dir を保持: <path>）` | 実行中 attempt dir とその親 dir 以外を削除した |
> | `対象なし` | `tmp/kaji/[issue_id]` が存在しない |
> | `スキップ（<理由>）` | 安全条件を満たさず何も削除していない |
> | `一部削除失敗（要手動対応: <path>）` | 一部の削除に失敗した、または一部を削除した後に列挙できない dir があった。記載の path を手動で確認する |
>
> どの値でも verdict は変えない（ブロックは常に exit 0）。

### Step 6: 完了報告

Step 3〜5.6 の結果を使って、**stdout への報告**と **Issue タイムラインへのコメント投稿**の両方を行う。

#### 6a. Issue コメント投稿

各ステップで記録した結果変数を使い、コメント内容を動的に組み立てて投稿する。
このコメントは PASS（クローズ完了）のときだけ投稿するため、`--verdict-step close --verdict-status PASS` を
常に付ける（1 行目の verdict marker は `uv run kaji issue comment` が付与する。
[shared_skill_rules.md](../../../docs/dev/shared_skill_rules.md) § verdict マーカー契約）。
ABORT のときはコメントを投稿せず、verdict を stdout に出力して終了する:

```bash
uv run kaji issue comment [issue_id] --commit \
  --verdict-step close --verdict-status PASS \
  --body-file - <<'COMMENT_EOF'
## Issue クローズ完了

| 項目 | 状態 |
|------|------|
| PR | [pr_merge_result] |
| worktree | [worktree_result] |
| ローカルブランチ | [local_branch_result] |
| リモートブランチ | [remote_branch_result] |
| main | [pull_result] |
| follow-up Issue | [follow_up_result] |
| Issue | [close_result] |
| 一時ディレクトリ | [tmp_cleanup_result] |

(末尾に、下記「Verdict 出力」で返す内容と同じ verdict block を `---VERDICT---` / `---END_VERDICT---` で囲んで付ける)
COMMENT_EOF

```

> `[pr_merge_result]` 等のプレースホルダーは、実際の実行結果に置き換えること。ハードコードしない。

#### 6b. stdout 報告

以下の形式で報告してください:

```
## Issue クローズ完了

| 項目 | 状態 |
|------|------|
| Issue | [issue_ref] |
| PR | [pr_merge_result] |
| worktree | [worktree_result] |
| ローカルブランチ | [local_branch_result] |
| リモートブランチ | [remote_branch_result] |
| main | [pull_result] |
| follow-up Issue | [follow_up_result] |
| Issue 状態 | [close_result] |
| 一時ディレクトリ | [tmp_cleanup_result] |
```

## Verdict 出力

実行完了後、以下の形式で verdict を出力すること:

```
---VERDICT---
status: PASS
reason: |
  クローズ完了
evidence: |
  事後確認の移管要否を確認し、必要な follow-up Issue の作成または再利用と親マーカー追記を完了した。PR マージ・worktree 削除・main 最新化・Issue クローズ済み。一時ディレクトリ: [tmp_cleanup_result]
suggestion: |
---END_VERDICT---
```

**重要**: verdict は **stdout にそのまま出力** すること。Issue コメントや Issue 本文更新とは別に、最終的な verdict ブロックは stdout に残す。

### status の選択基準

| status | 条件 |
|--------|------|
| PASS | クローズ完了 |
| ABORT | follow-up 作成・再利用・親マーカー追記の失敗（マーカー参照先が close 済みの場合を含む）、クローズ失敗（`uv run kaji issue close` 失敗を含む）、または `watch_labels`（`mark-follow-up` / `mark-done`）の exit 2 / 3 |

Step 5.6 の一時ディレクトリ削除の結果（スキップ・一部削除失敗を含む）は status に影響しない。
