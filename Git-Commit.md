## コミット

### CUIの場合
1. 変更したファイルをステージング
```
git add ファイル名
```

2. コミットメッセージを考える  
変更した内容を簡潔に書く。自分しか読まないからと適当に書くと後悔する。  
いろいろ変更とか書くくらいなら、変更部分ごとに分けてコミットしたほうが後々楽かも。  

3. コミット
```
git commit -m "コミットメッセージ"
```
  
### VSCodeの場合
以下のページに全部書いてある。

- Visual Studio CodeでGitを使う | TECH Projin  
  http://tech.pjin.jp/blog/2016/12/04/visual-studio-codeでgitを使う/

## コミットの修正
### コミットメッセージを修正する
多分GUIのが楽  
- Gitのコミットメッセージを後から変更する方法をわかりやすく書いてみた | 株式会社グランフェアズ  
  https://www.granfairs.com/blog/staff/git-commit-fix


### 直前のコミットを取り消す
```
git reset --hard HEAD^
```


##参考
- Gitの最初のコミットは空コミットにしよう - Qiita  
  https://qiita.com/NorsteinBekkler/items/b2418cd5e14a52189d19

