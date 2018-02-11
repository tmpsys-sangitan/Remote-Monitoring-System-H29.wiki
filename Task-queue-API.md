# 1. なにこれ
GAEの機能の一つであるタスクキューのAPIです。タスクを登録し、成功するまでリトライすることができます。  
用途別に2種類のキューが用意されています。  


# 2. キューの種類

## push queue
登録されたURLにアクセスし、失敗したら一定時間後にリトライ、成功したら削除します。  
主にGAE外部のサービスにアクセスし、データを受け取るために使用します。  

## pull queue
APIから指定した数のタスクを一定時間リースし、成功したらAPI経由で削除します。  
主にデータを集計して一括で編集したり保存したりするのに使用します。
APIさえ使えれば外部サービスからもリース、削除が可能ですが、プログラムが取りに行かなければ溜まる一方です。


# 3. queue.yamlの書き方

    queue:  
    - name: StorageWriteRequestQueue  
      mode: pull  

- `name: StorageWriteRequestQueue`  
  キュー名。  

- `mode: pull`  
  使用するキューの種類を`push`または`pull`で指定します。  

`gcloud app deploy queue.yaml`でデプロイすることで反映されます。


# 4. Pyrhonでの使い方
google.appengine.api.taskqueue.taskqueue module  |  App Engine standard environment for Python  |  Google Cloud Platform (英語)
https://cloud.google.com/appengine/docs/standard/python/refdocs/google.appengine.api.taskqueue.taskqueue#google.appengine.api.taskqueue.taskqueue.Task

## Queueクラス

- 実装: `class google.appengine.api.taskqueue.taskqueue.Queue(name='default')`  
  例: `queue = taskqueue.Queue('StorageWriteRequestQueue')`  
  キューを定義します。queue.yamlで作成したキューの名前を指定します。  

- 実装: `add(task, transactional=False)`  
  例: `queue.add(tasks)`  
  Taskクラスのリストをまとめてキューに追加します。  
  transactionalをTrueにすると、タスクが成功し削除されるまで待機します。

- 実装: `delete_tasks(task)`  
  例: `queue.delete_tasks(dic['task'])`  
  Taskクラスのリストをまとめてキューから削除します。

- 実装: `delete_tasks_by_name(task_name)`  
  指定された名前のタスクを削除します。  

- 実装: `lease_tasks(lease_seconds, max_tasks, deadline=10)`  
  例: `tasks = queue.lease_tasks(60, 100)`  
  指定された数のタスクを指定時間リースする。  
  lease_seconds: リースする時間[s]  
  max_tasks: リースするタスク数  
  deadline: メソッド呼び出しを中断するまでの時間[s]  

- 実装: `lease_tasks_by_tag(lease_seconds, max_tasks, tag=None, deadline=10)`  
  更に指定されたタグの付いたタスクのみをリースする。  
  tag: リースするタグ

## Taskクラス

- 実装: `class google.appengine.api.taskqueue.taskqueue.Task(payload=None, **kwargs)`  
  例: `taskqueue.Task(payload=payload, method='PULL')`  
  headers: アドレスにアクセスする時のヘッター  
  method: データ種別   
  name: タスク名  
  on_queue_url: アクセスする絶対アドレス (push queueのみ)  
  payload: データ内容  
  retry_count: リトライ回数
  retry_options: リトライ設定
  tag: タグ
  url: アクセスする相対アドレス (push queueのみ)  
  was_deleted: 削除済みならTrue
  was_enqueued: キューに格納済みならTrue  

- 実装: `add(queue_name='default', transactional=False)`  
  指定したキューにTaskを追加します。

- 実装: `extract_params()`  
  タスクの実行結果を返します。(push queue)  

## TaskRetryOptionsクラス

- 実装: `class google.appengine.api.taskqueue.taskqueue.TaskRetryOptions(**kwargs)`  
  max_backoff_seconds: リトライまでの最長待機時間  
  max_doublings: リトライまでの待機時間を2倍にする間隔
  min_backoff_seconds: リトライまでの最短待機時間  
  task_age_limit: リトライまで待機時間  
  task_retry_limit: リトライ回数  


# 4. Cloud Plotformからの操作
App Engine > タスクキュー から以下の操作が可能です。

- キュー内のタスクの閲覧
- キュー内のタスクを全削除
- キューの削除

# 5. 参考
Task Queue Overview  |  App Engine standard environment for Python  |  Google Cloud Platform (英語)
https://cloud.google.com/appengine/docs/standard/python/taskqueue/