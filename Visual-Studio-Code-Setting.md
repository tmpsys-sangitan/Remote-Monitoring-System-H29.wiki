## エディタ

- インデントの自動判別を無効  
```
"editor.detectIndentation": false
```
- ミニマップ上の文字をカラーブロックに置き換え  
```
"editor.minimap.renderCharacters": false,
```
- 空白文字列の表示(半角スペース1個は表示しない)  
```
"editor.renderWhitespace": "boundary",
```
- 画面端で折り返し  
```
"editor.wordWrap": "on",
```


## 拡張機能
 
- 拡張機能を自動更新  
```
"extensions.autoUpdate": true,
```


## ファイル

- ファイルの末尾は改行で終わらせる  
```
"files.insertFinalNewline": true,
```
- 末尾の空白を自動削除  
```
"files.trimTrailingWhitespace": true,
```

## Git

- `git fetch`を自動で行う  
```
"git.autofetch": true,
```
- Gitの同期前に確認しない  
```
"git.confirmSync": false,
```

## ターミナル

- ターミナルをGitBashに変更  
```
"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
```

## 言語別

- Python2.7を使用する  
```
"python.pythonPath": "C:\\Python27\\python.exe",
```


- Markdownの場合は空白トリミングは実施しない  
```
"[markdown]": {
    "files.trimTrailingWhitespace": false
},
```