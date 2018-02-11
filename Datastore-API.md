# 1. なにこれ
GCP内で唯一無料で使えるデータベース的なもの。所謂KVSやNoSQLというタイプのデータベースであって、RDBでもSQLでもない。  
負荷に応じて自動スケールしたり安定したアクセス速度が売り。SQL文ほど高度なクエリを実行できないのが欠点。  
よくわからないならSQLみたいなを正規化せずに必要なデータを全部1レコードに詰め込めばいい。  

キーのみの取得にすると小規模オペレーション回数と引き換えに読み込み回数を1回カウントに抑えられる。  
これを利用してキーのみにデータを格納する荒業がある。    


# 2. Pyrhonでの使い方
## 種類の定義

    class Sensor(ndb.Model):
    """ Datastore 種類センサのデータ
    """

    # センサ種類
    sensor_type = ndb.StringProperty()
    tags = ndb.StringProperty(repeated=True)

ndb.Modelを継承したクラスに、datastoreで設定したプロパティ名と同じクラス変数を宣言し、対応するメソッドを呼び出す。  
repeatedをTrueにすると配列で受け取る。  

- String型: ndb.StringProperty()  

## クエリ
- `sensor_query = Sensor.query().filter(Sensor.sensor_type == sensor_type)`


# 3. Cloud Plotformからの操作
- エンティティの追加＆削除

