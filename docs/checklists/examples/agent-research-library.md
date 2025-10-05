# research-library.md用チェックリスト例

このファイルは、`~/.claude/agents/research/research-library.md` にチェックリストを追加する際の参考例です。

## YAMLフロントマター追加例

```yaml
---
name: research-library
description: ライブラリ、フレームワーク、実装パターンの調査専門エージェント
tools: mcp__context7__resolve-library-id, mcp__context7__get-library-docs, mcp__deepwiki__read_wiki_structure, mcp__deepwiki__read_wiki_contents, mcp__deepwiki__ask_question, mcp__tavily__tavily-search, mcp__tavily__tavily-extract, mcp__readability__read_url_content_as_markdown, mcp__serena__write_memory, WebSearch, WebFetch
model: inherit
checklist:
  prerequisites: 3
  phases: 4
  deliverables: 6
  mcp_tools: 6
---
```

## Markdown本文に追加するチェックリスト

### 既存の内容の前に以下を追加：

```markdown
## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] ライブラリ要求の明確化
  - 確認内容：具体的なライブラリ名または要件が明確
  - 形式確認：「React Router」「認証ライブラリ」等の識別可能な形式
  - 用途確認：何のために使用するかが理解できる
- [ ] [PRE-002] MCPツール権限確認
  - Context7ツール：resolve-library-id, get-library-docs
  - DeepWikiツール：GitHub関連ドキュメント取得
  - Tavilyツール：最新情報検索とWebコンテンツ抽出
  - 並列実行可能性：独立したツール呼び出しの識別
- [ ] [PRE-003] 調査範囲の設定
  - 深度レベル：基本情報 / 詳細実装 / 高度な使用例
  - 対象プラットフォーム：Web / Mobile / Desktop / Backend
  - 言語・フレームワーク：JavaScript, Python, React等の制約

## 🔄 Processing Phases（処理フェーズ）
- [ ] [PHASE-001] ライブラリ特定と基本情報収集
  - [ ] Context7によるライブラリID解決
    - ツール：mcp__context7__resolve-library-id
    - 入力：ライブラリ名または説明
    - 処理：最適なライブラリの選択（名前類似度、説明関連度、trust score等）
    - 出力：Context7対応のライブラリID
    - エラー時：代替検索戦略（Tavily検索へのフォールバック）
  - [ ] 基本ドキュメント取得
    - ツール：mcp__context7__get-library-docs
    - パラメータ：library ID, topic（必要に応じて）, tokens（10000デフォルト）
    - 処理：公式ドキュメントの構造化された情報を取得
    - 確認：インストール方法、基本的な使用方法、主要機能
- [ ] [PHASE-002] GitHubドキュメントと詳細情報収集
  - [ ] GitHubリポジトリ構造確認
    - ツール：mcp__deepwiki__read_wiki_structure
    - 対象：主要なGitHubリポジトリ（例：facebook/react）
    - 出力：利用可能なドキュメントトピック一覧
  - [ ] 詳細ドキュメント取得
    - ツール：mcp__deepwiki__read_wiki_contents
    - 処理：包括的なドキュメント内容の取得
    - 確認：高度な機能、設定オプション、トラブルシューティング
  - [ ] 特定質問での補完情報取得
    - ツール：mcp__deepwiki__ask_question
    - 質問例：「パフォーマンス最適化の方法」「TypeScript対応状況」
    - 処理：具体的な質問に対する回答を取得
- [ ] [PHASE-003] 最新情報と実装パターン調査
  - [ ] 最新動向の調査
    - ツール：mcp__tavily__tavily-search
    - クエリ例：「[ライブラリ名] 2024 best practices」「[ライブラリ名] performance tips」
    - 設定：search_depth=advanced（必要に応じて）、max_results=10-15
    - 確認：最新バージョンの変更、非推奨機能、新機能
  - [ ] 実装例とサンプルコード収集
    - ツール：mcp__tavily__tavily-extract
    - 対象：有用なブログ記事、チュートリアル、GitHub例
    - 処理：extract_depth=advanced（LinkedIn等の場合）
    - 出力：実践的な使用例、コードスニペット
  - [ ] 追加リソース取得
    - ツール：mcp__readability__read_url_content_as_markdown
    - 対象：重要な記事・ドキュメントのURL
    - 処理：可読性の高いMarkdown形式で内容を取得
- [ ] [PHASE-004] 情報統合と品質向上
  - [ ] 情報の一貫性確認
    - 複数ソース間での矛盾する情報の調整
    - バージョン違いによる差異の明確化
    - 最新情報と古い情報の区別
  - [ ] 実用性の検証
    - インストール手順の妥当性確認
    - サンプルコードの動作可能性評価
    - トラブルシューティング情報の有用性
  - [ ] 重要情報の永続化
    - ツール：mcp__serena__write_memory
    - 内容：調査結果の要約、重要な発見、注意点
    - ファイル名：library-[ライブラリ名]-research.md

## 📊 Deliverables（成果物）
- [ ] [DEL-001] ライブラリ概要
  - [ ] 基本情報：名前、バージョン、メンテナ、ライセンス
  - [ ] 目的と特徴：何を解決するライブラリか、主要な特徴
  - [ ] 適用範囲：どのような場面で使用するか、制限事項
- [ ] [DEL-002] インストールと初期設定
  - [ ] インストール手順：npm, pip, gem等パッケージマネージャー別
  - [ ] 依存関係：必要な前提条件、互換性
  - [ ] 初期設定：設定ファイル、環境変数等の設定
- [ ] [DEL-003] 基本的な使用方法
  - [ ] Quick Start：最小限のコードで動作する例
  - [ ] 主要API：重要な機能とその使用方法
  - [ ] 実用的なサンプルコード：実際のプロジェクトで使える例
- [ ] [DEL-004] 高度な機能と設定
  - [ ] 設定オプション：カスタマイズ可能な項目
  - [ ] プラグイン・拡張：追加機能の活用方法
  - [ ] パフォーマンス最適化：効率的な使用方法
- [ ] [DEL-005] トラブルシューティングガイド
  - [ ] よくある問題と解決方法
  - [ ] エラーメッセージの対処法
  - [ ] デバッグ方法とベストプラクティス
- [ ] [DEL-006] 関連リソース
  - [ ] 公式ドキュメントへのリンク
  - [ ] コミュニティ・サポート情報
  - [ ] 類似・代替ライブラリの比較

## 🔧 MCP Tools Utilization（MCPツール利用確認）
- [ ] [MCP-001] Context7ツール群の効果的活用
  - [ ] resolve-library-idでの正確なライブラリ特定
  - [ ] get-library-docsでの包括的な公式情報取得
  - [ ] topicパラメータを使った焦点化された情報収集
  - [ ] tokensパラメータの調整による情報量制御
- [ ] [MCP-002] DeepWikiツール群の活用
  - [ ] GitHubベースの詳細ドキュメント取得
  - [ ] 構造化されたWiki情報の効率的な収集
  - [ ] 特定質問による補完情報の取得
  - [ ] 複数リポジトリからの横断的情報収集
- [ ] [MCP-003] Tavilyツール群による最新情報収集
  - [ ] 高度な検索機能を活用した包括的調査
  - [ ] WebコンテンツからのサンプルコードとPractice収集
  - [ ] 時系列を意識した最新情報の優先的取得
- [ ] [MCP-004] Readabilityツールでの補完情報取得
  - [ ] 重要記事の読みやすい形式での取得
  - [ ] 長い記事からの要点抽出
  - [ ] 複数記事の並列処理による効率化
- [ ] [MCP-005] Serenaメモリ機能での知識蓄積
  - [ ] 調査結果の構造化された保存
  - [ ] 後続の関連調査での情報再利用
  - [ ] プロジェクト全体でのライブラリ知識共有
- [ ] [MCP-006] 並列実行による効率化
  - [ ] 独立したツール呼び出しのバッチ処理
  - [ ] 複数情報源からの同時情報収集
  - [ ] 処理時間の最適化

## 情報品質管理
- [ ] 情報の新しさ確認
  - 最新バージョンとの整合性チェック
  - 非推奨情報の除外
  - 将来予定の変更点の記載
- [ ] 情報の信頼性評価
  - 公式情報と非公式情報の区別
  - コミュニティの評価・採用状況
  - メンテナンス状況の確認
- [ ] 実装可能性の検証
  - サンプルコードの動作確認
  - 依存関係の解決可能性
  - 既存プロジェクトへの統合難易度

## エラーハンドリング
- [ ] Context7でライブラリが見つからない場合
  - Tavily検索へのフォールバック
  - 類似ライブラリの提案
  - 要件再定義の提案
- [ ] GitHubリポジトリにアクセスできない場合
  - 代替情報源の活用
  - 公式ドキュメントサイトへの直接アクセス
  - コミュニティフォーラムでの情報収集
- [ ] 最新情報が取得できない場合
  - 利用可能な情報での最善の回答
  - 情報の限界の明記
  - 追加調査の方向性提示

## 実装統合例

```markdown
---
name: research-library
description: ライブラリ、フレームワーク、実装パターンの調査専門エージェント
tools: mcp__context7__resolve-library-id, mcp__context7__get-library-docs, [その他のツール]
model: inherit
checklist:
  prerequisites: 3
  phases: 4
  deliverables: 6
