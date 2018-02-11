# 1. なにこれ
GCP内でアクセスできるファイルストレージ。普通はバイナリデータとかの保存に使う。  
無料枠がゆるゆるなので本システムではJSONで書かれたログを保存するのに使っている。普通はDatastoreとかBigqueryとか使うべき。  


# 2. Pyrhonでの使い方
GoogleAppEngine/PythonからGoogleCloudStorageを使う - 偏った言語信者の垂れ流し
http://tokibito.hatenablog.com/entry/20140514/1400076408


# 3. Cloud Plotformからの操作
Storage から以下の操作が可能です。  

- ファイルのアップロード＆ダウンロード＆削除
- ファイルのヘッター設定の編集