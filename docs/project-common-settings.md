# 全プロジェクト共通設定ガイド

このドキュメントでは、Claude Codeプロジェクトで共通して必要な設定について説明します。

## settings.local.json の設定

各プロジェクトの `.claude/settings.local.json` ファイルに以下の設定を追加することで、セッション管理とログ機能が有効になります。

### 必須フック設定

```json
{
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

## 各フックの役割

### SessionStart
- **目的**: セッション開始時にセッションIDを記録
- **用途**: ステータスライン表示、複数セッションの識別
- **実行タイミング**: Claude Codeセッション開始時（1回のみ）

### UserPromptSubmit
- **目的**: ユーザーのプロンプトを記録
- **用途**: プロンプト履歴の保存、後から参照可能
- **実行タイミング**: ユーザーがプロンプトを送信するたび

### PreToolUse / PostToolUse
- **目的**: ツール使用の前後でログを記録
- **用途**: デバッグ、監査、使用統計
- **実行タイミング**: 各ツール実行の前後

## 設定時の注意事項

### 既存設定との統合
既にプロジェクトに `settings.local.json` がある場合は、既存の設定を保持しつつ、上記のフック設定を追加してください。

例：既存のLinter設定がある場合
```json
{
  "hooks": {
    // 既存のLinter設定
    "PostToolUse": [{
      "matcher": "Edit",
      "hooks": [{
        "type": "command",
        "command": "npm run lint"
      }]
    }],
    // ここに共通設定を追加
    "SessionStart": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/session-start-handler.sh"
      }]
    }]
    // ... 他のフック設定も同様に追加
  }
}
```

### グローバル設定との関係
- グローバル設定（`~/.claude/settings.json`）はプロジェクト設定で上書きされます
- プロジェクトに `settings.local.json` がある場合、グローバルのフック設定は適用されません
- そのため、各プロジェクトで明示的にフック設定を追加する必要があります

## ログの確認方法

設定が正しく動作しているか確認するには、`claude-logs` コマンドを使用します：

```bash
# 今日のセッション一覧
claude-logs list --today

# 現在のセッション確認
claude-logs active

# プロンプト履歴確認
claude-logs prompts --session [セッションID]

# 日別統計
claude-logs stats --daily
```

## トラブルシューティング

### セッションIDが表示されない
1. SessionStartフックが正しく設定されているか確認
2. `~/.claude/runtime/sessions/current` ファイルの存在を確認
3. Claude Codeを再起動

### ログが記録されない
1. 各フックスクリプトが存在するか確認：
   ```bash
   ls -la ~/.claude/scripts/
   ```
2. スクリプトに実行権限があるか確認：
   ```bash
   chmod +x ~/.claude/scripts/*.sh
   ```

### 設定が反映されない
1. JSONの構文エラーがないか確認
2. Claude Codeを再起動
3. `settings.local.json` のパスが正しいか確認（`.claude/settings.local.json`）

## 関連ドキュメント

- [ログシステム全体の説明](logging-system.md)
- [Hooks機能の詳細](hooks.md)
- [ステータスライン設定](status.md)