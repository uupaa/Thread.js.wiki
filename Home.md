Thread.js は JavaScript の [WebWorkers](http://caniuse.com/#feat=webworkers) の機能をラップし、より使いやすい形で提供するラッパーライブラリです。  

## MainThread and WorkerThread

Thread.js では、メインスレッドとワーカースレッドの2種類のスレッドが登場します。

- メインスレッドは `<script>` から呼ばれるスレッドです
- ワーカースレッドは、new Worker(...) で生成し、メインスレッドと並列に実行することができるスレッドです

## Thread.js Features
Thread.js が提供する機能は以下の通りです。

- メインスレッドとワーカースレッド間でメッセージのやり取りができます
- ワーカースレッドのライフサイクルをサポートします
    - ワーカースレッドの生成と終了をサポートします
    - ワーカースレッドの強制終了や終了理由(exitCode)を取得できます
    - ワーカースレッドに安全に終了する機会を与えます。ワーカースレッドは終了を拒否することも可能です
- スレッドプールをサポートします
    - スレッドプールに登録したワーカースレッドに順番にジョブを割り当てられます

## まずは WebWorkers を学ぶ

Thread.js を使いこなすためには、前提となる WebWorkers の以下のポイントを抑えておくと良いでしょう。

- まずは、HTML5 Rocks の記事 [ウェブ ワーカーの基本](http://www.html5rocks.com/ja/tutorials/workers/basics/) を読みましょう

- [Thread#post](./Thread#threadprototypepost) で送信するメッセージは [Structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) によって、自動的にコピーが作成されポストされます
    - [Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある型を渡す事ができますが、
      Functionや自作のクラスインスタンスなどはそのままでは渡せません。例外が発生します
    - Structured cloneで直接サポートされていない型を使用する場合は、[Codec.MessagePack](https://github.com/uupaa/Codec.js/wiki/MessagePack)の使用を検討してください。
    - 大量の配列を渡す場合は、[Transferable Object](https://developer.mozilla.org/ja/docs/Web/API/Transferable) の利用を検討してください

- メッセージのやり取りは一方的に次々に行う事ができます。
    - 一つのワーカースレッドに対して次々とメッセージをpostできます。  
      反対にワーカースレッドからメインスレッドに対しても、次々とメッセージをpostできます
    - メッセージはキューイングされ、一つの Worker Context に対して複数のプログラムカウンタが生成されている状態と考えると分かりやすいかもしれません

- 同時に大量のワーカースレッドを生成するとブラウザがクラッシュします
    - 同時に作成できる数はモバイルデバイスで毎に異なります
    - [安全性を考慮し16個程度に留めてください](https://gist.github.com/uupaa/cccb6a277ee1efc95a30)

