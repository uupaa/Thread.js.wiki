Thread.js は JavaScript の [WebWorkers] の機能をラップし、より使いやすい形で提供するラッパーライブラリです。  
WebWorkers については、[WebWorkersの勘所](WebWorkers-Crux) もご覧ください。

HTML の `<script>` 内で動作する JavaScript を MainThread(MT)と呼び、new Worker() から起動されるスレッドを WorkerThread(WT)と呼びます。  
JavaScript におけるスレッドは、いわゆる軽量プロセスとは大きく趣が異なりますが、便宜上スレッドと呼称します。

Thread.js は以下の便利な機能を提供します。

- メッセージのポストとポストバック
    - MT から Thread.post() で WT にメッセージを送り、WT から Thread.post() で MT にメッセージを送れます
    - MT から WT にジョブを投入し、ジョブの結果を MT に返すポストバック機能を提供します
- ライフサイクルのサポート
    - WT の生成や終了、例外のハンドリングにまつわる面倒毎を吸収します
    - WT を安全でクリーンに終了させられます
        - MT で Thread.close() を実行することで WT を安全に終了させ、 WT で Thread.close() を実行することで WT 自身を終了できます
        - MT が WT に終了リクエストを発行し WT がそれを許諾/拒否できます。この仕組みにより WT が安全を終了する機会を得ることができます
        - MT は WT の終了コード(+エラーメッセージ)を取得できます
    - WatchDogTimer
        - WT  が終了リクエストに反応できないビジー状態に陥った事を検知し WT を強制終了させます
- スレッドプール
    - スレッドプールに登録した WT に順番にジョブを割り当てる機能を提供します(割り当てはラウンドロビンです)



[WebWorkers]: http://caniuse.com/#feat=webworkers