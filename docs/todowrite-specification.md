# TodoWriteツール技術仕様書

## 概要

TodoWriteツールは、Claude Codeにおけるタスク管理とプロジェクト進捗追跡のための専用ツールです。複雑なマルチステップタスクの実行時に、ユーザーと開発者の両方に対してタスクの可視性と進捗追跡機能を提供します。

### 主要機能
- 構造化されたタスクリストの作成と管理
- タスクの状態管理（pending, in_progress, completed）
- セッション間でのタスク永続化
- ユーザーへの進捗可視化
- 複雑なプロジェクトの段階的実行サポート

## 技術仕様

### パラメータ構造

TodoWriteツールは以下のパラメータを受け取ります：

```typescript
{
  "todos": [
    {
      "content": string,        // 必須: タスクの説明（命令形）
      "status": string,         // 必須: タスクの状態
      "activeForm": string      // 必須: 実行中の表示形式（進行形）
    }
  ]
}
```

### status値の詳細

| status値 | 意味 | 使用場面 |
|----------|------|----------|
| `"pending"` | 未着手 | タスク作成時のデフォルト状態 |
| `"in_progress"` | 実行中 | **重要**: 常に1つのタスクのみがこの状態であること |
| `"completed"` | 完了 | タスク完了後に即座に設定 |

### contentとactiveFormの違い

- **content**: 命令形で記述（例：「ファイルを作成」「テストを実行」）
- **activeForm**: 進行形で記述（例：「ファイルを作成中」「テストを実行中」）

```json
{
  "content": "API仕様書を作成",
  "status": "in_progress",
  "activeForm": "API仕様書を作成中"
}
```

### 重要な制約

1. **単一進行ルール**: `in_progress`状態のタスクは常に1つのみ
2. **即座完了**: タスク完了時は遅延なく`completed`に変更
3. **必須フィールド**: `content`, `status`, `activeForm`はすべて必須

## ~/.claude/todosフォルダの仕組み

### フォルダ構造

```
~/.claude/todos/
├── current.json          # 現在のセッションのタスクリスト
├── session-XXXX.json     # セッション別のバックアップ
└── archived/             # 完了したセッションのアーカイブ
    ├── YYYY-MM-DD-XXXX.json
    └── ...
```

### ファイル形式

各TodoファイルはJSON形式で保存されます：

```json
{
  "session_id": "unique-session-identifier",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T11:45:00Z",
  "todos": [
    {
      "content": "タスクの説明",
      "status": "completed",
      "activeForm": "タスクを実行中"
    }
  ]
}
```

### 永続化メカニズム

- **自動保存**: TodoWriteツール呼び出し時に自動的に保存
- **セッション管理**: 各Claude Codeセッションで独立したタスクリスト
- **アーカイブ**: 完了したセッションは自動的にアーカイブフォルダに移動

## 使用例とベストプラクティス

### いつ使用すべきか

1. **複雑なマルチステップタスク** - 3つ以上の明確なステップがある場合
2. **ユーザーが複数のタスクを提供** - 番号付きリストや複数の作業項目
3. **計画立案が必要** - ユーザーが「計画」「手順」を求める場合
4. **進捗追跡が重要** - 長時間にわたる作業や複雑な実装

### いつ使用すべきでないか

1. **単一の簡単なタスク** - 1-2ステップで完了する作業
2. **純粋に情報提供** - コードの説明や質問への回答のみ
3. **即座に完了する作業** - ファイル読み込みや簡単な検索

### 効果的なタスク分解

```json
{
  "todos": [
    {
      "content": "要件分析とアーキテクチャ設計",
      "status": "completed",
      "activeForm": "要件分析とアーキテクチャを設計中"
    },
    {
      "content": "APIエンドポイントの実装",
      "status": "in_progress",
      "activeForm": "APIエンドポイントを実装中"
    },
    {
      "content": "単体テストの作成",
      "status": "pending",
      "activeForm": "単体テストを作成中"
    },
    {
      "content": "統合テストの実行",
      "status": "pending",
      "activeForm": "統合テストを実行中"
    }
  ]
}
```

