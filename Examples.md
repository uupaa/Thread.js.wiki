Thread.js の使い方について、例を交えながら説明していきます。

## Simple

メインスレッドからワーカースレッドにメッセージ "HELLO" を渡し、ワーカースレッドで "HELLO WORLD" に加工したものを送り返す、もっともシンプルな例です。

以下は、メインスレッドのコードです。  
ワーカースレッドにメッセージを送り、結果を表示します。

```js
var thread = new Thread("SimpleThread.js", function(event, key, value) {
        console.log(value); // -> "HELLO WORLD";
    });

var key = 0;
var value = "HELLO";

thread.post(null, key, value); // ワーカースレッドに "HELLO" を送る
```

[Thread#post](./threadprototypepost) の key と value には Object, Array, 文字列, 数値など基本的な型の他に、
[このエントリに書かれている型を使用できます](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types)。

一方こちらは、ワーカースレッドのコードです。  
メッセージを受けて加工し、メインスレッドに送り返します。

```js
// SimpleThread.js

var thread = new Thread("", function(event, key, value) {
        // "HELLO" を受け取り "HELLO WORLD" に加工して送り返します
        thread.post(event, key, value + " WORLD");
    });
```


## Postback

もうちょっと複雑な例です。この例では、結果を個別に受け取る仕組み(ポストバック)を利用し、value の値を 2倍にしています。

```js
var thread = new Thread("PostbackThread.js");

thread.post(null, 1, 1, null, postbackHandler);
thread.post(null, 2, 2, null, postbackHandler);

function postbackHandler(event, key, value) {
    console.log({ source: key, result: value }); // { source: 1, result: 2 }
                                                 // { source: 2, result: 4 }
}
```

```js
// PostbackThread.js

var thread = new Thread("", function(event, key, value) {
        thread.post(event, key, value * 2); // value の値を2倍にして返します
    });
```

## Transferable

[Thread#post](./threadprototypepost)(, key, value ) の key と value の値は、実は毎回コピーが行われています。  
この仕組は [Structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) と呼ばれています。

この Structured clone によるクローニングは少量のデータにおいては十分に高速ですが、物量に比例して遅くなってしまうため、

- 画像処理やデコードの結果など、大量のメモリを扱う場合はどうしたら良いの?
- 大量のデータを扱ってもパフォーマンスは大丈夫なの?

といった心配をしてしまう方もいる事でしょう。

幸いにも Thread.js では [Transferable Object](https://developer.mozilla.org/ja/docs/Web/Guide/Performance/Using_web_workers) という仕組みを使用できます。  
この仕組を使うとメモリをコピーせずに、所有権だけを他のスレッドに譲渡することができます。  
(C/C++をご存知の方は、メモリの先頭ポインタを渡すと考えるとイメージがつかみやすいでしょうか)

Transferable Object を使うと、不要なメモリコピーを抑止する事ができます。

### MainThread to WorkerThread
この例では、メインスレッド上の TypedArray(Uint8Array) の配列をワーカースレッドに譲渡しています。  

Transferable Object の機能を使うために、[Thread#post](./threadprototypepost) の第四引数に `[ArrayBuffer]` を指定しています。

```js
var thread = new Thread("TransferableThread1.js", function(event, key, value) {
    });

var u8 = new Uint8Array(1024);

thread.post(null, 1, u8.buffer, [u8.buffer]);
```

```js
// TransferableThread1.js

var thread = new Thread("", function(event, key, value) {
        var u8 = new Uint8Array(value);
         ;
    });
```

### WorkerThread to MainThread

以下は、上記と反対に、ワーカースレッドのメモリをメインスレッドに譲渡する例です。


ワーカースレッドにURL( http://example.com/a.png )を渡し、
ワーカースレッド上で読み込みとデコードを行い、
デコードした結果をメインスレッドに返します。

```js
var thread = new Thread("TransferableThread2.js", function(event, key, value) {
        var u8 = new Uint8Array(value);
            :
    });

thread.post(null, 1, "http://example.com/a.png");
```

```js
// TransferableThread2.js

var thread = new Thread("", function(event, key, value) {
        var url = value;

        var xhr = new XMLHttpRequest();
        xhr.responseType = "arraybuffer";
        xhr.onload = function() {
            callback(xhr.response, url);
        };
        xhr.open("GET", url);
        xhr.send();

        function loaded(arrayBuffer, url) {
            var png = PNG.decode(arrayBuffer);

            thread.post(event, key, png.buffer, [png.buffer]);
        }
    });
```

## Close

Thread.js では、ワーカースレッドをメインスレッド側から終了させる事が可能です(この例では説明しませんが強制終了させる事もできます)。

### Close Thread by MainThread

以下は、ワーカースレッドをメインスレッド側からクローズする例です。  

new Thread(src, handlePost, handleClose) のようにすることで、メインスレッド側ではワーカースレッドの終了状態(exitCode)を取得したり、
ワーカースレッド側ではメインスレッドからの終了要求への応答(YES, NO)を制御することが可能になります。


```js
var thread = new Thread("CloseThread1.js", function(event, key, value) {
    }, function(exitCode) {
        switch (exitCode) {
        case EXIT_OK:      // 正常終了しました
        case EXIT_ERROR:   // ワーカースレッドでエラーが発生したため終了しました
        case EXIT_FORCE:   // ワーカースレッドを強制終了しました
        case EXIT_TIMEOUT: // ワーカースレッドの終了処理が応答を返さなかったため強制終了しました
        }
    });

thread.close();
```

ワーカースレッド側のコードです。 new Thread("", handlePost, handleClose) の handleClose の中で、メインスレッドからの要求に応答しています。

```js
// CloseThread1.js

var thread = new Thread("", function(event, key, value) {
    }, function(yes, no) {
        // 必要な終了処理を行い、安全に終了できる場合は yes() を実行します。
        yes();

        // 終了要求を拒否する場合は no() を実行します。
        // no();
    });
```

### Close Thread by WorkerThread

以下は、ワーカースレッドが自分自身を終了させる例です。


TODO:


