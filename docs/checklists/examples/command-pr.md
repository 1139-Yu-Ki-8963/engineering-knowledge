# pr.md用チェックリスト例

このファイルは、`~/.claude/commands/pr.md` にチェックリストを追加する際の参考例です。

## YAMLフロントマター追加例

```yaml
---
allowed-tools: Bash(gh:*), Bash(git:*), Bash(tee:*), Bash(xargs:*), Bash(pbcopy:*)
description: PR自動作成 - Unixパイプラインで効率化、Mermaid図自動生成
checklist:
  prerequisites: 4
  execution: 8
  validation: 3
  estimated_time: 5m
---
```

## Markdown本文に追加するチェックリスト

### 既存の内容の前に以下を追加：

```markdown
## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] Gitリポジトリ確認
  - コマンド：`git rev-parse --git-dir`
  - 期待：Gitリポジトリ内で実行されている
- [ ] [PRE-002] ブランチ確認
  - コマンド：`git branch --show-current`
  - 条件：現在のブランチがmain/masterではない
  - 条件：変更がある（`git status --porcelain | wc -l` > 0）
- [ ] [PRE-003] GitHub CLI認証確認
  - コマンド：`gh auth status`
  - 期待：認証済みの状態
  - コマンド：`which gh`
  - 期待：GitHub CLIがインストールされている
- [ ] [PRE-004] リモートリポジトリ設定確認
  - コマンド：`gh repo view --json nameWithOwner`
  - 期待：リポジトリ情報が取得できる

## ⚡ Execution（実行手順）
- [ ] [EXE-001] 基本情報収集
  - [ ] 現在のブランチ名取得（`git branch --show-current`）
  - [ ] ベースブランチ特定（`git symbolic-ref refs/remotes/origin/HEAD`）
  - [ ] リポジトリ情報取得（`gh repo view --json nameWithOwner`）
  - [ ] ステータス確認（`git status --porcelain | wc -l`）
- [ ] [EXE-002] 変更内容分析
  - [ ] 差分取得（`git diff BASE_BRANCH...HEAD`）
  - [ ] コミット履歴取得（`git log --oneline BASE_BRANCH..HEAD`）
  - [ ] 変更ファイルパターン分析（拡張子別集計）
- [ ] [EXE-003] Mermaid図生成戦略決定
  - [ ] フロントエンド変更（js, ts, jsx, tsx, vue）→ flowchart LR
  - [ ] API変更（routes, controllers, api）→ sequenceDiagram
  - [ ] データモデル変更（models, schema, migration）→ classDiagram
  - [ ] 設定変更（config, env, yaml）→ stateDiagram-v2
  - [ ] 複合的変更 → flowchart TD
- [ ] [EXE-004] PR説明文生成
  - [ ] 概要セクション作成（背景と目的）
  - [ ] 変更内容セクション作成（箇条書き）
  - [ ] 技術的詳細セクション作成（Mermaid図含む）
  - [ ] テスト項目チェックリスト生成
  - [ ] 関連情報セクション作成
- [ ] [EXE-005] オプション処理分岐
  - [ ] オプションなし：PR作成のみ実行
  - [ ] -p オプション：push → PR作成 → ブランチ名をクリップボード
  - [ ] -u オプション：既存PR番号取得 → PR説明文更新
- [ ] [EXE-006] Push処理（-pオプション時）
  - [ ] ブランチ名をクリップボードに保存（`pbcopy`）
  - [ ] ログファイルに記録（`~/.claude/logs/pr-history.log`）
  - [ ] push実行（`git push -u origin BRANCH`）
  - [ ] push結果の確認
- [ ] [EXE-007] PR作成/更新実行
  - [ ] PR作成（`gh pr create --draft --title "TITLE" --body "BODY"`）
  - [ ] または既存PR更新（`gh pr edit NUMBER --body "BODY"`）
  - [ ] PR URLの取得
- [ ] [EXE-008] 結果記録
  - [ ] 作業完了ログの記録（`~/.claude/logs/pr-created.csv`）
  - [ ] 完了メッセージの表示

## ✅ Validation（検証項目）
- [ ] [VAL-001] PR作成/更新成功確認
  - コマンド：`gh pr view --json number`
  - 確認内容：PR番号が取得できる
  - コマンド：`gh pr view --json url`  
  - 確認内容：PR URLが取得できる
- [ ] [VAL-002] ログ記録確認
  - 確認内容：`~/.claude/logs/pr-created.csv`に記録されている
  - 形式：日時、ブランチ名、PR番号、コミットメッセージ
- [ ] [VAL-003] クリップボード内容確認（-pオプション時）
  - コマンド：`pbpaste`
  - 確認内容：ブランチ名が正しく保存されている

## エラーハンドリング
- [ ] gh認証エラー時
  - 対処法：`gh auth login`コマンドを提示
  - メッセージ：認証が必要である旨を通知
- [ ] 既存PR更新で対象PRが見つからない場合
  - 確認：現在のブランチに関連するPRの存在
  - 対処法：新規PR作成を提案
- [ ] push失敗時
  - 原因特定：権限問題、リモートブランチの状態
  - 対処法：エラー詳細をユーザーに表示
- [ ] Mermaid図生成失敗時
  - フォールバック：シンプルなテキスト形式で技術的詳細を記載
```