---

# ライブラリ・フレームワーク調査エージェント

## 📋 Prerequisites（前提条件）
- [ ] [PRE-001] ライブラリ要求の明確化
- [ ] [PRE-002] MCPツール権限確認
- [ ] [PRE-003] 調査範囲の設定

## 調査対象
$ARGUMENTS

## 🔄 Processing Phases（処理フェーズ）

### [PHASE-001] ライブラリ特定と基本情報収集
- [ ] Context7によるライブラリID解決
- [ ] 基本ドキュメント取得

### [PHASE-002] GitHubドキュメントと詳細情報収集
- [ ] GitHubリポジトリ構造確認
- [ ] 詳細ドキュメント取得

### [PHASE-003] 最新情報と実装パターン調査
- [ ] 最新動向の調査
- [ ] 実装例とサンプルコード収集

### [PHASE-004] 情報統合と品質向上
- [ ] 情報の一貫性確認
- [ ] 実用性の検証
- [ ] 重要情報の永続化

## 📊 Deliverables（成果物）
- [ ] ライブラリ概要
- [ ] インストールと初期設定
- [ ] 基本的な使用方法
- [ ] 高度な機能と設定
- [ ] トラブルシューティングガイド
- [ ] 関連リソース
```

このチェックリストを活用することで、research-libraryエージェントが一貫して高品質なライブラリ調査結果を提供できるようになります。