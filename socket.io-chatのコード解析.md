## examples/chat/index.jsの中身
### process.env
#### メモ
* processオブジェクトはnode.js実行環境のグローバル変数の一つ。
* processオブジェクトは現在のnode.jsの実行プロセスについての情報を取得できる。
  * 環境変数についても取得可能
* また、.envファイルを作成し、環境変数を読み込み、process.envに設定することも可能
  * その場合はdotenvモジュールを使用する

### スマホに対応
examples/chat/publib/index.html のheadに以下を追加
```
<meta name="viewport" content="width=device-width,initial-scale=1">
```

#### 参考サイト
* [processオブジェクトとコマンドライン引数](https://jsprimer.net/use-case/nodecli/argument-parse/)
* [環境変数の利用(process.env, dotenv)](https://www.wakuwakubank.com/posts/662-nodejs-env/)
* [新年早々スマホコーディングの「html/css」についてもう一度おさらいしてみる。](https://grow-group.jp/archives/585/)