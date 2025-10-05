# Claude Code カスタムコマンド仕様

Claude Codeのカスタムスラッシュコマンド機能の技術仕様書です。コマンド作成、フロントマター設定、引数処理について説明します。

## 基本仕様

### コマンドファイル形式
- **ファイル形式**: Markdown (.md)
- **命名**: コマンド名.md （例: `optimize.md` → `/optimize`）
- **エンコーディング**: UTF-8

### 配置場所と優先順位
1. **プロジェクトレベル**: `.claude/commands/` （チーム共有）
2. **グローバルレベル**: `~/.claude/commands/` （全プロジェクトで利用可能）

プロジェクトレベルがグローバルレベルより優先されます。

## フロントマター仕様

### 必須フィールド

| フィールド | 型 | 説明 |
|-----------|---|------|
| `description` | string | コマンドの簡潔な説明（必須） |
| `allowed-tools` | array | 使用可能なツールリスト（必須） |

### オプションフィールド

| フィールド | 型 | 説明 |
|-----------|---|------|
| `argument-hint` | string | 引数のヒント表示 |
| `model` | string | 特定モデル指定（通常不要） |

### フィールド記載順序（厳守）
1. `description`（必須）
2. `allowed-tools`（必須）
3. `argument-hint`（引数がある場合）
4. `model`（基本的に使用しない）

### 基本例
```markdown
---
description: コードの最適化提案
allowed-tools: ["Read", "Grep", "Edit"]
---
```

### 引数付き例
```markdown
---
description: ファイルの詳細分析
allowed-tools: ["Read", "Grep", "mcp__serena__*"]
argument-hint: [ファイルパス]
---
```

## コマンド作成

### 手動作成
```bash
# 基本コマンド
echo "コードを分析してください" > .claude/commands/analyze.md

# フロントマター付き
cat > .claude/commands/optimize.md << 'EOF'
---
description: パフォーマンス最適化
allowed-tools: ["Read", "Edit"]
---
このコードを最適化してください
EOF
```

### `/create-command` - 自動作成機能

対話的にカスタムコマンドを作成する機能です。

**使用方法**:
```bash
/create-command [コマンド名] [説明]
```

**処理フロー（Phase番号厳守）**:
- **Phase 1**: docs/commands.md読み込み（必須）
- **Phase 2**: ユーザー要求分析
- **Phase 3**: テンプレート選択
- **Phase 4**: フロントマター生成
- **Phase 5**: コマンドファイル作成
- **Phase 6**: 動作確認

## テンプレート仕様

### 利用可能テンプレート

| テンプレート | 用途 | 特徴 |
|------------|------|------|
| 基本 | シンプルなプロンプト | 引数なし、基本ツール |
| 引数付き | パラメータ化プロンプト | `$ARGUMENTS` 使用 |
| ファイル分析 | コード解析 | `@$ARGUMENTS` + serena連携 |
| Bash実行 | シェルコマンド実行 | `!コマンド` 形式 |
| 思考エージェント | 段階的分析 | sequential-thinking連携 |
| 段階的処理 | 複数Phase処理 | Phase階層構造 + 混合ツール |

### テンプレート詳細

#### 1. 基本テンプレート
```markdown
---
description: [コマンドの説明]
allowed-tools: ["Read", "Write", "Edit"]
---

[プロンプト内容]
```

#### 2. 引数付きテンプレート
```markdown
---
description: [コマンドの説明]
allowed-tools: ["Read", "Grep", "Edit"]
argument-hint: [引数のヒント]
---

[プロンプト内容]: $ARGUMENTS
```

#### 3. ファイル分析テンプレート
```markdown
---
description: ファイルの詳細分析
allowed-tools: ["Read", "Grep", "mcp__serena__*"]
argument-hint: [ファイルパス]
---

以下のファイルを分析してください：@$ARGUMENTS
```

#### 4. Bash実行テンプレート
```markdown
---
description: [コマンド実行と分析]
allowed-tools: ["Bash", "Read"]
---

![コマンド]

結果を分析してください。
```

#### 5. 思考エージェントテンプレート
```markdown
---
description: 段階的思考による問題解決
allowed-tools: ["mcp__sequential-thinking__*"]
---

以下について段階的に分析してください：$ARGUMENTS
```

#### 6. 段階的処理テンプレート
```markdown
---
description: 複数段階での処理実行
allowed-tools: ["Read", "Edit", "Bash"]
argument-hint: [処理対象]
---

# Phase 1: 初期化
## 環境設定
!echo "処理開始: $ARGUMENTS"

## ファイル確認
!ls -la "$ARGUMENTS"

# Phase 2: 主処理
## データ処理
対象: @$ARGUMENTS

## 結果出力
!echo "処理完了"
```

## 引数処理

### 引数記法

| 記法 | 用途 | 説明 |
|------|------|------|
| `$ARGUMENTS` | テキスト引数 | 引数をそのまま挿入 |
| `@$ARGUMENTS` | ファイル参照 | ファイルパスとして処理 |

### 使用例
```bash
# テキスト引数
/analyze "このコードの問題点"

# ファイル参照
/review src/main.js
```

## 高度な機能

### ネームスペース（サブディレクトリ）
```
.claude/commands/
├── debug/
│   ├── error-analysis.md → /debug/error-analysis
│   └── performance.md → /debug/performance
└── docs/
    └── generate-api.md → /docs/generate-api
```

