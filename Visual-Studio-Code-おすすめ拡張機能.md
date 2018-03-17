# Visual Studio Code おすすめ拡張機能
## ユーザーインターフェース追加

- 右下にショートカットアイコンを追加 Shortcuts  
  https://marketplace.visualstudio.com/items?itemName=gizak.shortcuts  
  筆者はターミナルの機能だけ残して全部消して使用している  
```
"shortcuts.buttons": [
    "terminal , workbench.action.terminal.toggleTerminal , Toggle terminal panel"
],
```
- サイドバーを自動で引っ込める VTools  
  https://marketplace.visualstudio.com/items?itemName=venryx.vscode-vtools  
  ディスプレイが16:9かつ左右にウィンドウを等分して表示するならこれ無いと画面が狭い 
```
"vtools.autoHideSideBar": true,
```


## 汎用

- 括弧に色を付ける 孤立した括弧は赤くなる Bracket Pair Colorizer  
  https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer  
- 選択範囲に含まれる行をソート Sort lines  
  https://marketplace.visualstudio.com/items?itemName=Tyriar.sort-lines  
  Shift + Ctrl + Pでコマンドパレッド出してsortとか入力すれば出てくる  


## Git

- コミットを路線図風に表示 見た目が綺麗 Git History  
  https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory  

- ソースコード中のどの場所がいつ更新されたかを表示できる GitLens — Git supercharged  
  https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens  


## Python

- Python向け基本機能 Python  
  https://marketplace.visualstudio.com/items?itemName=ms-python.python  
- ドキュメントテキストの雛形を生成する Python Docstring  
  https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring  


## HTML

- Tag HTMLタグを書くと自動で閉じタグを作る Auto Close  
  https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag  
- HTMLの文法チェック HTMLHint  
  https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint  


## CSS

- CSSでもドキュメントのフォーマットが使える様に CSS Formatter  
  https://marketplace.visualstudio.com/items?itemName=aeschli.vscode-css-formatter  