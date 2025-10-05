# Claude Code - file-history フォルダ

## 概要

`~/.claude/file-history` フォルダは、Claude Code 2.0の**Checkpointing機能（`/rewind`）のデータストレージ**として使用されるシステムフォルダです。

## 役割

ファイル編集の履歴を自動的に保存し、過去の状態への復元を可能にします。

### 主な機能

1. **自動チェックポイント作成**
   - 各ユーザープロンプトごとに新しいチェックポイントを自動作成
   - ファイル編集前の状態を保存
   - セッションをまたいで履歴を永続化

2. **履歴の保持期間**
   - デフォルト: 30日間
   - 設定変更: `cleanupPeriodDays` で調整可能

## Checkpointing機能の使用方法

### 復元の起動

以下のいずれかの方法で復元画面を開く：
- キーボード: `Esc` + `Esc`
- コマンド: `/rewind`

### 復元オプション

1. **Conversation only**
   - コード変更を保持したまま会話のみ巻き戻し
   - 実装を保持しながら別の質問をやり直したい場合に有効

2. **Code only**
   - 会話を保持したままファイル変更を復元
   - 会話の文脈を保持しながら実装だけ元に戻す

3. **Both code and conversation**
   - 会話とファイル変更の両方を復元
   - 完全に以前の状態に戻す

## 使用例・ユースケース

### 代替案の探索
異なる実装アプローチを試す際、開始点を失わずに実験できます。

```
1. 機能Aの実装を試す
2. うまくいかない → /rewind で元に戻す
3. 機能Bの実装を試す
```

### ミスからの回復
バグを導入した変更や機能を壊した変更を素早く元に戻せます。

```
1. リファクタリングを実施
2. テストが失敗 → /rewind でリファクタリング前に戻す
3. より安全な方法で再実装
```

### 機能の反復開発
バリエーションを試しながら、動作する状態に戻れます。

```
1. UI デザインパターンAを実装
2. プレビュー確認 → /rewind
3. UI デザインパターンBを実装
4. 比較して最適な方を選択
```

## 重要な制限事項

### 追跡されるもの

✅ **Claudeのファイル編集ツールによる変更のみ**
- `Write` ツール
- `Edit` ツール
- `NotebookEdit` ツール
- その他Claudeが直接実行するファイル操作

### 追跡されないもの

❌ **以下の変更は追跡されません**

1. **Bashコマンドによるファイル変更**
   ```bash
   rm file.txt          # 削除
   mv old.txt new.txt   # 移動/リネーム
   cp source.txt dest.txt  # コピー
   sed -i 's/old/new/' file.txt  # 編集
   ```

2. **外部エディタでの手動編集**
   - VS Code、Vim、Emacsなどで直接編集したファイル

3. **他の並行セッションからの編集**
   - 同じファイルを別のClaude Codeセッションで編集した場合
   - ただし、同じファイルを編集した場合は追跡される

## Gitとの関係

### Checkpointingの位置づけ

| 機能 | Checkpointing | Git |
|------|--------------|-----|
| 用途 | ローカルundo | 永続的なバージョン履歴 |
| スコープ | 個人の実験・試行錯誤 | チームでの共有・コラボレーション |
| 保持期間 | 30日間（デフォルト） | 永続的 |
| 自動化 | 完全自動 | 手動コミット |

### 公式ドキュメントの推奨

> Continue using version control (ex. Git) for commits, branches, and long-term history
> Checkpoints complement but don't replace proper version control
> Think of checkpoints as "local undo" and Git as "permanent history"

**推奨される使い方**:
1. **Checkpointing**: 実験的な変更、試行錯誤、即座の復元
2. **Git**: 確定した変更、チーム共有、長期的な履歴管理

## データ管理

### 自動管理
- システムが自動的に作成・管理
- ユーザーが手動で操作する必要はない
- `cleanupPeriodDays` 設定に従って自動削除

### 削除時のリスク

⚠️ **`file-history` フォルダを削除すると**:
- `/rewind` 機能が使用できなくなる
- 過去のチェックポイントへの復元が不可能になる
- 再作成は可能だが、既存の履歴は失われる

### Git追跡

`file-history/` フォルダは `.gitignore` で除外されています。
- 個人のローカル履歴はリポジトリに含めない
- チームメンバーと共有する必要がない

## 設定

### 保持期間の変更

Claude Code設定ファイルで調整可能：

```json
{
  "cleanupPeriodDays": 30  // デフォルト: 30日
}
```

より長い期間保持したい場合は値を増やします。

## 参考リンク

- [公式ドキュメント - Checkpointing](https://docs.claude.com/en/docs/claude-code/checkpointing)
- [公式ドキュメント - Slash Commands](https://docs.claude.com/en/docs/claude-code/slash-commands)
- [公式ドキュメント - Settings](https://docs.claude.com/en/docs/claude-code/settings)

## まとめ

- `file-history/` は自動管理されるシステムフォルダ
- Checkpointing機能により安全な実験と即座の復元が可能
- Gitと併用することで、実験と永続化を両立
- 手動での操作や削除は不要（推奨しない）