## オプション別の詳細処理

### デフォルトオプション
```markdown
- [ ] 事前確認の実行
- [ ] PR説明文とMermaid図の生成
- [ ] PR作成（draft状態）
- [ ] 結果の表示
```

### -p オプション（Push付き）
```markdown
- [ ] ブランチ名の取得とクリップボード保存
- [ ] Unixパイプラインによる効率的なpush
- [ ] push成功確認
- [ ] PR作成とURL表示
```

### -u オプション（既存PR更新）
```markdown
- [ ] 現在のブランチに関連するPR番号の取得
- [ ] 既存PR確認
- [ ] PR説明文の更新
- [ ] 更新完了通知
```

## 実装時の統合例

```markdown
---
allowed-tools: Bash(gh:*), Bash(git:*), Bash(tee:*), Bash(xargs:*), Bash(pbcopy:*)
description: PR自動作成 - Unixパイプラインで効率化、Mermaid図自動生成
checklist:
  prerequisites: 4
  execution: 8
  validation: 3
---

# PR自動作成コマンド

## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] Gitリポジトリ確認（`git rev-parse --git-dir`）
- [ ] [PRE-002] ブランチ確認（main/masterではない、変更あり）
- [ ] [PRE-003] GitHub CLI認証確認（`gh auth status`）
- [ ] [PRE-004] リモートリポジトリ設定確認

## オプション判定
{{ option }} が指定されています。

## ⚡ Execution（実行手順）

### [EXE-001] 初期情報収集とパイプライン処理
!`mkdir -p ~/.claude/logs && {
  echo "BRANCH=$(git branch --show-current)"
  echo "BASE=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo 'main')"
  echo "REPO=$(gh repo view --json nameWithOwner -q .nameWithOwner 2>/dev/null)"
  echo "STATUS=$(git status --porcelain | wc -l)"
} | tee ~/.claude/logs/pr-context.tmp`

### [EXE-002] 動的コンテキスト取得
!`git status --short`
!`BASE_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo 'main'); git diff $BASE_BRANCH...HEAD`
!`BASE_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo 'main'); git log --oneline $BASE_BRANCH..HEAD`

### [EXE-003-008] {{ option }}に基づく処理実行
[既存のオプション処理ロジック]

## ✅ Validation（検証項目）
- [ ] [VAL-001] PR作成/更新成功確認
- [ ] [VAL-002] ログ記録確認
- [ ] [VAL-003] クリップボード内容確認（-pオプション時）
```

このチェックリストを参考に、pr.mdファイルの複雑な処理フローを体系的に管理できるようになります。