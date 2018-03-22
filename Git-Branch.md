# ブランチ
## ブランチって？
> ![ブランチのイメージ](https://backlog.com/ja/git-tutorial/img/post/stepup/capture_stepup1_1_1.png)
> 
> [ブランチとは【ブランチ】 | サルでもわかるGit入門 〜バージョン管理を使いこなそう〜](https://backlog.com/ja/git-tutorial/stepup/stepup1_1.html)  より

> ブランチとは
> 作業履歴を枝分かれさせて記録していくためのもの。
> 
> 使うと何がいいのか？
> - 他のブランチの影響を受けないため複数の作業を同時に進められる  
> - 作業単位で履歴を残すことで後で見た時にわかりやすい  
> 
> つまり、複数人で開発するときにはそれぞれが他の作業者の影響を受けずに進められるし、ひとりで開発する場合でも作業履歴を綺麗に管理しておけるので使用した方がいい。  
> 
> [Gitブランチについての基本まとめ - Qiita](https://qiita.com/katsunory/items/252c5fd2f70480af9bbb)  より

## ブランチの切り替え
> ブランチを切り替えるにはチェックアウトという操作を行う。  
> チェックアウトすると移動先の最終コミット内容にバージョンが変わる。  
> 
> まだコミットしていない内容があるのにチェックアウトした場合  
> 変更内容がチェックアウトしたブランチに移動する。競合する場合はチェックアウトに失敗する。  
> そのような場合はスタッシュをして変更内容を退避させてからチェックアウトする。  
> 
> [Gitブランチについての基本まとめ - Qiita](https://qiita.com/katsunory/items/252c5fd2f70480af9bbb)  より

## ブランチの統合
### 通常マージ
双方のブランチを比較し、変更された部分を反映していく。  
同じ部分を変更していた場合はどちらを採用するか、あるいはどのように統合するかを選択できる。  
ログ上はコミットとして記録される。  
```
git merge [ブランチ名]
```

### fast-forward
ffと言われる。コミット扱いにならない。  
競合の恐れがない場合は自動的にffマージされる他、mergeコマンドに--ffを付けると競合がない限りはffマージされるはず。 
```
git merge --ff [ブランチ名]
```

## ブランチの削除
マージ済みの場合: 
```
git branch -d [ブランチ名]
```
未マージの場合: 
```
git branch -D [ブランチ名]
```

## ブランチの使い方
大きく分けて2つの使い方が提唱されている。別に従う必要もないので自分なりのやり方を見つけよう。  

### Git-flow
> <img src="http://nvie.com/img/git-model@2x.png" width="640px">
複数人での開発に向いていると思う手法。  
masterブランチからdevelopブランチ、developブランチから複数のfeatureブランチへと派生させて、featureで作業する。  
ブランチが多くて手動だと面倒なので、プラグインによって管理する。詳しくは以下。  

- [Git-flowって何？ - Qiita](https://qiita.com/KosukeSone/items/514dd24828b485c69a05)
- [git-flow cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)

### GitHub-flow
> <img src="http://cdn-ak.f.st-hatena.com/images/fotolife/s/shoma2da/20151104/20151104223339.png" width="640px">
Git-flowってバージョンの概念が薄いWebアプリに向いてないよね？って感じで考えられた手法。  
masterブランチから複数の作業ブランチへと派生させて、作業ブランチで作業する。  
ブランチの管理は楽だけどブランチ名考えるのが面倒。私はいつもissuesの番号書いて誤魔化す。
これにpre-productionブランチやproductionブランチを追加したGitlab-flowという手法もあるらしい。  

- [git flowとgithub flowとは？その違いは？ - Qiita](https://qiita.com/mint__/items/bfc58589b5b1e0a1856a)
- [アプリ開発にはGitlab flowが合うと思います - Shoichi Matsuda's diary](http://shoma2da.hatenablog.com/entry/2015/11/04/233534)
