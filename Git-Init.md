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
- .gitignoreの存在を我々は見過ごしてはならない。 - Qiita  
  https://qiita.com/asonas/items/abdbf1208e832b5dd0eb  
- Android Studio で .gitignore はどう書いとくのがいいのかー  
  https://android.benigumo.com/20130621/android-studio-%E3%81%A7-gitignore-%E3%81%AF%E3%81%A9%E3%81%86%E6%9B%B8%E3%81%84%E3%81%A8%E3%81%8F%E3%81%AE%E3%81%8C%E3%81%84%E3%81%84%E3%81%AE%E3%81%8B%E3%83%BC/