# Claude Code ステータスライン機能

Claude Codeのステータスライン機能は、ターミナルのプロンプト（PS1）機能と類似した、カスタマイズ可能な情報表示機能です。Claude Codeインターフェイスの下部に表示され、現在のセッションに関するコンテキスト情報を提供します。

## 概要と目的

### 主な機能
- 現在のモデル名の表示
- 作業ディレクトリの表示
- Gitブランチ情報の表示
- プロジェクト状態の可視化
- セッション情報の追跡
- カスタムスクリプトによる柔軟な表示制御

### 動作原理
- ステータスラインは会話メッセージの更新時に更新される
- 更新頻度は最大300msに1回
- スクリプトからのstdoutの最初の行がステータスラインテキストとなる
- ANSIカラーコードによるスタイリングが可能
- Claude CodeがJSON形式でセッション情報をstdinに渡す

## 設定方法

### 設定ファイルの場所
- **ユーザー設定**: `~/.claude/settings.json`
- **プロジェクト設定**: `.claude/settings.json`
- **ローカル設定**: `.claude/settings.local.json`

### 基本的な設定構文

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/scripts/statusline/custom-statusline.sh",
    "padding": 0
  }
}
```

### インタラクティブな設定

```bash
# ステータスライン機能を呼び出し
/statusline

# 特定の表示を指定
/statusline show the model name in orange
```

## 利用可能な変数

Claude Codeからスクリプトに渡されるJSON構造：

```json
{
  "hook_event_name": "Status",
  "session_id": "abc123...",
  "transcript_path": "/path/to/transcript.json",
  "cwd": "/current/working/directory",
  "model": {
    "id": "claude-opus-4-1",
    "display_name": "Opus"
  },
  "workspace": {
    "current_dir": "/current/working/directory",
    "project_dir": "/original/project/directory"
  }
}
```

### 主要な変数
- `session_id`: セッションの一意識別子
- `model.display_name`: モデルの表示名
- `model.id`: モデルの完全な識別子
- `workspace.current_dir`: 現在の作業ディレクトリ
- `workspace.project_dir`: 元のプロジェクトディレクトリ
- `cwd`: 現在の作業ディレクトリ（workspace.current_dirと同じ）

## スクリプト実装例

### 1. シンプルなステータスライン（Bash）

```bash
#!/bin/bash
# ~/.claude/scripts/simple-statusline.sh

# JSON入力をstdinから読み取り
input=$(cat)

# jqを使用して値を抽出
MODEL_DISPLAY=$(echo "$input" | jq -r '.model.display_name')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')

# ステータスライン表示
echo "[$MODEL_DISPLAY] 📁 ${CURRENT_DIR##*/}"
```

### 2. Git対応ステータスライン（Bash）

```bash
#!/bin/bash
# ~/.claude/scripts/git-statusline.sh

input=$(cat)

MODEL_DISPLAY=$(echo "$input" | jq -r '.model.display_name')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')

# Gitブランチ情報を取得
GIT_BRANCH=""
if git rev-parse --git-dir > /dev/null 2>&1; then
    BRANCH=$(git branch --show-current 2>/dev/null)
    if [ -n "$BRANCH" ]; then
        GIT_BRANCH=" | 🌿 $BRANCH"
    fi
fi

echo "[$MODEL_DISPLAY] 📁 ${CURRENT_DIR##*/}$GIT_BRANCH"
```

### 3. 高機能ステータスライン（Bash）

```bash
#!/bin/bash
# ~/.claude/scripts/advanced-statusline.sh

input=$(cat)

# 基本情報を抽出
MODEL_DISPLAY=$(echo "$input" | jq -r '.model.display_name')
SESSION_ID=$(echo "$input" | jq -r '.session_id')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')

# セッションIDの短縮形（最後の4文字）
SHORT_SESSION_ID=${SESSION_ID: -4}

# Gitブランチ情報
GIT_BRANCH=""
if git rev-parse --git-dir > /dev/null 2>&1; then
    BRANCH=$(git branch --show-current 2>/dev/null)
    if [ -n "$BRANCH" ]; then
        GIT_BRANCH=" | 🌿 $BRANCH"
    fi
fi

# 時刻表示
CURRENT_TIME=$(date +"%H:%M")

echo "🤖 $MODEL_DISPLAY | 📁 ${CURRENT_DIR##*/}$GIT_BRANCH | ⏰ $CURRENT_TIME [ID:$SHORT_SESSION_ID]"
```

### 4. Python実装例

```python
#!/usr/bin/env python3
# ~/.claude/scripts/python-statusline.py

import json
import sys
import os
import subprocess
from datetime import datetime

# JSON入力をstdinから読み取り
try:
    data = json.load(sys.stdin)
except json.JSONDecodeError:
    print("Error: Invalid JSON input")
    sys.exit(1)

# 基本情報を抽出
model = data.get('model', {}).get('display_name', 'Unknown')
current_dir = os.path.basename(data.get('workspace', {}).get('current_dir', ''))
session_id = data.get('session_id', '')[:4]  # 最初の4文字

