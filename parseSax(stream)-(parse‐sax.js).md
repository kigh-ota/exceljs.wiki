- 引数は非同期反復可能オブジェクトを期待
  - これはzipファイル内の1ファイルを読み込むstreamと思われる
- ファイルをチャンクごとに非同期ロードし、saxesにわたす
  - チャンクで発生した全eventをyieldする

∴ ファイルの読み取りストリーム(AsyncIterable)を、XMLパースしたイベント(群)のAsyncIterableに変換している

その後、BaseXform#parse()がそのAsyncIterableを受け取って、parseOpenなどのイベントハンドラ的なものを読み取ってmodelに変換する