# Claude Code ログシステム仕組み解説

## 概要

Claude Codeのログシステムは、セッション管理、ツール使用履歴、プロンプト履歴を自動的に記録するシステムです。フックベースの透明な記録により、作業履歴の追跡、デバッグ、パフォーマンス分析、セッション間の引き継ぎが可能になります。

### 主要コンポーネント
1. **session-start-handler.sh** - セッション開始時のメタデータ作成とID管理
2. **date-session-logger.sh** - ツール使用履歴の詳細記録
3. **prompt-logger.sh** - ユーザープロンプトの完全履歴
4. **claude-logs** - ログ検索・分析・管理コマンドラインツール

## アーキテクチャ

### フックベースの動作原理

```
Claude Code セッション開始
    ↓
SessionStart → session-start-handler.sh
    ↓ (セッションメタデータ作成、ID管理)
ユーザープロンプト送信
    ↓
UserPromptSubmit → prompt-logger.sh
    ↓ (プロンプト履歴記録)
ツール実行開始
    ↓
PreToolUse → date-session-logger.sh
    ↓ (実行開始ログ、パラメータ記録)
ツール実行完了
    ↓
PostToolUse → date-session-logger.sh
    ↓ (実行結果ログ、統計更新)
```

### イベント処理フロー

#### セッション初期化
```
SessionStart イベント
    ↓
セッションID抽出（8文字に短縮）
    ↓
プロジェクト情報収集（Git情報、作業ディレクトリ）
    ↓
ログディレクトリ構造作成
    ↓
メタデータファイル初期化
    ↓
by-sessionシンボリックリンク作成
```

#### ツール実行記録
```
PreToolUse → 実行開始記録
    ↓
一意のコマンドID生成
    ↓
ツール名・入力パラメータ記録
    ↓
PostToolUse → 実行結果記録
    ↓
同一コマンドIDで結果紐付け
    ↓
実行時間・成功/失敗記録
    ↓
統計情報更新
```

## ディレクトリ構造

### 基本構成

```
~/.claude/logs/
├── 2025-08/                    # 年月ディレクトリ（YYYY-MM）
│   ├── my-project/             # プロジェクト名ディレクトリ
│   │   ├── 14-ae66f123/       # 日-セッションID（DD-sessionID）
│   │   │   ├── 00-session-info.json      # セッションメタデータ
│   │   │   ├── 01-user-prompts.jsonl     # プロンプト履歴
│   │   │   ├── 02-tool-executions-001.jsonl  # ツール実行ログ（分割1）
│   │   │   ├── 02-tool-executions-002.jsonl  # ツール実行ログ（分割2）
│   │   │   └── .rotation_pending         # ローテーション待機フラグ
│   │   └── 15-bf77d456/       # 別日のセッション
│   ├── another-project/        # 別プロジェクト
│   └── unknown-project/        # プロジェクト不明のセッション
├── by-session/                 # セッションID直接アクセス用
│   ├── ae66f123 → ../2025-08/my-project/14-ae66f123/
│   ├── bf77d456 → ../2025-08/my-project/15-bf77d456/
│   └── ...
├── runtime/                    # 実行時一時ディレクトリ
│   └── sessions/
│       ├── session-12345       # プロセスID別セッション情報
│       └── current             # 最新セッションID
└── index.json                 # 全セッション索引（将来実装予定）
```

### ファイル命名規則

#### ディレクトリ命名
- **年月**: `YYYY-MM` 形式（例: `2025-08`）
- **プロジェクト**: Gitリポジトリ名またはディレクトリ名（特殊文字は`-`に変換）
- **セッション**: `DD-sessionID` 形式（例: `14-ae66f123`）

#### ファイル命名
- **セッション情報**: `00-session-info.json`
- **プロンプト履歴**: `01-user-prompts.jsonl`
- **ツール実行ログ**: `02-tool-executions-XXX.jsonl`（XXXは001から開始する連番）

#### 自動ローテーション
- ツール実行ログは500行で自動分割
- 新しいpartファイルを自動作成
- `.rotation_pending`フラグでローテーション状態管理

