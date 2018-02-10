# 1. なにこれ
GAEにデプロイするサービスの設定を記載します。
書式はYAMLというあまり聞き慣れないデータ形式ですが、シンプルで読みやすいのが特徴です。

# 2. 書き方
使う言語によって若干書き方が変わるらしいですが今回はGAE/Python2前提です。
最新のデータは[app.yaml Reference (英語)](https://cloud.google.com/appengine/docs/standard/python/config/appref)に記載されています。

## 基本設定
- `runtime: python27`

GAE Standard EnvironmentはPython2.7にしか対応していませんので他に選択肢がありません。
GAE Flexible EnvironmentならPython3.6に対応しているようですが無料枠がないので論外です。

- `api_version: 1`

Python2.7なら他に選択肢がありません。

- `threadsafe: true`

マルチスレッドによる処理を許可します。

## URLの設定

- `handlers:`

- `- url: /favicon.ico`

指定したURLにアクセスがあった時の挙動を設定します。正規表現も使えます。

- `static_files: img/favicon.ico`

- `upload: img/favicon.ico`

- `script: main.app`

## ライブラリの設定

- `libraries:`

- `- name: jinja2`

使用するライブラリを指定します。使用できるライブラリは[組み込みサードパーティ ライブラリ](https://cloud.google.com/appengine/docs/standard/python/tools/built-in-libraries-27)を参照。

- `  version: latest`

ライブラリのバージョンを指定できます。latestなら常に最新版を使用します。使用できるバージョンも組み込みサードパーティ ライブラリを参照。
