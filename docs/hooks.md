# Claude Code Hooks

このディレクトリには、Claude Codeの動作を拡張・カスタマイズするためのフックスクリプトが格納されています。フックを使用することで、ツールの実行前後やユーザーインタラクションのタイミングで自動的に処理を実行できます。

## Hooks機能とは

Claude Codeのフック機能は、特定のイベントが発生した際に自動的にスクリプトやコマンドを実行する仕組みです。これにより、ログ記録、検証、通知、自動修正など様々な拡張機能を実装できます。

### 主な特徴
- **イベント駆動**: ツール実行やユーザー操作をトリガーとして動作
- **柔軟な設定**: JSONベースの設定で簡単にカスタマイズ可能
- **スクリプト連携**: Bashスクリプトや任意のコマンドを実行
- **データ受け渡し**: JSON形式でClaude Codeとデータをやり取り

## Hook イベントタイプ

### 1. PreToolUse
ツール実行前に発生するイベント。入力検証やログ記録に使用。

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Edit",
  "tool_input": { ... },
  "session_id": "abc123..."
}
```

### 2. PostToolUse
ツール実行後に発生するイベント。結果の検証や後処理に使用。

```json
{
  "hook_event_name": "PostToolUse",
  "tool_name": "Edit",
  "tool_input": { ... },
  "tool_output": { ... },
  "execution_time_ms": 123,
  "success": true,
  "session_id": "abc123..."
}
```

### 3. UserPromptSubmit
ユーザーがプロンプトを送信した際に発生。入力の前処理や検証に使用。

```json
{
  "hook_event_name": "UserPromptSubmit",
  "prompt": "ユーザーの入力内容",
  "session_id": "abc123..."
}
```

### 4. Notification
システム通知が発生した際のイベント。カスタム通知処理に使用。

```json
{
  "hook_event_name": "Notification",
  "notification_type": "info",
  "message": "通知内容",
  "session_id": "abc123..."
}
```

### 5. Stop
Claude Codeが応答を完了した際に発生。後処理やクリーンアップに使用。

```json
{
  "hook_event_name": "Stop",
  "session_id": "abc123..."
}
```

### 6. SessionStart
新しいセッションが開始された際に発生。初期化処理に使用。

```json
{
  "hook_event_name": "SessionStart",
  "session_id": "abc123...",
  "timestamp": "2025-01-12T12:00:00Z"
}
```

## 設定ファイル構造

フックは `.claude/settings.local.json` または `~/.claude/settings.json` で設定します。

### 基本的な構造

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash /path/to/script.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "(.*)",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Tool executed: ${tool_name}'"
          }
        ]
      }
    ]
  }
}
```

### Matcher パターン

matcherフィールドは正規表現をサポートします：

```json
{
  "matcher": "Edit",              // 単一ツール
  "matcher": "Edit|Write",         // 複数ツール（OR）
  "matcher": "(Edit|Write|MultiEdit)", // グループ化
  "matcher": ".*",                 // すべてのツール
  "matcher": "mcp__.*",           // MCPツール
}
```

### 複数フックの設定

同一イベントに複数のフックを設定可能：

```json
{
  "PostToolUse": [
    {
      "matcher": "Edit",
      "hooks": [
        {
          "type": "command",
          "command": "bash .claude/hooks/validate.sh"
        },
        {
          "type": "command",
          "command": "bash .claude/hooks/log.sh"
        }
      ]
    }
  ]
}
```

## Hook スクリプトの作成方法

### 1. 基本的なスクリプト構造

```bash
#!/bin/bash

# JSON入力を読み取る
input_json=$(cat)

# jqで必要な情報を抽出
tool_name=$(echo "$input_json" | jq -r '.tool_name')
session_id=$(echo "$input_json" | jq -r '.session_id')

# 処理を実行
echo "Processing tool: $tool_name" >&2

# 終了コード
# 0: 成功（続行）
# 1: エラー（続行）
# 2: ブロック（ツール実行を中止）
exit 0
```

### 2. 出力とメッセージ

```bash
#!/bin/bash

# 標準エラー出力はユーザーに表示される
echo "ユーザーへのメッセージ" >&2

# 標準出力はClaude Codeに返される（JSON形式推奨）
echo '{"status": "ok", "data": "processed"}'

exit 0
```

### 3. ツール実行のブロック

