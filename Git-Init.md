# Gitの初期設定
## CUIの場合 (VSCodeの場合)
1. 作業フォルダをカレントディレクトリに  

2. リポジトリを作成  
```
git init
```

3. ユーザー名とメールアドレスを設定  
リポジトリごとにユーザとメールアドレスを変える場合のみ必要。
```
git config --local user.name "サブアカウント"
git config --local user.email "サブアカウントメールアドレス"
```

4. 最初のコミット（空コミット）  
最初のコミットは後で修正が難しいので、空コミットにしておく。  
```
git commit --allow-empty -m "first commit"
```

5. .gitignoreを書く  
除外したいファイルの名前を書く。リポジトリに含めなくていいバイナリファイルとかセーブデータとかを除外するのに使う。  
[gitignore.io](https://www.gitignore.io/)に開発環境を入力すると、ある程度自動生成できる。(例: Androidアプリなら"java android androidstudio")  


## 参考
- 複数のgitアカウントを使い分ける - Qiita  
  https://qiita.com/0084ken/items/f4a8b0fbff135a987fea