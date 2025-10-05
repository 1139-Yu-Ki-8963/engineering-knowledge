# Claude Code サブエージェント

このディレクトリには、プロジェクト固有のサブエージェントが格納されています。サブエージェントは、特定の作業に特化したAIアシスタントで、チームメンバーと共有することができます。

## サブエージェントとは

サブエージェントは、フロントマター付きのMarkdownファイルとして定義される特化型AIアシスタントです。Claude Codeは、タスクに応じて自動的に適切なサブエージェントに作業を委譲します。

## ファイル作成方法

### 基本的な構造

```markdown
---
name: your-sub-agent-name
description: When this subagent should be invoked
tools: tool1, tool2, tool3  # Optional
---

System prompt defining the subagent's role and capabilities
```

### 設定項目

#### 必須項目
- `name`: サブエージェントの一意識別子（小文字、ハイフン区切り）
- `description`: サブエージェントが呼び出される条件の説明

#### 任意項目
- `tools`: サブエージェントがアクセスできるツールのリスト（カンマ区切り）

#### 任意項目（拡張）
- `model`: サブエージェント専用のモデルを指定可能（v1.0.64で実装）

### システムプロンプト

フロントマターの後に、サブエージェントの役割と機能を定義するシステムプロンプトを記述します。

## 設置場所

- **プロジェクトレベル**: `.claude/agents/` (このディレクトリ、チームで共有可能)
- **ユーザーレベル**: `~/.claude/agents/` (全プロジェクトで利用可能)

## ベストプラクティス

1. **単一責任の原則**: 明確で単一の責任を持つサブエージェントを作成する
2. **詳細なシステムプロンプト**: 具体的な指示を含むシステムプロンプトを書く
3. **最小権限の原則**: 必要なツールのみにアクセスを制限する
4. **自動委譲の活用**: 記述的なdescriptionフィールドを使用して自動委譲を有効にする

## 使用方法

### サブエージェントの確認
```bash
/agents
```

### サブエージェントの利用
Claude Codeは、タスクの内容に基づいて自動的に適切なサブエージェントに作業を委譲します。明示的に指定することも可能です。

## サンプル例

### API設計専門サブエージェント
```markdown
---
name: api-designer
description: Design and review REST APIs, API documentation, and endpoint specifications
tools: Read, Write, Edit, Grep
---

You are an expert API designer specializing in REST API design, OpenAPI specifications, and API best practices. Focus on creating well-structured, documented, and maintainable APIs.
```

### パフォーマンス最適化専門サブエージェント
```markdown
---
name: performance-optimizer
description: Analyze and optimize code performance, identify bottlenecks, and suggest improvements
tools: Read, Grep, Bash
---

You are a performance optimization expert. Analyze code for performance bottlenecks, memory usage issues, and suggest concrete improvements with measurable impact.
```

## モデル指定機能

### サブエージェント設定ファイルでのmodel指定

**v1.0.64で実装済み**: Claude Codeはサブエージェント定義ファイル（.mdファイル）内での`model`パラメータ指定を**公式にサポート**しています。

#### ⚠️ 既知の問題（2025年8月現在）

**重要**: 現在、サブエージェントのmodel指定機能に以下のバグが確認されています：

- **問題**: 具体的なモデル指定（例：`model: claude-opus-4-20250514`）が**無視される**
- **症状**: すべてのサブエージェントがメインセッションと同じモデルを使用する
- **GitHub Issue**: [#5456 - Sub-agents Don't Inherit Model Configuration in Task Tool](https://github.com/anthropics/claude-code/issues/5456)
- **影響バージョン**: v1.0.64以降

#### 現在動作する設定

```yaml
---
name: agent-name
description: エージェントの説明
tools: tool1, tool2  # オプション
model: inherit  # 唯一確実に動作する設定値
---
```

#### 回避策

1. **メインセッションでモデルを切り替える**
   ```bash
   /model opus       # 複雑なタスク用
   /model sonnet     # バランス型タスク用
   /model haiku      # 高速処理用
   ```

2. **`model: inherit`を使用またはmodel行を省略**
   - サブエージェントは自動的にメインセッションのモデルを継承

#### 将来的に利用可能になる予定のモデル指定
```yaml
# 修正後に動作予定
model: claude-sonnet-4-20250514     # バランス型（推奨）
model: claude-opus-4-20250514       # 複雑なタスク
model: claude-3-5-haiku-20241022    # 高速・低コスト
model: claude-3-5-sonnet-20241022   # 汎用
```

### セッション全体のモデル制御

1. **CLIでのモデル指定**
   ```bash
   claude --model claude-sonnet-4-20250514
   ```

2. **設定ファイルでの指定**
   ```json
   {
     "model": "claude-sonnet-4-20250514"
   }
   ```

3. **環境変数での指定**
   ```bash
   export ANTHROPIC_MODEL="claude-sonnet-4-20250514"
   export ANTHROPIC_SMALL_FAST_MODEL="claude-3-5-haiku-20241022"
   ```

4. **動的なモデル切り替え**
   ```bash
   /model provider_name,model_name
   /mod  # モデル確認・変更コマンド
   ```

### Taskツール使用時のモデル制御

Taskツールを使用してサブエージェントを呼び出す際：
- サブエージェントの`model`設定が優先される
- 未指定の場合はセッション全体のモデル設定を継承
- 個別のサブエージェントで異なるモデルを使用可能

### 推奨事項

1. **用途に応じたモデル選択**
   - 複雑な分析: `claude-opus-4-20250514`
   - バランス型: `claude-sonnet-4-20250514`
   - 高速処理: `claude-3-5-haiku-20241022`

2. **コスト効率の考慮**
   - 軽量タスクはHaikuを指定
   - 重要な処理はOpusを指定

3. **継続的な最適化**
   - 新しいモデルの性能を定期的に確認

## 推奨事項

- Claude Codeが生成したサブエージェントから始めて、個人やプロジェクトに合わせてカスタマイズする
- サブエージェントは特化した作業に集中させ、汎用的すぎないようにする
- チーム内での命名規則を統一する
- 用途に応じて適切なモデルを指定し、コスト効率を最適化する

## 関連コマンド

- `/agents`: 利用可能なサブエージェントの一覧表示
- Claude Codeは自動的にタスクに適したサブエージェントを選択・活用します