# setup-repo.md用チェックリスト例

このファイルは、`~/.claude/commands/setup-repo.md` にチェックリストを追加する際の参考例です。

## YAMLフロントマター追加例

```yaml
---
description: GitHubリポジトリ自動クローン&セットアップ - 依存関係インストール、初期設定まで自動化
allowed-tools: ["Bash", "Read", "Write", "LS"]
checklist:
  prerequisites: 3
  execution: 6
  validation: 4
  estimated_time: 3m
---
```

## Markdown本文に追加するチェックリスト

### 既存の内容の前に以下を追加：

```markdown
## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] GitHub URL形式確認
  - 確認内容：引数がhttps://github.com/owner/repo形式
  - 正規表現：`^https://github\.com/[^/]+/[^/]+/?$`
  - エラー時：URL形式の正しい例を提示
- [ ] [PRE-002] git環境確認
  - コマンド：`which git`
  - 期待：gitコマンドが利用可能
  - コマンド：`git --version`
  - 期待：Gitバージョン情報が表示される
- [ ] [PRE-003] ターゲットディレクトリアクセス確認
  - 確認内容：書き込み権限があるか
  - デフォルトパス：`$PROJECTS_DIR/`
  - カスタムパス：引数で指定されたディレクトリ
  - 作成権限：親ディレクトリが存在し書き込み可能

## ⚡ Execution（実行手順）
- [ ] [EXE-001] URL解析処理
  - [ ] 正規表現でURL妥当性チェック
  - [ ] オーナー名抽出（example: `https://github.com/owner/repo` → `owner`）
  - [ ] リポジトリ名抽出（example: `https://github.com/owner/repo` → `repo`）
  - [ ] .git拡張子の正規化（あれば除去）
- [ ] [EXE-002] ディレクトリ準備
  - [ ] ターゲットディレクトリ決定
    - デフォルト：`$PROJECTS_DIR/repo-clone`
    - カスタムディレクトリ指定時：指定されたパス
    - 完全パス指定時：そのまま使用
  - [ ] 親ディレクトリ存在確認・作成
  - [ ] 既存ディレクトリ確認（重複防止）
- [ ] [EXE-003] リポジトリクローン
  - コマンド：`git clone [URL] [target_path]`
  - 進捗表示：クローンの進行状況を表示
  - エラー時：アクセス権限、ネットワーク問題の診断
  - 成功確認：`.git`ディレクトリの存在確認
- [ ] [EXE-004] 作業ディレクトリ変更
  - コマンド：`cd [cloned_directory]`
  - 確認：`pwd`で正しいディレクトリにいることを確認
  - 以降の処理は新しいディレクトリで実行
- [ ] [EXE-005] プロジェクト依存関係インストール
  - [ ] Node.js プロジェクト（package.json存在時）
    - コマンド：`npm install`
    - 代替：`yarn install`（yarn.lockがある場合）
    - 確認：`node_modules`ディレクトリの作成
  - [ ] Python プロジェクト（requirements.txt存在時）
    - コマンド：`pip install -r requirements.txt`
    - 仮想環境推奨メッセージの表示
  - [ ] Ruby プロジェクト（Gemfile存在時）
    - コマンド：`bundle install`
    - 確認：bundlerがインストールされている
  - [ ] その他の依存関係ファイル検出と対応
- [ ] [EXE-006] 初期設定とREADME確認
  - [ ] .envファイルテンプレート作成
    - `.env.example`が存在する場合：`.env`にコピー
    - メッセージ：環境変数の設定が必要な旨を通知
  - [ ] README.md内容の確認と表示
    - 重要な設定手順があれば抽出して表示
  - [ ] 実行可能スクリプトの確認
    - package.jsonのscriptsセクション
    - Makefile、bin/ディレクトリ等

## ✅ Validation（検証項目）
- [ ] [VAL-001] リポジトリクローン成功確認
  - 確認内容：ターゲットディレクトリにプロジェクトファイルが存在
  - コマンド：`ls -la`でファイル一覧確認
  - 確認内容：`.git`ディレクトリが存在（Gitリポジトリとして認識）
