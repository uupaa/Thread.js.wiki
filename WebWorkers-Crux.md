## WebWorkers の勘所

Thread.js を使いこなすためには、前提となる WebWorkers の以下のポイントを抑えておくと良いでしょう。

- まずは、HTML5 Rocks の記事 [ウェブ ワーカーの基本](http://www.html5rocks.com/ja/tutorials/workers/basics/) を読みましょう

- ポストするメッセージは [Structured clone algorithm](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) によって、自動的にコピーが作成されポストされます
    - コピーできないオブジェクト(Functionや自作のクラスインスタンスなど)は渡せません。例外が発生します
    - 大量の配列を渡す場合は、[Transferable Objects](https://developer.mozilla.org/ja/docs/Web/API/Transferable) の利用を検討してください
    - Structured clone を自前で行う場合は、 [DataType.js](https://github.com/uupaa/DataType.js/blob/master/lib/Object.js) を参考にしてください

- 一つのワーカースレッドに対して次々にメッセージをpostできます
    - ワーカースレッドからメインスレッドに対しても、次々にメッセージをpostできます
    - メッセージはキューイングされ、一つの Worker Context に対して複数のプログラムカウンタが生成されている状態と考えると分かりやすいかもしれません

- 同時に大量のワーカースレッドを生成するとブラウザがクラッシュします
    - 同時に作成できる数はデバイス毎に異なります
    - 安全性を考慮して16個程度に留めてください
