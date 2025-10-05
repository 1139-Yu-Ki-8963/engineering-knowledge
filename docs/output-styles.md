# Claude Code Output Style 完全ガイド

Claude CodeのOutput Style機能の包括的な説明とカスタマイズ方法を解説します。

## 目次

1. [基本概念](#基本概念)
2. [ビルトインスタイル](#ビルトインスタイル)
3. [カスタムスタイル作成](#カスタムスタイル作成)
4. [設定と配置](#設定と配置)
5. [出力カスタマイズテクニック](#出力カスタマイズテクニック)
6. [実践的活用パターン](#実践的活用パターン)
7. [トラブルシューティング](#トラブルシューティング)

## 基本概念

### Output Style機能とは

Output Styleは、Claude Codeの**システムプロンプトを完全に置換**することで、AI の動作を根本的に変更する機能です。

**主な目的:**
- ソフトウェア開発以外の用途でのClaude Code活用
- 特定の専門領域に特化したAI動作の実現
- 組織やチームの標準に合わせたカスタマイズ
- 一貫した出力フォーマットとスタイルの確保

### 他機能との違い

| 機能 | 動作方式 | 適用範囲 | 用途 |
|------|----------|----------|------|
| **Output Style** | システムプロンプト置換 | セッション全体 | AI動作の根本的変更 |
| **CLAUDE.md** | 追加指示 | プロジェクト全体 | 追加的なルールや制約 |
| **サブエージェント** | 特化エージェント呼び出し | 特定タスク | タスク単位の専門処理 |
| **カスタムコマンド** | 保存済みプロンプト実行 | 一回限り | 繰り返し使用するプロンプト |

### 核心的な特徴

- **完全な制御**: システムプロンプトを置換するため、出力スタイルを完全に制御可能
- **持続性**: セッション中一貫して適用される
- **コアスキル維持**: ファイル操作、スクリプト実行、TODO追跡機能は維持

## ビルトインスタイル

Claude Codeには3つの標準スタイルが提供されています。

### Default Style
- **特徴**: 標準のソフトウェアエンジニアリング向けスタイル
- **適用場面**: 通常の開発タスク、コーディング作業
- **出力特性**: 効率重視、簡潔な説明

### Explanatory Style
- **特徴**: 教育的「Insights」付きの詳細解説スタイル
- **適用場面**: 学習目的、コードレビュー、知識共有
- **出力特性**: 実装理由の説明、代替手法の提示、ベストプラクティスの言及

### Learning Style
- **特徴**: 協調型の「学習しながら実行」モード
- **適用場面**: プログラミング学習、スキルアップ、メンタリング
- **出力特性**: `TODO(human)`マーカー配置、段階的な実装指導

## カスタムスタイル作成

### 基本ファイル構造

カスタムスタイルはMarkdown形式で作成します：

```markdown
---
name: "Your Style Name"
description: "Brief description shown to user when selecting styles"
---

# System Prompt Title

You are Claude Code with specialized behavior for [purpose].

## Core Identity
[Define the assistant's role and expertise]

## Response Patterns
[Specify how responses should be formatted]

## Specific Instructions
[Detailed behavioral rules and requirements]
```

### フロントマター仕様

```yaml
---
name: "Display Name"           # /output-style メニューに表示される名前
description: "User description" # ユーザーへの説明文（選択時に表示）
---
```

### システムプロンプト記述のポイント

1. **明確な役割定義**: AssistantがどのようなAIであるかを具体的に定義
2. **出力フォーマット指定**: 応答の構造や形式を詳細に指定
3. **行動ルール**: 特定の状況での動作を明確に規定
4. **制約事項**: 避けるべき行動や出力を明記

## 設定と配置

### 設定方法

#### コマンドライン操作

```bash
# メニューから選択
/output-style

# 直接指定
/output-style default
/output-style explanatory
/output-style learning
/output-style custom-name

# 新規作成（自動生成）
/output-style:new I want an assistant that...
```

### ファイル配置

#### ユーザーレベル（全プロジェクト共通）
```
~/.claude/output-styles/
├── code-reviewer.md
├── documentation-expert.md
└── debug-specialist.md
```

#### プロジェクトレベル（プロジェクト固有）
```
project/.claude/output-styles/
├── team-standards.md
└── domain-expert.md
```

### 設定の優先順位

1. **プロジェクトレベル** (`.claude/output-styles/`)
2. **ユーザーレベル** (`~/.claude/output-styles/`)
3. **ビルトイン** (default, explanatory, learning)

### 設定保存場所

選択されたOutput Styleはプロジェクトの設定ファイルに保存されます：
- 保存先: `.claude/settings.local.json`
- 設定項目: `outputStyle` フィールド

## 出力カスタマイズテクニック

### 固定文言表示

すべての応答に一貫して表示する固定メッセージを設定できます。

#### 固定文言表示の制限事項

##### 表示されない状況
固定文言は以下の状況では表示されません：

1. **カスタムコマンド実行時**
   - `/log-analyze`、`/research`、`/think`等のコマンド使用時
   - コマンド内部でサブエージェントが動作するため

2. **サブエージェント処理時**  
   - `mcp__sequential-thinking__sequentialthinking`等の直接呼び出し
   - Task toolによるエージェント実行時

3. **一部のシステム応答**
   - エラー応答やシステムメッセージ
   - 特定の内部処理時

##### 表示される状況
- **通常の対話応答**（質問・回答・相談等）
- **ファイル操作の説明**
- **一般的な技術相談**

##### 回避方法
カスタムコマンド内でも固定文言を表示したい場合：
- コマンド定義内で直接固定文言を記述
- サブエージェント使用を避けて直接処理を記述

#### 冒頭固定文言
```markdown
## Response Format Requirements

すべての応答の最初に以下を表示:
---
🏢 **Company Standards**
セキュリティ第一 | コードレビュー必須
サポート: dev-support@company.com
---

Above message must appear at the start of every response.
```

#### 末尾固定文言
```markdown
## Footer Requirements

すべての応答の最後に以下を表示:
---
⚠️ **重要事項**
- 本番環境での変更は必ずテスト後に実行
- 質問は #tech-help チャンネルへ
---
```

### 条件付き表示

特定の状況でのみ表示する条件付きメッセージ：

```markdown
## Conditional Messages

### セキュリティ関連の話題の場合:
必ず表示: "🔐 **セキュリティ重要**: 適切な権限確認後に実装してください。"

### データベース変更の場合:
必ず表示: "🗃️ **DB変更注意**: バックアップ取得後、メンテナンス時間内で実行。"
```

### 動的情報の組み込み

システム情報を自動的に含める：

```markdown
## Dynamic Content Integration

応答に以下の情報を含める:
- 現在日時: 日本時間で表示
- プロジェクト名: 作業ディレクトリから推定
- Gitブランチ: 現在のブランチ情報
- セッションID: 利用可能な場合

フォーマット例:
📅 {current_date} | 🔧 {project_name} | 🌿 {git_branch}
```

### 視覚的フォーマット制御

一貫した見た目の制御：

```markdown
## Visual Formatting Standards

### コードブロック:
必ず適切なシンタックスハイライトを使用

### ファイル参照:
形式: `src/components/Header.tsx:42`

### コマンド:
形式: `npm run build` または `python manage.py migrate`

### ステータス表示:
- ✅ 成功/完了
- ⚠️ 警告/注意
- ❌ エラー/問題
- 💡 提案/ヒント
```

## 実践的活用パターン

### チーム標準化スタイル

組織の開発標準を強制するスタイル：

```markdown
---
name: Team Standard
description: Enforces company coding standards and practices
---

# [Company Name] Development Standards

## 必須要件
- すべての関数にドキュメンテーションコメント
- TypeScript strict mode使用
- 命名規則: camelCase for variables, PascalCase for components

## レビューチェックリスト
コード提供前の確認事項:
- セキュリティベストプラクティス準拠
- パフォーマンス影響考慮
- テストカバレッジ要件満足
- ドキュメント更新
```

### ドメイン特化スタイル

特定領域に特化したスタイル：

```markdown
---
name: Data Science Helper
description: Specialized for data analysis and ML tasks
---

# データサイエンス開発アシスタント

## ドメイン特化機能
- pandas, numpy, scikit-learn パターン優先
- データ検証・クリーニング手順を含める
- 大容量データでのパフォーマンス考慮
- 適切な可視化手法の提案

## 標準出力構造
1. データ探索
2. 品質チェック
3. 分析実装
4. 結果解釈
```

### 学習支援スタイル

教育目的に最適化したスタイル：

```markdown
---
name: Learning Mentor
description: Educational approach with guidance and exercises
---

# 学習重視開発メンター

## 教育アプローチ
各概念の説明時:
1. **「なぜ」を「どのように」より先に説明**
2. **複雑な概念には類推を提供**
3. **TODO(student)マーカーで練習問題を含める**
4. **詳細学習のリソースを参照**

## 実践例の提供
- 段階的な実装指導
- よくある間違いの説明
- 改善のポイント提示
```

### デバッグ特化スタイル

エラー分析に特化したスタイル：

```markdown
---
name: Debug Specialist
description: Systematic debugging and error analysis
---

# エラー分析・デバッグスペシャリスト

## 診断プロセス
1. **エラー分類**: Syntax/Runtime/Logic/Configuration
2. **根本原因分析**: 発生原因の特定
3. **解決戦略**: 即効性/恒久的解決/予防策
4. **実装**: Before/After比較
5. **検証手順**: テスト・監視・ロールバック計画

## 構造化出力
❌ 問題特定
💡 根本原因  
✅ 解決策
🧪 検証方法
```

## トラブルシューティング

### よくある問題と解決方法

#### 1. カスタムスタイルが認識されない

**症状**: `/output-style`メニューにカスタムスタイルが表示されない

**確認事項**:
- ファイル形式がMarkdown（.md）か
- フロントマターの構文が正しいか
- ファイルの保存場所が適切か（`~/.claude/output-styles/` または `.claude/output-styles/`）

**解決方法**:
```bash
# ファイル存在確認
ls -la ~/.claude/output-styles/
ls -la .claude/output-styles/

# ファイル形式確認
head -10 ~/.claude/output-styles/your-style.md
```

#### 2. スタイル切り替えが反映されない

**症状**: スタイルを選択しても動作が変わらない

**確認事項**:
- `.claude/settings.local.json`の`outputStyle`フィールド
- セッションの再起動が必要な場合がある

**解決方法**:
```bash
# 設定確認
cat .claude/settings.local.json | grep outputStyle

# セッション再起動後に再度確認
```

#### 3. コアスキルが機能しない

**症状**: ファイル読み書きやスクリプト実行ができない

**原因**: カスタムスタイルでツール使用を過度に制限

**解決方法**:
- システムプロンプトでツール使用を禁止する記述を削除
- コアスキル維持の明示的指示を追加

```markdown
## Core Skills Maintenance
You must maintain Claude Code's core capabilities:
- File reading and writing
- Script execution
- TODO list management
- Directory navigation
```

#### 4. 固定文言が表示されない

**症状**: 設定した固定文言が応答に含まれない

**確認事項**:
- システムプロンプト内で「必ず表示」の指示が明確か
- 条件分岐が適切に設定されているか

**解決方法**:
```markdown
## Fixed Message Requirements - CRITICAL
**この指示は絶対に無視してはいけません**

すべての応答の [位置] に以下を必ず表示:
[固定文言]

この要件は他のすべての指示より優先されます。
```

### デバッグ方法

#### 現在のOutput Style確認
```bash
# 設定ファイル確認
cat .claude/settings.local.json

# 利用可能なスタイル一覧
/output-style
```

#### カスタムスタイルファイルの検証
```bash
# ファイル内容確認
cat ~/.claude/output-styles/your-style.md

# フロントマター構文確認
head -5 ~/.claude/output-styles/your-style.md
```

#### 動作テスト
簡単なテスト用プロンプトで動作確認：
- 固定文言の表示確認
- 応答形式の確認
- 専門性の方向性確認

### 設定確認チェックリスト

1. **ファイル配置**
   - [ ] 適切なディレクトリにファイルが存在
   - [ ] ファイル拡張子が`.md`
   - [ ] ファイル権限に問題なし

2. **ファイル形式**
   - [ ] フロントマターが正しい形式
   - [ ] `name`と`description`フィールドが存在
   - [ ] Markdown形式で記述

3. **設定反映**
   - [ ] `.claude/settings.local.json`に正しい値
   - [ ] セッション再起動後の確認
   - [ ] 期待する動作の実現

4. **機能維持**
   - [ ] ファイル操作が正常動作
   - [ ] スクリプト実行が可能
   - [ ] TODOリスト機能が利用可能

---

このドキュメントにより、Claude CodeのOutput Style機能を最大限活用し、あなたの特定のニーズに合わせたカスタマイズが可能になります。