- [ ] [VAL-002] 作業ディレクトリ変更確認
  - コマンド：`pwd`
  - 確認内容：現在のディレクトリが新しくクローンしたリポジトリ
  - コマンド：`git remote -v`
  - 確認内容：リモートリポジトリが正しく設定されている
- [ ] [VAL-003] 依存関係インストール確認
  - Node.js：`node_modules`ディレクトリの存在、`npm list --depth=0`の実行
  - Python：インストールされたパッケージの確認
  - Ruby：`bundle check`の実行
  - エラー時：具体的な失敗原因の表示
- [ ] [VAL-004] プロジェクト実行準備確認
  - [ ] .envファイルの存在確認（テンプレートから作成されたか）
  - [ ] README.mdの重要な設定手順の抽出・表示
  - [ ] 利用可能なスクリプトの一覧表示
  - [ ] 追加設定が必要な項目の通知

## エラーハンドリング
- [ ] URL形式エラー
  - 対処：正しいGitHubURLの例を提示
  - メッセージ：`https://github.com/owner/repository`形式で入力してください
- [ ] クローン失敗時
  - 原因特定：
    - ネットワーク接続問題
    - リポジトリのアクセス権限問題
    - 存在しないリポジトリ
  - 対処法：具体的なエラーメッセージとともに原因を説明
- [ ] 依存関係インストール失敗時
  - Node.js：`npm install`の詳細エラーログ表示
  - Python：pip環境の問題、権限問題の診断
  - 対処法：手動インストールの手順を提示
- [ ] ディスク容量不足
  - 確認：`df -h`で使用可能領域をチェック
  - 対処：必要な容量と現在の使用状況を報告

## 使用例別の処理パターン

### パターン1: デフォルト使用
```bash
/setup-repo https://github.com/owner/repo
# → $PROJECTS_DIR/repo-clone にクローン
```

### パターン2: カスタムディレクトリ
```bash
/setup-repo https://github.com/owner/repo ~/MyProjects/
# → ~/MyProjects/repo にクローン
```

### パターン3: 完全パス指定
```bash
/setup-repo https://github.com/owner/repo ~/Dev/my-custom-project
# → ~/Dev/my-custom-project にクローン
```

## 完了後の追加アクション
- [ ] セットアップ成功の総合レポート表示
- [ ] 次のステップの提案
  - 設定が必要な環境変数のリスト
  - 実行可能なコマンドの例
  - 重要なファイルへのパス
- [ ] プロジェクト構造の簡易表示（`tree`コマンドが利用可能な場合）

## 実装統合例

```markdown
---
description: GitHubリポジトリ自動クローン&セットアップ
allowed-tools: ["Bash", "Read", "Write", "LS"]
checklist:
  prerequisites: 3
  execution: 6
  validation: 4
---

# GitHubリポジトリ自動セットアップ

## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] GitHub URL形式確認
- [ ] [PRE-002] git環境確認（`which git && git --version`）
- [ ] [PRE-003] ターゲットディレクトリアクセス確認

## ⚡ Execution（実行手順）

### [EXE-001] URL解析処理
引数: {{ url }}
[URL解析とバリデーションロジック]

### [EXE-002] ディレクトリ準備
ターゲット: {{ target_directory }}
[ディレクトリ作成とアクセス権確認]

### [EXE-003] リポジトリクローン
!git clone {{ url }} {{ target_path }}

### [EXE-004] 作業ディレクトリ変更
!cd {{ target_path }}
!pwd

### [EXE-005] 依存関係自動インストール
[package.json、requirements.txt等の検出と処理]

### [EXE-006] 初期設定
[.env作成、README確認、スクリプト検出]

## ✅ Validation（検証項目）
- [ ] [VAL-001] クローン成功確認
- [ ] [VAL-002] 作業ディレクトリ確認
- [ ] [VAL-003] 依存関係インストール確認
- [ ] [VAL-004] プロジェクト実行準備確認
```

このチェックリストにより、setup-repoコマンドの複雑な処理を体系的に管理し、エラー時の対処も明確になります。