## ログファイル形式

### 00-session-info.json（セッションメタデータ）

#### 構造例
```json
{
  "session_id": "ae66f123",
  "full_session_id": "ae66f123-4567-89ab-cdef-0123456789ab",
  "project": {
    "name": "my-project",
    "path": "/Users/user/projects/my-project",
    "type": "git",
    "git": {
      "branch": "main",
      "commit": "abc123",
      "remote": "git@github.com:user/my-project.git"
    }
  },
  "environment": {
    "claude_model": "opus-4-1",
    "plan": "MAX5",
    "platform": "Darwin",
    "working_dir": "/Users/user/projects/my-project"
  },
  "timing": {
    "start": "2025-08-14T10:30:00Z",
    "end": null,
    "duration_minutes": null
  },
  "statistics": {
    "tools_used": 42,
    "prompts_count": 15,
    "last_prompt_at": "2025-08-14T12:45:00Z",
    "tokens_used": null,
    "files_modified": null
  }
}
```

#### 主要フィールド
- **session_id**: 表示用短縮ID（8文字）
- **project.type**: `git`（Gitリポジトリ）または`local`（ローカルディレクトリ）
- **environment.plan**: 契約プラン（MAX5、MAX20、Pro等）
- **statistics**: セッション中の各種統計情報

### 01-user-prompts.jsonl（プロンプト履歴）

#### JSONL形式（1行1JSON）
```json
{"timestamp": "2025-08-14T10:30:15.123Z", "session_id": "ae66f123", "project": "my-project", "working_dir": "/path/to/project", "prompt": "新しい機能を実装して", "prompt_length": 8}
{"timestamp": "2025-08-14T10:35:22.456Z", "session_id": "ae66f123", "project": "my-project", "working_dir": "/path/to/project", "prompt": "テストも書いてください", "prompt_length": 11}
{"timestamp": "2025-08-14T10:40:33.789Z", "session_id": "ae66f123", "project": "my-project", "working_dir": "/path/to/project", "prompt": "/think この実装のアーキテクチャを検討したい", "prompt_length": 26}
```

#### フィールド説明
- **timestamp**: ISO 8601形式のUTCタイムスタンプ
- **prompt**: プロンプトの完全なテキスト（平文保存）
- **prompt_length**: プロンプトの文字数

### 02-tool-executions-XXX.jsonl（ツール実行履歴）

#### 実行開始ログ（PreToolUse）
```json
{
  "timestamp": "2025-08-14T10:30:16.789Z",
  "session_id": "ae66f123",
  "tool": "Read",
  "event": "start",
  "input": {
    "file_path": "/path/to/file.js",
    "limit": 100
  },
  "cmd_id": "2025-08-14T10:30:16.789Z_12345678"
}
```

#### 実行完了ログ（PostToolUse）
```json
{
  "timestamp": "2025-08-14T10:30:16.891Z",
  "session_id": "ae66f123",
  "tool": "Read",
  "event": "end",
  "execution_ms": 102,
  "success": true,
  "output_preview": "const express = require('express');\nconst app = express();\n\napp.get('/', (req, res) => {\n  res.s...",
  "error": null,
  "cmd_id": "2025-08-14T10:30:16.789Z_12345678"
}
```

#### フィールド説明
- **cmd_id**: start/endイベントを紐付ける一意ID（timestamp + hash）
- **execution_ms**: ツール実行時間（ミリ秒）
- **output_preview**: 出力の先頭100文字（大きなデータの場合）
- **error**: エラー情報（エラー時のみ）

## フック設定

### 必要なフック

#### SessionStart
- **目的**: セッション開始時のメタデータ作成とID管理
- **実行スクリプト**: `session-start-handler.sh`

#### UserPromptSubmit
- **目的**: ユーザープロンプトの履歴記録
- **実行スクリプト**: `prompt-logger.sh`

#### PreToolUse/PostToolUse
- **目的**: ツール実行の開始/完了記録
- **実行スクリプト**: `date-session-logger.sh`

### 設定方法

