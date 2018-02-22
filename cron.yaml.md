- GCP移行でハマった10件総まとめ(GAE Rails+Postgres編) - Qiita  
  https://qiita.com/zucay/items/5759193d31d6661f9d4b  
> CronサービスはHTTPヘッダに X-Appengine-Cron: true を付与してアクセスしてくるので、これがついていない場合はアクセスをはじきます。  
> なお、外部から X-Appengine-Cron: true を付与してアクセスした場合にはGoogle側で勝手に外すので、いたずらされるリスクはありません。  
> タイムアウト時間は、手動で立ち上げたインスタンスでは２４時間以内、オートスケールさせたものでは10分です。  