### MCP連携
MCPサーバーのプロンプトは自動的にスラッシュコマンド化されます。
形式: `/mcp__<server-name>__<prompt-name>`

### ファイル参照機能
`@$ARGUMENTS` 記法でファイルパスを指定すると、ファイル内容が自動的に読み込まれます。

## ベストプラクティス

### 命名規則
- 短くて覚えやすい名前
- 機能を表す動詞を使用（analyze, optimize, test等）
- サブディレクトリで分類

### セキュリティ
- `allowed-tools`で必要最小限のツールに制限
- 機密情報を含むコマンドは避ける
- 破壊的操作には十分注意

### パフォーマンス
- 必要なツールのみを指定
- 大量データ処理時は適切な制限を設定

### Phase番号ルール
- **処理フローにはPhase番号を使用**: 複数ステップの処理を記載する際は必ずPhase番号で構造化
- **整数番号のみ使用**: Phase 1, Phase 2, Phase 3...（必ず整数）
- **小数番号は絶対禁止**: Phase 1.5, Phase 2.1, Phase 3.5等は構造的に不適切で混乱を招く
- **新Phase追加時**: 既存Phase番号の再割り当てまたはシステム全体の再構築を行う
- **違反の重大性**: 小数Phase番号の提案は即座に却下される最優先ルール

## ヘッダー階層規則

### 必須階層構造
カスタムコマンドファイルでは以下の階層を厳守してください：

- **Phase処理 = h1**: `# Phase 1: 初期化処理`
- **主要処理 = h2**: `## ファイル読み込み`
- **詳細処理 = h3**: `### 設定値の抽出`

### 正しい例
```markdown
# Phase 1: 初期化処理
## ファイル読み込み
### 設定値の抽出
### 環境変数の設定
## エラーハンドリング
# Phase 2: データ処理
```

### 間違った例（禁止）
```markdown
## Phase 1: 初期化処理  ← h2は禁止
# ファイル読み込み      ← Phaseより上位は禁止
```

## Bashコマンド記述規則

### 標準記法
bashコマンドは必ず`!`記法を使用してください：

```markdown
!echo "処理開始"
!cp source.txt dest.txt
!if [[ "$VAR" == "value" ]]; then
!  echo "条件一致"
!fi
```

### 禁止記法
以下の記法は絶対に使用禁止です：

```markdown
<!-- ! -->echo "コマンド"     ← 異常記法
<!-- ! -->cp file1 file2      ← 異常記法
```

### bashコメントの記述
bashコード内のコメントはmarkdownのh1記法を避けてください：

**正しい例**:
```markdown
<!-- 環境変数の設定 -->
!export VAR="value"
```

**間違った例**:
```markdown
# 環境変数の設定  ← markdownのh1として認識される
!export VAR="value"
```

## 品質チェック項目

### 作成前必須確認
1. **既存ファイル調査**: 同種のカスタムコマンドファイルの記述方法を確認
2. **記述規則確認**: 本ドキュメントの規則に準拠した記述方法の確認

### 作成時チェックリスト
- [ ] heading階層がPhase(h1)→処理(h2)→タスク(h3)構造
- [ ] bashコマンドが全て`!command`記法
- [ ] bashコメントがHTMLコメント記法（`<!-- -->`）
- [ ] 必要な処理がコメントアウトされていない

### 完成時検証項目
- [ ] 他のカスタムコマンドファイルとの記述一貫性
- [ ] heading構造の論理性
- [ ] bashコードの実行可能性
- [ ] 全体的な可読性と保守性

## 避けるべき記述パターン

### 1. 不適切なheading階層
```markdown
## Phase 1: 処理    ← Phaseはh1必須
### Phase 2: 処理   ← Phaseはh1必須
# 詳細処理          ← Phase以外でh1使用禁止
```

### 2. 不正なbashコマンド記法
```markdown
<!-- ! -->command   ← 異常記法
<!-- コマンド -->   ← コメントアウト状態
# bashコメント      ← markdownh1記法
```

### 3. 実行不能な状態
```markdown
<!--
!important_command
-->                 ← 必要な処理のコメントアウト
```

### 4. 一貫性の欠如
他のファイルと異なる記述方法の使用

## トラブルシューティング

### よくある問題

**コマンドが認識されない**
- ファイル拡張子が `.md` であることを確認
- ファイルパスが正しいことを確認
- Claude Codeを再起動

**引数が正しく渡されない**
- `$ARGUMENTS` の記述位置を確認
- エスケープ文字の使用を確認

**フロントマターエラー**
- YAML構文の正確性を確認
- インデントが正しいことを確認
- 必須フィールドの存在を確認

### デバッグ方法
```bash
# コマンドファイルの確認
cat .claude/commands/your-command.md

# 利用可能なコマンド一覧
ls -la .claude/commands/

# フロントマター構文チェック
head -10 .claude/commands/your-command.md
```

## 制限事項

Claude Codeの権限制限により、以下の操作は実行できません：
- ファイル削除（`rm`, `rm -rf`）
- リモートプッシュ（`git push`）
- 破壊的Git操作（`git reset`, `git rebase`）
- パッケージ削除（`npm uninstall`）
- 機密ファイルアクセス（`.env*`, 秘密鍵等）

これらの制限はコマンド作成時も適用されます。