### 実装パターン

```typescript
// タスク開始時
await todoWrite({
  todos: [
    { content: "データベース設計", status: "in_progress", activeForm: "データベースを設計中" },
    { content: "API実装", status: "pending", activeForm: "APIを実装中" }
  ]
});

// タスク完了時
await todoWrite({
  todos: [
    { content: "データベース設計", status: "completed", activeForm: "データベースを設計中" },
    { content: "API実装", status: "in_progress", activeForm: "APIを実装中" }
  ]
});
```

## トラブルシューティング

### 既知の問題

#### Issue #2250: 全体上書きバグ

**問題**: TodoWriteツールが既存のタスクリストを予期せず上書きする場合がある

**症状**:
- タスクリストが突然リセットされる
- 進行中のタスクが消失する
- セッション間でタスクが引き継がれない

**回避策**:
1. **増分更新の使用**: 既存のタスクを必ず含めて更新
2. **状態確認**: 更新前に現在のタスク状態を確認
3. **バックアップ**: 重要なプロジェクトでは手動でバックアップ作成

```json
// 悪い例（上書きリスク）
{
  "todos": [
    { "content": "新しいタスク", "status": "pending", "activeForm": "新しいタスクを実行中" }
  ]
}

// 良い例（既存タスクを保持）
{
  "todos": [
    { "content": "既存タスク1", "status": "completed", "activeForm": "既存タスク1を実行中" },
    { "content": "既存タスク2", "status": "in_progress", "activeForm": "既存タスク2を実行中" },
    { "content": "新しいタスク", "status": "pending", "activeForm": "新しいタスクを実行中" }
  ]
}
```

### よくある使用ミス

1. **複数タスクの同時in_progress状態**
   ```json
   // 間違い
   { "content": "タスク1", "status": "in_progress", "activeForm": "タスク1を実行中" }
   { "content": "タスク2", "status": "in_progress", "activeForm": "タスク2を実行中" }
   ```

2. **content/activeFormの不一致**
   ```json
   // 間違い
   { "content": "ファイルを作成中", "activeForm": "ファイルを作成" }

   // 正しい
   { "content": "ファイルを作成", "activeForm": "ファイルを作成中" }
   ```

3. **タスク完了の遅延更新**
   - タスク完了後は即座に`completed`状態に更新すること
   - 複数タスクの一括完了は避け、個別に更新すること

## 関連情報

### グローバルCLAUDE.mdでの言及

```markdown
## Task Management
You have access to the TodoWrite tools to help you manage and plan tasks.
Use these tools VERY frequently to ensure that you are tracking your tasks
and giving the user visibility into your progress.
```

### システムリマインダー

Claude Codeは定期的に以下のリマインダーを表示します：

```
The TodoWrite tool hasn't been used recently. If you're working on tasks
that would benefit from tracking progress, consider using the TodoWrite tool.
```

このリマインダーが表示された場合は、現在のタスクがTodoWrite使用に適しているか再検討してください。

### 参考リンク

- [Claude Code公式ドキュメント](https://docs.claude.com/en/docs/claude-code/)
- [Task Management Guide](https://docs.claude.com/en/docs/claude-code/task-management)
- [GitHub Issues: TodoWrite関連](https://github.com/anthropics/claude-code/labels/todowrite)

## まとめ

TodoWriteツールは、Claude Codeでの効果的なタスク管理において不可欠なツールです。適切に使用することで、プロジェクトの可視性向上、進捗追跡の改善、ユーザー体験の向上を実現できます。

**重要**: 複雑なタスクを受け取った際は、必ずTodoWriteツールの使用を検討し、適切なタスク分解と進捗管理を行ってください。