#### グローバル設定（~/.claude/settings.json）
```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "(.*)",
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/session-start-handler.sh"
      }]
    }]
  }
}
```

#### プロジェクト設定（.claude/settings.local.json）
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

### 設定の重要なポイント
- プロジェクト設定（settings.local.json）はグローバル設定を上書き
- プロジェクトにhooks設定がある場合、全てのフックを明示的に定義する必要
- `"(.*)"`でAll匹配、特定ツールのみログ取得する場合は具体的なパターンを指定

## スクリプト動作原理

### session-start-handler.sh の動作

#### 主要処理
1. **入力処理**: Claude CodeからのSessionStartイベントJSON読み取り
2. **ID管理**: session_idの抽出と8文字への短縮
3. **プロジェクト情報収集**: Git情報（branch、commit、remote）と作業ディレクトリの取得
4. **プロセス管理**: Claude CodeプロセスのPID特定と競合回避
5. **構造作成**: ログディレクトリとシンボリックリンクの設定
6. **メタデータ初期化**: セッション情報ファイルの作成

#### セッションID管理
- 完全セッションIDから先頭8文字を抽出
- プロセスPID別のセッション情報ファイル作成
- 複数セッション間の競合回避機構

### date-session-logger.sh の動作

#### 主要処理
1. **イベント判定**: PreToolUse/PostToolUseイベントの識別
2. **コマンドID生成**: timestamp + hashによる一意ID作成
3. **ログ記録**: start/endイベントのJSONL記録
4. **ファイル管理**: 500行での自動ローテーション
5. **統計更新**: セッションメタデータの更新

#### 自動ローテーション機構
- 現在のpartファイルの行数監視
- 500行到達時の新ファイル自動作成
- `.rotation_pending`フラグによる状態管理

### prompt-logger.sh の動作

#### 主要処理
1. **プロンプト処理**: UserPromptSubmitイベントからの内容抽出
2. **メタデータ付与**: timestamp、project、lengthの自動付与
3. **JSONL記録**: プロンプト履歴の追記
4. **統計更新**: プロンプト数と最終時刻の記録

#### データ保存
- プロンプト内容の完全保存（平文）
- 文字数の自動計算
- セッション統計への反映

## claude-logsコマンド

### 主要機能

#### セッション管理
- **list**: セッション一覧表示（日付、プロジェクト別）
- **show**: セッション詳細情報と統計
- **active**: アクティブセッションの確認

#### 検索機能
- **search**: ツール使用履歴の検索
- **prompts**: プロンプト履歴の検索と表示
- **stats**: 統計情報の表示（日別、週別、プロジェクト別）

#### 監視機能
- **tail**: リアルタイムログ監視
- **follow**: 特定セッションの追跡

#### 管理機能
- **clean**: 古いログの削除
- **size**: ログサイズの確認
- **export**: ログデータのエクスポート

### インストール方法
```bash
# PATHに追加（.zshrcまたは.bashrcに追記）
export PATH="$HOME/.claude/scripts:$PATH"
```

### 基本的な使用パターン
```bash
# 今日のセッション確認
claude-logs list --today

# 特定セッションの詳細
claude-logs show ae66

# エラー検索
claude-logs search "\"success\": false"

# プロンプト履歴
claude-logs prompts --session ae66

# 統計表示
claude-logs stats --daily
```

## 実装仕様

### JSON処理
- 全てのログファイルはUTF-8エンコードのJSON/JSONL形式
- jqコマンドによるJSON操作（依存関係）
- エラー処理とフォールバック機構

### タイムスタンプ管理
- ISO 8601形式のUTCタイムスタンプ使用
- ミリ秒精度でのイベント記録
- タイムゾーン非依存の設計

### ファイルシステム
- シンボリックリンクによる高速アクセス
- 階層構造による効率的な管理
- 自動ローテーションによるファイルサイズ制御

### セキュリティ考慮
- プロンプト内容は平文保存（暗号化なし）
- ファイル権限による基本的なアクセス制御
- 機密情報取り扱いに関する注意事項