```bash
#!/bin/bash

input_json=$(cat)
file_path=$(echo "$input_json" | jq -r '.tool_input.file_path')

# 特定条件でツール実行をブロック
if [[ "$file_path" == *"/sensitive/"* ]]; then
    echo "エラー: センシティブなファイルへのアクセスは禁止されています" >&2
    exit 2  # exit 2 でツール実行をブロック
fi

exit 0
```

## ベストプラクティス

### 1. セキュリティ
- **絶対パスを使用**: スクリプトパスは絶対パスで指定
- **入力検証**: JSON入力を適切に検証
- **権限管理**: スクリプトの実行権限を適切に設定
- **危険コマンドのブロック**: rm -rf等の破壊的コマンドを検出・ブロック

### 2. パフォーマンス
- **軽量な処理**: フックは頻繁に実行されるため高速化を心がける
- **非同期処理**: 重い処理はバックグラウンドで実行
- **キャッシュ活用**: 繰り返し処理される結果はキャッシュ

### 3. エラーハンドリング
- **適切な終了コード**: 0（成功）、1（エラー）、2（ブロック）を使い分け
- **明確なエラーメッセージ**: ユーザーに分かりやすいメッセージを表示
- **ログ記録**: デバッグのため詳細なログを記録

### 4. メンテナンス
- **モジュール化**: 機能ごとにスクリプトを分割
- **ドキュメント化**: 各スクリプトの目的と使用方法を明記
- **バージョン管理**: スクリプトの変更履歴を管理

## デバッグ方法

### 1. フック実行の確認

```bash
# 設定ファイルの確認
cat .claude/settings.local.json | jq '.hooks'

# スクリプトの直接実行テスト
echo '{"tool_name": "Edit", "session_id": "test123"}' | bash .claude/hooks/your-hook.sh
```

### 2. ログの確認

```bash
# ログディレクトリの確認
ls -la .claude/logs/

# 最新のログを確認
find .claude/logs -name "*.jsonl" -type f -exec ls -t {} + | head -1 | xargs tail -f
```

### 3. 設定の検証

```bash
# JSON構文の検証
jq '.' .claude/settings.local.json > /dev/null && echo "Valid JSON" || echo "Invalid JSON"

# フック設定の確認
jq '.hooks | keys' .claude/settings.local.json
```

## トラブルシューティング

### よくある問題と解決方法

#### 1. フックが実行されない
- **原因**: matcher パターンが正しくない
- **解決**: 正規表現を確認し、シンプルなパターンから試す

```json
// 動作しない例
"matcher": "^Edit$"  

// 動作する例
"matcher": "Edit"
```

#### 2. スクリプトエラー
- **原因**: 実行権限がない、パスが間違っている
- **解決**: 

```bash
# 実行権限を付与
chmod +x .claude/hooks/your-script.sh

# 絶対パスを確認
pwd
realpath .claude/hooks/your-script.sh
```

#### 3. JSON解析エラー
- **原因**: jqコマンドのパス指定ミス
- **解決**: 

```bash
# デバッグ用にJSONを出力
input_json=$(cat)
echo "$input_json" | jq '.' >&2

# 安全なデフォルト値を使用
tool_name=$(echo "$input_json" | jq -r '.tool_name // "unknown"')
```

#### 4. ツールがブロックされる
- **原因**: exit 2 が意図せず実行されている
- **解決**: 終了コードを確認

```bash
# デバッグメッセージを追加
echo "Debug: Exiting with code 0" >&2
exit 0
```

## 設定変更時の注意事項

### 重要: 再起動が必要

`.claude/settings.local.json` のフック設定を変更した場合、**必ずClaude Codeの再起動が必要**です：

1. 設定ファイルを編集
2. Claude Codeを終了（`exit`コマンド）
3. Claude Codeを再起動
4. 新しい設定でテストを実施

再起動しないと古い設定で動作し続けるため、問題の切り分けが困難になります。

## まとめ

Claude Codeのフック機能を活用することで：
- **自動化**: 繰り返し作業の自動実行
- **品質管理**: コード品質の自動チェック
- **監視**: ツール実行の詳細なログ記録
- **セキュリティ**: 危険な操作の防止
- **カスタマイズ**: プロジェクト固有の要件への対応

が実現できます。まずはシンプルなログ記録から始め、段階的に高度な機能を追加していくことを推奨します。