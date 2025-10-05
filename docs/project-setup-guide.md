# Claude Code プロジェクト設定ガイド

このガイドでは、各プロジェクトでClaude Codeを適切に設定する方法を説明します。

## 目次

1. [クイックスタート](#クイックスタート)
2. [Output Style設定](#output-style設定)
3. [Hooks設定の統合](#hooks設定の統合)
4. [設定の優先順位](#設定の優先順位)
5. [トラブルシューティング](#トラブルシューティング)

## クイックスタート

### 新規プロジェクトの設定

新規プロジェクトでClaude Codeの全機能を有効にする最速の方法：

```bash
# 1. プロジェクトディレクトリに移動
cd /path/to/your/project

# 2. .claudeディレクトリ作成
mkdir -p .claude

# 3. テンプレート設定をコピー
cp ~/.claude/templates/project-settings.json .claude/settings.local.json
```

これで以下が自動的に有効になります：
- Claude Code運用3箇条の表示
- セッション管理とログ記録

### 既存プロジェクトの設定

既存プロジェクトには2つの選択肢があります：

#### 選択肢1: コマンドによる簡単設定（Output Styleのみ）

Claude Code内で以下のコマンドを実行：
```
/output-style claude-operation-rules
```

#### 選択肢2: 完全な機能を有効化

既存の`.claude/settings.local.json`がある場合、以下の内容をマージ：

```json
{
  "outputStyle": "claude-operation-rules",
  "hooks": {
    "SessionStart": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/session-start-handler.sh"
      }]
    }],
    "UserPromptSubmit": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/prompt-logger.sh"
      }]
    }],
    "PreToolUse": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/date-session-logger.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/date-session-logger.sh"
      }]
    }]
  }
}
```

## Output Style設定

### Claude Code運用3箇条とは

毎回の応答冒頭に以下の3箇条が表示されます：

1. **第1条：グローバルルール参照**  
   ~/.claude/CLAUDE.mdは全プロジェクト共通ルール

2. **第2条：機能実装時のドキュメント参照**  
   カスタムコマンド、サブエージェント等の作成時はCLAUDE.md参照

3. **第3条：複数案検討と説明義務**  
   提案時は3つ以上の選択肢を検討し比較説明

### 適用方法

#### 方法1: コマンド実行（推奨）
```
/output-style claude-operation-rules
```

#### 方法2: 設定ファイル編集
`.claude/settings.local.json`に追加：
```json
{
  "outputStyle": "claude-operation-rules"
}
```

### 動作確認

設定後、新しいメッセージを送信して3箇条が表示されることを確認してください。

## Hooks設定の統合

### 重要な注意事項

**プロジェクトに既存のHooks設定がある場合、グローバル設定は完全に上書きされます。**

これは、プロジェクトのLinter設定などが残っている場合、セッション管理機能が動作しなくなることを意味します。

### 必須Hooks一覧

セッション管理とログ機能を使用する場合、以下のHooksが必要です：

| Hook名 | 用途 | 必須度 |
|--------|------|--------|
| SessionStart | セッションID管理、プロジェクトメタデータ作成 | 必須 |
| UserPromptSubmit | プロンプト履歴の記録 | 推奨 |
| PreToolUse | ツール使用前のログ記録 | 推奨 |
| PostToolUse | ツール使用後のログ記録 | 推奨 |

### 既存設定との統合例

既存のLinter設定を保持しながらセッション管理を追加する例：

```json
{
  "outputStyle": "claude-operation-rules",
  "hooks": {
    "SessionStart": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/session-start-handler.sh"
      }]
    }],
    "UserPromptSubmit": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/prompt-logger.sh"
      }]
    }],
    "PreToolUse": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/date-session-logger.sh"
      }]
    }],
    "PostToolUse": [
      {
        "matcher": "(.*)",
        "hooks": [{
          "type": "command",
          "command": "bash ~/.claude/scripts/date-session-logger.sh"
        }]
      },
      {
        "matcher": "Edit",
        "hooks": [{
          "type": "linter",
          "command": "your-linter-command"
        }]
      }
    ]
  }
}
```

## 設定の優先順位

Claude Codeは以下の優先順位で設定を読み込みます：

1. **プロジェクトの`.claude/settings.local.json`**（最優先）
   - プロジェクト固有の個人設定
   - gitignoreされる

2. **プロジェクトの`.claude/settings.json`**
   - プロジェクトチーム共有設定
   - リポジトリにコミット可能

3. **グローバルの`~/.claude/settings.local.json`**
   - 全プロジェクトのデフォルト個人設定

4. **グローバルの`~/.claude/settings.json`**（最低優先）
   - システム全体の基本設定

### 重要なポイント

- 上位の設定は下位の設定を**完全に上書き**します（マージではない）
- Hooks設定は特に注意が必要（部分的な追加ができない）
- Output Style設定は単一の値なので上書きの影響は小さい

## トラブルシューティング

### Q: 3箇条が表示されない

**原因と対処法：**

1. **セッション再起動が必要**
   - Claude Codeを完全に終了して再起動
   - `exit`コマンドまたは`Ctrl+C`で終了

2. **設定ファイルの構文エラー**
   ```bash
   # JSON構文チェック
   cat .claude/settings.local.json | python -m json.tool
   ```

3. **Output Styleファイルが存在しない**
   ```bash
   # ファイル存在確認
   ls -la ~/.claude/output-styles/claude-operation-rules.md
   ```

### Q: ログが記録されない

**原因と対処法：**

1. **Hooks設定が上書きされている**
   - `.claude/settings.local.json`のhooks設定を確認
   - 必須Hooksがすべて含まれているか確認

2. **スクリプトの実行権限**
   ```bash
   # 実行権限確認
   ls -la ~/.claude/scripts/*.sh
   
   # 権限付与が必要な場合
   chmod +x ~/.claude/scripts/*.sh
   ```

3. **セッションIDが生成されていない**
   - SessionStartフックが正しく設定されているか確認
   - `~/.claude/runtime/sessions/`にファイルが作成されているか確認

### Q: 既存の設定と競合する

**対処法：**

1. 既存設定をバックアップ
   ```bash
   cp .claude/settings.local.json .claude/settings.local.json.backup
   ```

2. テンプレートから必要な部分のみコピー
   - Output Style設定のみ追加
   - 必要なHooksのみ追加

3. 段階的に機能を有効化
   - まずOutput Styleのみ
   - 次にSessionStartフック
   - 最後にログ用フック

### Q: グローバル設定が効かない

**原因：**
プロジェクトに`.claude/settings.local.json`が存在すると、グローバル設定は無視されます。

**対処法：**
- プロジェクト設定を削除するか
- プロジェクト設定に必要な内容を追加

## 関連ドキュメント

詳細な情報は以下のドキュメントを参照してください：

- [CLAUDE.md](~/.claude/CLAUDE.md) - Claude Code共通ルール管理
- [Output Styles詳細](~/.claude/docs/output-styles.md) - Output Style機能の完全ガイド
- [ログシステム](~/.claude/docs/logging-system.md) - セッション管理とログの仕組み
- [Hooks機能](~/.claude/.claude/hooks/CLAUDE.md) - フック機能の詳細説明

## サポート

問題が解決しない場合は、以下を確認してください：

1. 最新のClaude Codeバージョンを使用しているか
2. `claude-logs`コマンドでログを確認
3. GitHubのissuesで既知の問題を検索