# Gitブランチ情報を取得
git_branch = ""
try:
    if os.path.exists('.git'):
        result = subprocess.run(['git', 'branch', '--show-current'], 
                              capture_output=True, text=True)
        if result.returncode == 0 and result.stdout.strip():
            git_branch = f" | 🌿 {result.stdout.strip()}"
except:
    pass

# 時刻表示
current_time = datetime.now().strftime("%H:%M")

# ステータスライン出力
print(f"🤖 {model} | 📁 {current_dir}{git_branch} | ⏰ {current_time} [ID:{session_id}]")
```

## カラーコード対応

ANSIカラーコードを使用してステータスラインに色を追加できます：

```bash
#!/bin/bash
# ~/.claude/scripts/colored-statusline.sh

input=$(cat)

MODEL_DISPLAY=$(echo "$input" | jq -r '.model.display_name')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')

# ANSIカラーコード定義
BLUE='\033[0;34m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${BLUE}🤖 $MODEL_DISPLAY${NC} | ${GREEN}📁 ${CURRENT_DIR##*/}${NC} | ${YELLOW}⏰ $(date +"%H:%M")${NC}"
```

## トラブルシューティング

### 一般的な問題と解決法

#### 1. ステータスラインが表示されない

**確認項目:**
- スクリプトが実行可能か確認
- スクリプトパスが正しいか確認
- JSONが正しく解析されているか確認

```bash
# 実行権限を付与
chmod +x ~/.claude/scripts/statusline/custom-statusline.sh

# 手動テスト
echo '{"model":{"display_name":"Test"},"workspace":{"current_dir":"/test"}}' | ~/.claude/scripts/statusline/custom-statusline.sh
```

#### 2. jqコマンドエラー

**解決方法:**
```bash
# jqのインストール確認
which jq || echo "jq is not installed"

# jqがない場合の代替処理
if ! command -v jq &> /dev/null; then
    echo "Error: jq is not installed" >&2
    exit 1
fi
```

#### 3. Git情報が表示されない

**確認項目:**
```bash
# Gitリポジトリかどうか確認
git rev-parse --git-dir > /dev/null 2>&1 && echo "Git repo" || echo "Not a Git repo"

# ブランチ名の取得テスト
git branch --show-current 2>/dev/null || echo "No current branch"
```

### デバッグ技術

```bash
#!/bin/bash
# デバッグ情報をログファイルに出力

LOG_FILE="$HOME/.claude/statusline.log"

# 受信したJSONをログに記録
echo "$(date): Input JSON: $input" >> "$LOG_FILE"

# エラー時のデバッグ情報
if [ $? -ne 0 ]; then
    echo "$(date): Error occurred" >> "$LOG_FILE"
fi
```

## ベストプラクティス

### 1. パフォーマンス最適化

- **軽量な処理**: ステータスラインは頻繁に更新されるため、重い処理は避ける
- **キャッシュ活用**: Git情報など変更頻度の低い情報はキャッシュを検討
- **外部コマンド最小化**: subprocessの呼び出しを最小限に抑える

### 2. 表示の工夫

- **絵文字活用**: 視覚的に分かりやすくするため絵文字を効果的に使用
- **色分け**: 重要度に応じてANSIカラーコードで色分け
- **簡潔性**: 1行に収まる長さに保つ

### 3. エラーハンドリング

```bash
# 安全なJSON解析
MODEL_DISPLAY=$(echo "$input" | jq -r '.model.display_name // "Unknown"')

# コマンド実行の安全化
GIT_BRANCH=""
if command -v git >/dev/null 2>&1 && git rev-parse --git-dir >/dev/null 2>&1; then
    BRANCH=$(git branch --show-current 2>/dev/null || echo "")
    [ -n "$BRANCH" ] && GIT_BRANCH=" | 🌿 $BRANCH"
fi
```

### 4. 設定の管理

```bash
# 設定ファイルからオプションを読み込み
CONFIG_FILE="$HOME/.claude/statusline.conf"
[ -f "$CONFIG_FILE" ] && source "$CONFIG_FILE"

# デフォルト値の設定
SHOW_TIME=${SHOW_TIME:-true}
SHOW_GIT=${SHOW_GIT:-true}
SHOW_SESSION_ID=${SHOW_SESSION_ID:-false}
```

## 関連ツールとリソース

### コミュニティツール

1. **pyccsl - Python Claude Code Status Line**
   - URL: https://github.com/wolfdenpublishing/pyccsl
   - Python実装のステータスライン

2. **ccusage - Claude Code使用量分析ツール**
   - URL: https://github.com/ryoppippi/ccusage
   - 使用量の統計表示

### 必要な依存関係

- **jq**: JSONパース用（Bash実装時）
- **git**: Git情報表示用
- **date**: 時刻表示用

```bash
# 依存関係のインストール（macOS）
brew install jq git

# 依存関係のインストール（Ubuntu/Debian）
sudo apt-get install jq git
```

## まとめ

Claude Codeのステータスライン機能を活用することで：

- **可視性向上**: 現在の作業状況を一目で把握
- **効率化**: プロジェクト情報への素早いアクセス
- **カスタマイズ**: 個人・チームのワークフローに合わせた表示
- **統合**: 他のツール（Git、時計など）との連携

が実現できます。まずはシンプルな実装から始めて、段階的に機能を追加していくことを推奨します。