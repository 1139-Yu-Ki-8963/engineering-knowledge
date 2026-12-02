# /setup-repo コマンドガイド

## 概要

`/setup-repo` は、GitHubリポジトリのURLを指定するだけで、ローカル環境への完全な開発環境セットアップを自動化するClaude Codeカスタムコマンドです。

## 主な機能

- GitHubリポジトリの自動クローン
- 新規GitHubリポジトリの自動作成
- Git設定の自動更新
- 依存関係の自動インストール
- 環境ファイルの自動セットアップ
- READMEへの元リポジトリクレジット追加

## 基本的な使用方法

```bash
/setup-repo https://github.com/owner/repo-name [保存先]
```

### 使用例

```bash
# デフォルト保存先（$PROJECTS_DIR/repo-name-clone）
/setup-repo https://github.com/openai/openai-realtime-api-beta

# カスタム保存先（ディレクトリ指定）
/setup-repo https://github.com/openai/openai-realtime-api-beta ~/MyProjects/

# 完全なパス指定
/setup-repo https://github.com/openai/openai-realtime-api-beta ~/Development/my-openai-project

# 環境変数での既定値設定
export CLAUDE_PROJECT_DIR=~/Development
/setup-repo https://github.com/facebook/react  # ~/Development/react-clone に保存
```

## 実行フロー

### 1. コマンド実行

```bash
/setup-repo https://github.com/openai/openai-realtime-api-starter
```

### 2. 環境チェック

```
環境チェック:
  ✅ GitHub CLI: 認証済み (your-username)
  ✅ Git設定: 設定済み
```

または

```
環境チェック:
  ✅ GitHub CLI: 認証済み (your-username)
  ❌ Git設定: user.name/email未設定

⚠️  Git設定が未完了です。以下を実行してください:
  git config --global user.name "Your Name"
  git config --global user.email "your-email@example.com"
```

### 3. 確認画面

```
GitHub リポジトリ自動セットアップ
================================

実行内容:
  1. リポジトリをクローン
  2. 新規GitHubリポジトリを作成
  3. リモートoriginを変更
  4. 初期コミット＆プッシュ
  5. 依存関係をインストール

設定:
  ソース: https://github.com/openai/openai-realtime-api-starter
  クローン先: $PROJECTS_DIR/openai-realtime-api-starter-clone
  新規リポジトリ: your-username/openai-realtime-api-starter-clone
  公開設定: private

続行しますか? [y/N]:
```

### 4. 実行

```
実行中...

[1/7] ✅ リポジトリをクローン中...
[2/7] ✅ 新規GitHubリポジトリを作成中...
[3/7] ✅ Git設定を更新中...
[4/7] ✅ README更新中...
[5/7] ✅ 初期コミット作成中...
[6/7] ✅ リポジトリにプッシュ中...
[7/7] ✅ 開発環境をセットアップ中...
```

### 5. 完了

```
🎉 セットアップ完了！

📦 リポジトリ情報
   URL: https://github.com/your-username/openai-realtime-api-starter-clone
   ローカル: $PROJECTS_DIR/openai-realtime-api-starter-clone

📋 実行済みタスク
   ✅ リポジトリクローン
   ✅ 新規GitHubリポジトリ作成
   ✅ Git設定更新
   ✅ README更新
   ✅ 初期コミット＆プッシュ
   ✅ npm (142 packages)
   ✅ .env created

📝 次のステップ
   1. cd $PROJECTS_DIR/openai-realtime-api-starter-clone
   2. .envファイルを編集して必要な環境変数を設定
   3. npm run dev で開発サーバーを起動
```

## 自動検出・セットアップ機能

### プロジェクトタイプの自動検出

| ファイル | 実行内容 |
|----------|----------|
| `package.json` | `npm install` を実行 |
| `requirements.txt` | `pip install -r requirements.txt` を実行 |
| `.env.example` | `.env` ファイルを作成 |

### 生成されるファイル・設定

- **README.md更新**: 元リポジトリへのクレジット追加
- **.env作成**: `.env.example` から自動コピー
- **Git設定**: リモートoriginを新規リポジトリに変更
- **初期コミット**: "Initial commit from [元のリポジトリURL]"

## 前提条件

### 必須要件

1. **GitHub CLI (gh)**
   ```bash
   # インストール確認
   gh --version
   
   # 認証確認
   gh auth status
   ```

2. **Git設定**
   ```bash
   # 設定確認
   git config --global user.name
   git config --global user.email
   
   # 設定（未設定の場合）
   git config --global user.name "Your Name"
   git config --global user.email "your-email@example.com"
   ```

3. **GitHubアカウントの権限**
   - リポジトリ作成権限
   - プライベートリポジトリ作成権限（必要に応じて）

### オプション要件

- **Node.js**: package.jsonがある場合のnpm install用
- **Python**: requirements.txtがある場合のpip install用

