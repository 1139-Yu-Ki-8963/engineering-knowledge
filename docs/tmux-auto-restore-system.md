# tmux自動復元システム設計書

## 概要
PC再起動時に開発環境を自動復元するシステム。iTerm2起動時に基本セッション（claude-global、index）を自動作成し、追加プロジェクトは手動コマンドで起動。

## システム構成

### 1. 自動起動セッション
- **claude-global**: `~/.claude` ディレクトリ（グローバル設定管理）
- **index**: `~/index` ディレクトリ（インデックス管理）

### 2. 5ペインレイアウト
```
┌────────────────────────────────────────┐
│      Pane 0: メインClaude Code (40%)   │
├──────────────────┬─────────────────────┤
│ Pane 1: Claude#2 │ Pane 3: Claude#3   │
│      (15%)       │      (15%)         │
├──────────────────┼─────────────────────┤
│ Pane 2: Shell    │ Pane 4: Logs/Test  │
│      (15%)       │      (15%)         │
└──────────────────┴─────────────────────┘
```

### 3. ペイン作成順序
```bash
# 初期セッション作成
tmux new-session -d -s [session-name]

# 5ペイン構成作成
tmux split-window -v -p 60    # 上40%:下60%分割
tmux select-pane -t 1
tmux split-window -h -p 50    # 下部を左右均等分割
tmux select-pane -t 1  
tmux split-window -v -p 50    # 左側を上下均等分割
tmux select-pane -t 3
tmux split-window -v -p 50    # 右側を上下均等分割
```

## ファイル構成

```
~/.claude/
├── scripts/
│   └── tmux/
│       ├── auto-start.sh      # iTerm2起動時実行
│       ├── launch.sh           # tmcコマンド本体
│       └── create-5pane.sh     # 5ペイン作成関数
└── config/
    └── default-sessions.txt    # デフォルトセッション定義
```

## 処理フロー

### 自動起動フロー
1. Mac起動
2. iTerm2起動（ログイン項目から）
3. `auto-start.sh` 実行
4. claude-globalセッション作成（Tab 1）
5. indexセッション作成（Tab 2）
6. 各セッションで5ペイン構成

### 手動起動フロー（tmcコマンド）
```
$ tmc [path]

引数なし → 現在のディレクトリで起動
引数あり → 指定ディレクトリで起動

1. ディレクトリからセッション名生成
2. 既存セッションチェック
3. 存在しない場合：新規5ペイン作成
4. 存在する場合：既存セッションにアタッチ
```

## 使用例

### 基本使用
```bash
# 自動起動（PC起動時）
→ Tab1: claude-global (自動)
→ Tab2: index (自動)

# 手動起動
$ tmc                      # 現在のディレクトリ
$ tmc $PROJECTS_DIR/app       # 指定ディレクトリ
$ tmc .                    # 明示的に現在ディレクトリ
```

### セッション管理
```bash
$ tmux ls                  # セッション一覧表示
$ tmux attach -t [name]    # セッションアタッチ
$ tmux kill-session -t [name]  # セッション削除
```

## 実装手順

### Phase 1: 基本動作確認（最小実装）
1. 手動で5ペイン構成が作成できることを確認
2. セッション名の自動生成ロジック確認

### Phase 2: スクリプト作成
1. `create-5pane.sh`: 5ペイン作成関数
2. `launch.sh`: tmcコマンド実装
3. `auto-start.sh`: 自動起動スクリプト

### Phase 3: iTerm2統合
1. Profile設定
2. ログイン項目追加
3. ホットキー設定（Cmd+Shift+C）

### Phase 4: 便利機能追加
1. エイリアス設定（~/.zshrc）
2. セッション間通信機能
3. ステータス表示

## 設定値

### デフォルトセッション（default-sessions.txt）
```
claude-global:~/.claude
index:~/index
```

### エイリアス（~/.zshrc追記）
```bash
alias tmc='~/.claude/scripts/tmux/launch.sh'
alias tmca='tmux attach -t'
alias tmcl='tmux list-sessions'
alias tmck='tmux kill-session -t'
```

## 注意事項

1. **~/.tmux.conf は変更しない** - 既存設定を維持
2. **セッション名の重複回避** - ディレクトリ名から自動生成
3. **エラー処理** - 既存セッションのチェック必須
4. **パス正規化** - スラッシュやスペースの処理

## トラブルシューティング

### Q: セッションが作成されない
A: tmuxサーバーが起動していることを確認
```bash
$ tmux ls  # tmuxサーバー確認
```

### Q: 5ペインにならない
A: ペイン選択番号を確認（select-pane -t の番号）

### Q: 自動起動しない
A: iTerm2のProfile設定とログイン項目を確認

## 今後の拡張案

1. **プロジェクトリスト管理**: YAMLファイルでプロジェクト定義
2. **レイアウトカスタマイズ**: 3ペイン、4ペイン選択可能
3. **セッション永続化**: tmux-resurrect/continuum統合
4. **ステータスライン統合**: Claude Code統計情報表示