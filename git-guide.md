# Git使い方ガイド

## 初期設定

### ユーザー情報の設定
```bash
git config --global user.name "あなたの名前"
git config --global user.email "your-email@example.com"
```

### 設定確認
```bash
git config --global user.name
git config --global user.email
```

## 基本的な作業フロー

### 1. リポジトリの初期化
```bash
git init                    # 新規リポジトリ作成
git clone [URL]            # 既存リポジトリをコピー
```

### 2. ファイルの追加とコミット
```bash
git add ファイル名          # 特定のファイルをステージング
git add .                  # 全ファイルをステージング
git add *.js              # 特定の拡張子のファイルを追加

git commit -m "コミットメッセージ"    # コミット実行
```

### 3. 状態確認
```bash
git status                 # 変更状態を確認
git diff                   # 変更内容を確認
git log                    # コミット履歴を確認
git log --oneline         # 履歴を簡潔に表示
git log --graph           # ブランチグラフ表示
```

## ブランチ操作

### ブランチの作成と切り替え
```bash
git branch                 # ブランチ一覧表示
git branch 新ブランチ名     # 新規ブランチ作成
git checkout ブランチ名     # ブランチ切り替え
git checkout -b 新ブランチ名 # 作成と切り替えを同時に
git branch -m 新しい名前    # 現在のブランチ名を変更
```

### ブランチのマージと削除
```bash
git merge ブランチ名        # 現在のブランチにマージ
git branch -d ブランチ名    # ブランチ削除（マージ済み）
git branch -D ブランチ名    # ブランチ強制削除
```

## リモートリポジトリとの連携

### リモートリポジトリの設定
```bash
git remote add origin [URL]     # リモートリポジトリを追加
git remote -v                   # リモートリポジトリ確認
git remote remove origin         # リモートリポジトリ削除
```

### プッシュとプル
```bash
git push origin main            # リモートへアップロード
git push -u origin main         # 上流ブランチを設定してプッシュ
git pull origin main            # リモートから取得してマージ
git fetch origin               # リモートの変更を取得（マージなし）
```

## よく使うコマンド

### 変更の取り消し
```bash
git restore ファイル名          # ワーキングツリーの変更を取り消し
git restore --staged ファイル名  # ステージングを取り消し
git reset HEAD^                # 直前のコミットを取り消し
git reset --hard HEAD^         # 直前のコミットを完全に取り消し
git revert コミットID           # 特定のコミットを打ち消すコミット作成
```

### スタッシュ（一時保存）
```bash
git stash                      # 変更を一時保存
git stash list                 # スタッシュ一覧
git stash pop                  # スタッシュから復元
git stash drop                 # スタッシュ削除
```

### タグ
```bash
git tag                        # タグ一覧
git tag v1.0.0                 # タグ作成
git tag -a v1.0.0 -m "メッセージ" # 注釈付きタグ
git push origin v1.0.0         # タグをプッシュ
git push origin --tags         # 全タグをプッシュ
```

## GitHubとの連携手順

### 1. GitHubでリポジトリ作成
1. GitHubにログイン
2. 「New repository」をクリック
3. リポジトリ名を入力して作成

### 2. ローカルリポジトリと連携
```bash
# 初回設定
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/ユーザー名/リポジトリ名.git
git push -u origin main
```

### 3. 以降の作業
```bash
git add .
git commit -m "変更内容の説明"
git push
```

## トラブルシューティング

### コンフリクトの解決
1. コンフリクトが発生したファイルを開く
2. コンフリクトマーカー（<<<, ===, >>>）を確認
3. 必要な変更を残して、マーカーを削除
4. `git add ファイル名`でステージング
5. `git commit`でコミット

### よくあるエラーと対処法

#### リモートとローカルが異なる場合
```bash
git pull --rebase origin main  # リベースで取り込み
# または
git pull origin main --allow-unrelated-histories  # 履歴の異なるブランチをマージ
```

#### 間違えてコミットした場合
```bash
git commit --amend -m "新しいメッセージ"  # 直前のコミットメッセージ修正
git reset --soft HEAD^                   # コミット取り消し（変更は残る）
```

## .gitignoreファイル

不要なファイルをGit管理から除外する

### .gitignoreの例
```
# ビルド成果物
/dist
/build
*.min.js

# 依存関係
node_modules/
vendor/

# 環境設定
.env
.env.local
*.log

# IDE設定
.vscode/
.idea/
*.swp

# OS関連
.DS_Store
Thumbs.db
```

## ベストプラクティス

1. **コミットメッセージは明確に**
   - 何を変更したか簡潔に記述
   - 例: "ユーザー認証機能を追加"

2. **こまめにコミット**
   - 機能単位でコミット
   - 大きな変更は分割

3. **ブランチを活用**
   - mainブランチは常に動作する状態を保つ
   - 新機能はfeatureブランチで開発

4. **プルリクエスト/マージリクエスト**
   - コードレビューを活用
   - CIツールでテスト自動化

5. **定期的にプル**
   - リモートの変更を定期的に取り込む
   - コンフリクトを最小限に

## 参考リンク

- [Git公式ドキュメント](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/ja)
- [Pro Git日本語版](https://git-scm.com/book/ja/v2)