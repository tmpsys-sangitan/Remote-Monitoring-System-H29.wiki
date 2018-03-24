# Gitの簡単な使い方
[Gitのインストール](Git-Install)を済ませ、コマンドプロンプトまたはGit Bashを使うことが前提。


## リポジトリの新規作成
### 1. リポジトリの初期化
[Gitの初期設定](Git-Init)を読んで適当に。  
```
cd 作業ディレクトリ
git init
git config --global user.name "アカウント名"
git config --global user.email "メールアドレス"
git commit --allow-empty -m "first commit"
vi .gitignore
```

### 2. 開発途中なら今のソースコードを突っ込む
以下のコマンドで.gitignoreによって除外されているもの以外の全ての変更をステージングする。  
コミットメッセージには適当に"現在の最新版"とか書いとけばいいのでは。  
```
git add .
git commit -m "コミットメッセージ"
```

### 3. ブランチ作成
`master`ブランチから開発用ブランチを作る。実装したい機能がわかるような名前を付ける。  
```
git checkout -b ブランチ名
```

### 4. 開発
普通に開発する。デバッグ前でも進捗がある度にコミットする。  
```
git add .
git commit -m "コミットメッセージ"
```

### 5. マージ
機能が完成して修正も完了したら、`master`ブランチに変更を反映する。  
```
git checkout master
git merge ブランチ名
```

後は3.~5.を繰り返して開発するだけ。リモートリポジトリの使い方は後ほど。


## 既にあるリポジトリを元にする場合
- Gitの簡単な使い方 - Qiita  
  https://qiita.com/akito1986/items/1da28ee5747742d30489  

