Thread.js は JavaScript の [WebWorkers](http://caniuse.com/#feat=webworkers) の機能をラップし、より使いやすい形で提供するラッパーライブラリです。

- メインスレッド(MainThread)と、メインスレッドから生成したワーカースレッド(WorkerThread)との間でメッセージのやり取りができます
- ワーカースレッド の生成は、[`new Thread(...)`](./Thread) で行います
- メインスレッド から ワーカースレッド へのメッセージの送信は、[`Thread#post(...)`](./Thread#threadprototypepost) で行います
    - メッセージの[ポストバック](./Postback)は [`event.postback(...)`](ThreadProxy#eventpostback)) で行います

    ```
    +--------+                              |                       +-------------+
    | Thread |                              |                       | ThreadProxy |
    +---+----+                              |                       +------+------+
        |                                   |                              |
        |   Thread#post()                   |                              |
       [A]--------------------------------------------------------------> [B]
        |                                   |                              |
        |                                   |           event.postback()   |
       [D] <--------------------------------------------------------------[C]
        |                                   |                              |
        |                                   |                              |



    <<MainPage>>                            |   <<Worker>>
    ========================================|=============================================
                                            |
    thread = new Thread("worker.js");       |   proxy = new ThreadProxy(function(args, event) {
    // [A]                                  |       // [B]
    thread.post(args, null, function(args) {|
        // [D]                              |       event.postback(); // [C]
    });                                     |   }, function(yes, no) { yes(); });
    ```

- ワーカースレッド から メインスレッド へのメッセージの送信は、[`ThreadProxy#post(...)`](./ThreadProxy#threadproxyprototypepost) で行います
    - ポストバック機能はありません

    ```
    +--------+                              |                       +-------------+
    | Thread |                              |                       | ThreadProxy |
    +---+----+                              |                       +------+------+
        |                                   |                              |
        |  Thread.post()                    |                              |
       [A]--------------------------------------------------------------> [B]
        |                                   |                              |
        |                                   |          ThreadProxy.post()  |
       [D] <--------------------------------------------------------------[C]
        |                                   |                              |
        |                                   |                              |


    <<MainPage>>                            |   <<Worker>>
    ========================================|=============================================
                                            |
    thread = new Thread("worker.js",        |   proxy = new ThreadProxy(function(args, event) {
                        function(args) {    |       // [B]
        // [D]                              |       proxy.post(); // [C]
    });                                     |   }, function(yes, no) { yes(); });
    thread.post(); // [A]                   |
    ```

- ワーカースレッドのライフサイクル(生成,終了,異常終了)をサポートします
    - ワーカースレッドの強制終了や終了理由([exitCode](./ExitCode))を取得できます
    - ワーカースレッドに安全に終了する機会を与えます。ワーカースレッドは終了を拒否することも可能です

    ```
    +--------+              +-------------+  +-------------+  +-------------+  +-------------+
    | Thread |              | ThreadProxy |  | ThreadProxy |  | ThreadProxy |  | ThreadProxy |
    +---+----+              +------+------+  +------+------+  +------+------+  +------+------+
        |                          |                |                |                |
        |     ThreadProxy.close()  |                |                |                |
        |<-------------------------+                |                |                |
        |                          x                |                |                |
        |     throw new Error()                     |                |                |
        |<------------------------------------------+                |                |
        |                                           x                |                |
        |     unchaught exception                                    |                |
        |     (maybe script error)                                   |                |
        |<-----------------------------------------------------------+                |
        |                                                            x                |
        |                               Thread.close()                                |
        +---------------------------------------------------------------------------->| closeRequestHandler
        |                                                                             +------+
        |                                                                             |      | yes() or no()
        |                               postMessage("YES") or postMessage("NO")       |<-----+
        |<----------------------------------------------------------------------------+
        |                                                                             x
        |
    ```

- スレッドプールをサポートします
    - スレッドプールにワーカースレッドを登録し、輪番でジョブを割り当てる事ができます


    ```
    +------------+              +--------+ +--------+
    | ThreadPool |              | Thread | | Thread |
    +-----+------+              +----+---+ +----+---+
          |                          |          |
          |                          |          |
          |  ThreadPool#add(Thread)  |          |
         [B] <----------------------[A]         |
          |                          |          |
          |  ThreadPool#add(Thread)  |          |
         [D] <---------------------------------[C]
          |                          |          |
          |                          |          |
          |                          |          |
          |    ThreadPool#post()     |          |
         [E]----------------------> [F]         |
          |                          |          |
          |    ThreadPool#post()     |          |
         [G]---------------------------------> [H]
          |                          |          |
          |    ThreadPool#post()     |          |
         [I]----------------------> [J]         |
          |                          |          |
          |                          |          |


    <<MainPage>>                            |   <<Worker>>                                          |   <<Worker>>
    ========================================|=======================================================|===========================================
                                            |                                                       |
    pool = new ThreadPool();                |                                                       |
    thread1 = new Thread("worker.js");//[A] |   proxy = new ThreadProxy(function(args, event) {     |
    pool.add(thread1); // [B]               |       // [F][J]                                       |
                                            |   }, function(yes, no) { yes(); });                   |
    thread2 = new Thread("worker.js");//[C] |                                                       |   proxy = new ThreadProxy(function(args, event) {
    pool.add(thread2); // [D]               |                                                       |       // [H]
                                            |                                                       |   }, function(yes, no) { yes(); });
    pool.post();  // [E]                    |                                                       |
    pool.post();  // [G]                    |                                                       |
    pool.post();  // [I]                    |                                                       |
    ```


## WebWorkers を学ぶ

Thread.js を理解するために、
JavaScript におけるスレッドモデル(WebWorkers) について以下のポイントを抑えておくと良いでしょう。

- まずは、HTML5 Rocks の記事 [ウェブ ワーカーの基本](http://www.html5rocks.com/ja/tutorials/workers/basics/) を読みましょう

- [Thread#post](./Thread#threadprototypepost) で送信するメッセージは [Structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) によって、自動的にコピーが作成されポストされます
    - [Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある型を渡す事ができますが、
      Functionや自作したクラスのインスタンスなどはそのままでは渡せません。例外が発生します
    - Structured cloneで直接サポートされていない型を使用する場合は、[MessagePack の独自形のサポート](https://github.com/uupaa/MessagePack.js/wiki#user_defined_type)の使用を検討してください。
    - 大量の配列を渡す場合は、[Transferable Object](https://developer.mozilla.org/ja/docs/Web/API/Transferable) の利用を検討してください

- 次々とメッセージを流し込む事ができます
    - 一つのワーカースレッドに対して次々とメッセージをpostできます
    - ワーカースレッドからメインスレッドに対しても、次々とメッセージをpostできます
    - メッセージはキューイングされ、一つの Worker Context に対して複数のプログラムカウンタが生成されている状態と考えると分かりやすいかもしれません

- 同時に大量のワーカースレッドを生成するとブラウザがクラッシュします
    - 同時に作成できる数はモバイルデバイスで毎に異なります
    - [安全性を考慮し16個程度に留めてください](https://gist.github.com/uupaa/cccb6a277ee1efc95a30)