## 設定とカスタマイズ

### デフォルト設定

| 項目 | デフォルト値 | カスタマイズ方法 |
|------|-------------|-----------------|
| 基本ディレクトリ | `$PROJECTS_DIR` | `CLAUDE_PROJECT_DIR`環境変数 |
| クローン先 | `{基本ディレクトリ}/{repo-name}-clone` | 第2引数で指定 |
| 新規リポジトリ名 | `{repo-name}-clone` | 変更不可 |
| 公開設定 | `private` | 変更不可 |

### 保存先指定の詳細

#### 1. 引数による指定
```bash
# ディレクトリパス（/で終わる）→ repo-name-clone が追加される
/setup-repo https://github.com/owner/repo ~/MyProjects/
# 結果: ~/MyProjects/repo-clone

# 完全なパス指定 → そのまま使用される
/setup-repo https://github.com/owner/repo ~/MyProjects/my-custom-name
# 結果: ~/MyProjects/my-custom-name
```

#### 2. 環境変数による設定
```bash
# ~/.bashrc または ~/.zshrc に追加
export CLAUDE_PROJECT_DIR=~/Development

# コマンド実行時、このディレクトリが基準になる
/setup-repo https://github.com/owner/repo
# 結果: ~/Development/repo-clone
```

#### 3. 親ディレクトリの自動作成
指定したディレクトリの親ディレクトリが存在しない場合、自動的に作成されます。

## エラーハンドリング

### よくあるエラーと対処法

#### 1. GitHub CLI未認証

```
❌ GitHub CLI: 未認証
```

**対処法:**
```bash
gh auth login
```

#### 2. Git設定未完了

```
❌ Git設定: user.name/email未設定
```

**対処法:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

#### 3. リポジトリアクセス権限エラー

```
❌ クローンに失敗しました
fatal: repository not found
```

**対処法:**
- リポジトリのURLを確認
- プライベートリポジトリの場合、アクセス権限を確認
- GitHub CLIで再認証: `gh auth login`

#### 4. ディレクトリ既存エラー

```
❌ ディレクトリが既に存在します: $PROJECTS_DIR/repo-name-clone
```

**対処法:**
- 既存ディレクトリを削除またはリネーム
- 別の場所にクローン

#### 5. リポジトリ名重複エラー

```
❌ リポジトリ作成に失敗しました
```

**対処法:**
- GitHub上で同名のリポジトリが存在するか確認
- 必要に応じて既存リポジトリを削除またはリネーム

## セキュリティ考慮事項

### 生成されるリポジトリ

- デフォルトで **private** リポジトリとして作成
- 元リポジトリの履歴は含まれない（新しい初期コミット）
- 機密情報は `.env` ファイルとして分離

### 注意事項

- `.env.example` の内容を確認し、必要な環境変数を設定
- 不要なファイルや設定が含まれていないか確認
- ライセンスファイルの取り扱いに注意

## トラブルシューティング

### デバッグ方法

```bash
# スクリプト直接実行（デバッグ用）
bash ~/.claude/scripts/setup-repo.sh "https://github.com/owner/repo"

# 環境確認
gh auth status
git config --list | grep user
```

### ログ確認

スクリプトは実行時に詳細な状況を出力するため、エラー時は出力内容を確認してください。

### 手動復旧

エラーが発生した場合の手動復旧手順：

1. **部分的クローンが残った場合**
   ```bash
   rm -rf $PROJECTS_DIR/repo-name-clone
   ```

2. **不完全なリポジトリが作成された場合**
   ```bash
   gh repo delete username/repo-name-clone
   ```

## よくある質問

### Q: 既存のローカルディレクトリがある場合はどうなりますか？

A: エラーで停止します。既存ディレクトリは上書きされません。事前に削除またはリネームが必要です。

### Q: プライベートリポジトリもクローンできますか？

A: はい。GitHub CLIの認証によってアクセス権限があるリポジトリはクローン可能です。

### Q: パブリックリポジトリとして作成したい場合は？

A: 現在は自動でプライベートリポジトリが作成されます。GitHub上で後から公開設定を変更してください。

### Q: 複数人での開発チームで使用できますか？

A: はい。各開発者が個別に実行し、それぞれのアカウントに新規リポジトリを作成します。

### Q: Monorepoにも対応していますか？

A: はい。プロジェクトの構造に関係なくクローンとセットアップを実行します。

## 関連コマンド

- `/commit`: 自動コミット機能
- `/pr`: プルリクエスト自動作成
- `/research`: 包括的な技術調査

## アップデート情報

現在のバージョン: v1.0.0

### 今後の予定機能

- カスタム設定ファイル対応
- 複数のクローン先指定
- テンプレート機能
- ブランチ指定クローン

## サポート

問題や改善提案がある場合は、Claude Codeのフィードバック機能を使用してください。