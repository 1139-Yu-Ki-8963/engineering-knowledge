# commit.md用チェックリスト例

このファイルは、`~/.claude/commands/commit.md` にチェックリストを追加する際の参考例です。

## YAMLフロントマター追加例

```yaml
---
description: 自動コミット - 変更内容をAIが要約して日本語でコミット
allowed-tools: ["Bash", "Read"]
checklist:
  prerequisites: 3
  execution: 5
  validation: 2
  estimated_time: 2m
---
```

## Markdown本文に追加するチェックリスト

### 既存の内容の前に以下を追加：

```markdown
## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] Gitリポジトリ確認
  - コマンド：`git rev-parse --git-dir`
  - 期待：エラーなく実行される（Gitリポジトリ内で実行）
- [ ] [PRE-002] 未コミット変更の存在確認
  - コマンド：`git status --porcelain | wc -l`
  - 期待：0より大きい値（変更があることを確認）
- [ ] [PRE-003] git config設定確認
  - コマンド：`git config user.name && git config user.email`
  - 期待：両方が設定されている

## ⚡ Execution（実行手順）
- [ ] [EXE-001] 現在の変更状況を確認
  - コマンド：`git status --porcelain`
  - 目的：変更ファイルリストを取得
  - 成功条件：変更のあるファイル一覧が表示される
- [ ] [EXE-002] すべての変更をステージング
  - コマンド：`git add -A`
  - 目的：全ての変更をgit addする
  - 成功条件：エラーなく実行される
- [ ] [EXE-003] ステージング内容の差分取得
  - コマンド：`git diff --cached`
  - 目的：コミットされる変更内容を取得
  - 成功条件：ステージングされた変更の詳細が表示される
- [ ] [EXE-004] コミットメッセージ生成
  - 処理：差分内容を分析して日本語で要約
  - 制約：25文字以内で変更の本質を表現
  - 成功条件：適切な日本語コミットメッセージが生成される
- [ ] [EXE-005] コミット実行
  - コマンド：`git commit -m "生成したメッセージ"`
  - 目的：変更をリポジトリに記録
  - 成功条件：コミットが正常に作成される

## ✅ Validation（検証項目）
- [ ] [VAL-001] コミット作成確認
  - コマンド：`git log -1 --oneline`
  - 確認内容：最新コミットが今回作成したもの
  - 成功条件：生成したメッセージでコミットが作成されている
- [ ] [VAL-002] 作業ディレクトリクリーン確認
  - コマンド：`git status --porcelain`
  - 確認内容：未コミットの変更が残っていない
  - 成功条件：出力が空（クリーンな状態）

## エラーハンドリング
- [ ] git addでエラーが発生した場合
  - 原因特定：権限問題、.gitignoreの設定ミス等
  - 対処法：エラーメッセージをユーザーに表示
- [ ] git commitでエラーが発生した場合
  - 原因特定：pre-commitフックの失敗、権限問題等
  - 対処法：詳細なエラー情報とともに失敗を報告
```

## 実装時の注意点

### 1. 既存のコマンド構造を維持
- 既存の `## 1. 現在の変更状況を確認` 等のセクションは残す
- チェックリストはその前に追加し、既存内容との対応関係を明確にする

### 2. コマンド実行との連携
- チェックリスト項目と実際のBashコマンド実行を対応付ける
- 各 `!git status` 等の実行前に対応するチェックリスト項目を参照

### 3. エラー時の処理
- チェックリストでエラーケースも考慮
- 失敗時のロールバック処理を明記

### 4. 完全な実装例

```markdown
---
description: 自動コミット - 変更内容をAIが要約して日本語でコミット
allowed-tools: ["Bash", "Read"]
checklist:
  prerequisites: 3
  execution: 5
  validation: 2
---

# 自動コミット実行

## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] Gitリポジトリ確認（`git rev-parse --git-dir`）
- [ ] [PRE-002] 未コミット変更の存在確認（`git status --porcelain | wc -l` > 0）
- [ ] [PRE-003] git config設定確認（user.name, user.email）

## ⚡ Execution（実行手順）

### [EXE-001] 現在の変更状況確認
!git status --porcelain

### [EXE-002] すべての変更をステージング
!git add -A

### [EXE-003] ステージング内容の差分取得
!git diff --cached

### [EXE-004] コミットメッセージ生成とコミット実行
上記の差分内容を分析し、以下を実行：
1. 変更内容を日本語で要約（25字以内）
2. その要約をコミットメッセージとして使用
3. `git commit -m "生成したメッセージ"` を実行

### [EXE-005] コミット後の状態確認
!git status --porcelain

## ✅ Validation（検証項目）
- [ ] [VAL-001] コミット作成確認（`git log -1 --oneline`）
- [ ] [VAL-002] 作業ディレクトリクリーン確認（出力が空）
```

この例を参考に、commit.mdファイルに適切なチェックリストを追加してください。