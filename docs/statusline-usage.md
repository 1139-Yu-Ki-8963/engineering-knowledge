# Claude Code ステータスライン使用ガイド

## 概要

Claude Code ステータスライン機能は、ターミナル下部にリアルタイムでトークン使用量、コスト、セッション情報を表示するツールです。プラン別の制限値を自動管理し、使用状況を分かりやすく可視化します。

## トークン制限について

### データの出典
本ツールで使用しているトークン制限値とコスト情報は、以下のソースから取得しています：

**参照元**: [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)

⚠️ **重要**: これらの値はコミュニティによる観測値であり、Anthropic公式の値とは異なる場合があります。実際の制限値は公式ドキュメントをご確認ください。

### プラン別制限値

#### Pro プラン（月額$20）
- **トークン制限**: 19,000トークン（5時間ごと）
- **推定コスト**: $18
- **対象ユーザー**: 軽作業、小規模リポジトリ

#### Max5 プラン（月額$100）
- **トークン制限**: 88,000トークン（5時間ごと）
- **推定コスト**: $35
- **対象ユーザー**: 中規模開発、頻繁な使用

#### Max20 プラン（月額$200）
- **トークン制限**: 220,000トークン（5時間ごと）
- **推定コスト**: $140
- **対象ユーザー**: 大規模開発、集中的な使用

## インストールと設定

### 初期設定

1. **設定スクリプトの実行**
   ```bash
   ~/.claude/scripts/statusline/setup-statusline.sh
   ```

2. **プランの選択**
   - 画面の指示に従ってプラン番号（1-3）を選択
   - 設定は自動的にシンボリックリンクで管理されます

3. **Claude Code再起動**
   - 設定変更後、Claude Codeを再起動するか新しいメッセージを送信

### 設定ファイル構造

```
~/.claude/config/
├── plans/
│   ├── pro.json      # Proプラン設定
│   ├── max5.json     # Max5プラン設定
│   └── max20.json    # Max20プラン設定
└── statusline-config.json -> plans/max5.json  # 現在の設定（シンボリックリンク）
```

## プラン切り替え方法

### 方法1: セットアップスクリプト使用（推奨）
```bash
~/.claude/scripts/statusline/setup-statusline.sh
```

### 方法2: 環境変数設定
```bash
# .zshrcまたは.bashrcに追加
export CLAUDE_PLAN=max5  # pro, max5, max20 から選択

# 設定反映
source ~/.zshrc
```

### 方法3: 手動でシンボリックリンク作成
```bash
# 既存設定をバックアップ
cp ~/.claude/config/statusline-config.json ~/.claude/config/statusline-config.json.backup

# 新しいプランにリンク
ln -sf ~/.claude/config/plans/pro.json ~/.claude/config/statusline-config.json
```

## 表示内容の説明

### 表示例
```
🤖 Opus 4.1 [MAX5] | 💰 $2.64/$35 (8%) | 📊 3.7k/88k (4%) | ⏰ 10:00PM (4h 54m) [ID:7711] | Dir: .claude | Branch: main
```

### 各項目の意味

| 項目 | 説明 | 例 |
|------|------|-----|
| 🤖 モデル名 | 使用中のClaudeモデル | `Opus 4.1` |
| [プラン] | 選択中のプラン | `[MAX5]` |
| 💰 コスト | 現在コスト/制限 (%) | `$2.64/$35 (8%)` |
| 📊 トークン | 使用トークン/制限 (%) | `3.7k/88k (4%)` |
| ⏰ 時刻 | リセット時刻 (残り時間) | `10:00PM (4h 54m)` |
| [ID:xxxx] | セッションID（短縮） | `[ID:7711]` |
| Dir: xxx | 現在のディレクトリ | `Dir: .claude` |
| Branch: xxx | Gitブランチ | `Branch: main` |

### 警告表示

- **⚠️ 黄色警告**: トークン使用量が80%以上
- **🔴 赤色警告**: トークン使用量が95%以上

## トラブルシューティング

### よくある問題

#### 1. ステータスラインが表示されない

**確認事項:**
```bash
# スクリプトが実行可能か確認
ls -la ~/.claude/scripts/statusline/custom-statusline.sh

# 実行権限を付与
chmod +x ~/.claude/scripts/statusline/custom-statusline.sh

# 設定ファイルの確認
ls -la ~/.claude/config/statusline-config.json
```

**手動テスト:**
```bash
echo '{"model":{"display_name":"Test"},"workspace":{"current_dir":"/test"}}' | \
  ~/.claude/scripts/statusline/custom-statusline.sh
```

#### 2. プランが正しく読み込まれない

**設定の確認:**
```bash
# シンボリックリンクの確認
readlink ~/.claude/config/statusline-config.json

# プランファイルの内容確認
cat ~/.claude/config/plans/max5.json
```

**手動でリンク修正:**
```bash
ln -sf ~/.claude/config/plans/max5.json ~/.claude/config/statusline-config.json
```

#### 3. ccusageコマンドエラー

**依存関係の確認:**
```bash
# ccusageのインストール確認
which ccusage

# インストール（必要な場合）
npm install -g ccusage
```

#### 4. jqコマンドエラー

**jqのインストール:**
```bash
# macOS
brew install jq

# Ubuntu/Debian
sudo apt-get install jq
```

### デバッグモード

設定やスクリプトの動作確認：

```bash
# 現在の設定確認
cat ~/.claude/config/statusline-config.json

# 環境変数確認
echo $CLAUDE_PLAN

# ccusageの出力確認
ccusage blocks --active --json

# プランファイル一覧
ls -la ~/.claude/config/plans/
```

## エイリアス設定（推奨）

以下を`~/.zshrc`または`~/.bashrc`に追加すると便利です：

```bash
# Claude Code ステータスライン管理
alias claude-plan='~/.claude/scripts/statusline/setup-statusline.sh'
alias claude-status='cat ~/.claude/config/statusline-config.json | jq .'
alias claude-usage='ccusage blocks --active --json | jq .'
```

設定後の使用方法：
```bash
# プラン変更
claude-plan

# 現在の設定確認
claude-status

# 使用量確認
claude-usage
```

## カスタマイズ

### 独自プランの追加

1. **新しいプランファイル作成**
   ```bash
   cat > ~/.claude/config/plans/custom.json << EOF
   {
     "plan": "custom",
     "token_limit": 50000,
     "cost_limit": 25,
     "plan_display": "CUSTOM",
     "description": "Custom plan",
     "source": "user-defined"
   }
   EOF
   ```

2. **setup-statusline.shに選択肢追加**
   - スクリプトを編集して新しいプランを追加

### 表示項目のカスタマイズ

`custom-statusline.sh`を編集して、表示項目を追加・削除・変更できます：

```bash
# カスタム項目の例
CUSTOM_INFO="$(uptime | awk '{print $3}' | sed 's/,//')"
echo "🤖 $MODEL [$PLAN_DISPLAY] | ⏱️ $CUSTOM_INFO | ..."
```

## 更新とメンテナンス

### 設定ファイルの更新

新しいプラン情報が利用可能になった場合：

1. **プランファイルの更新**
   ```bash
   # 参照元から最新情報を取得
   # 手動でプランファイルを更新
   ```

2. **バックアップの作成**
   ```bash
   cp -r ~/.claude/config/plans ~/.claude/config/plans.backup.$(date +%Y%m%d)
   ```

### ログの確認

使用状況の記録（設定済みの場合）：
```bash
# セッションログの確認
~/.claude/scripts/claude-logs list --today

# プロンプト履歴の確認
~/.claude/scripts/claude-logs prompts --today
```

## サポート

- **Issue報告**: [Claude Code Issues](https://github.com/anthropics/claude-code/issues)
- **参照元**: [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)
- **公式ドキュメント**: [Anthropic Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)

---

*最終更新: 2025年9月*