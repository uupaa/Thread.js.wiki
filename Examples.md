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

こちらは、ワーカースレッドのコードです。  
メッセージを受けて加工し、メインスレッドに送り返します。

```js
// SimpleThread.js

var thread = new Thread("", function(event, key, value) {
        // "HELLO" を受け取り "HELLO WORLD" に加工して送り返します
        thread.post(event, key, value + " WORLD");
    });
```

post() の key と value には Object, Array, 文字列, 数値など任意の値を指定できます( [一部使用できない型もあります](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) )。


## Postback

もうちょっと複雑な例です。この例では、結果を個別に受け取る仕組み(ポストバック)を利用し、value の値を 2倍にしています。

```js
var thread = new Thread("PostbackThread.js");

thread.post(null, 1, 1, null, postbackHandler);
thread.post(null, 2, 2, null, postbackHandler);

function postbackHandler(event, key, value) {
    console.log({ source: key, result: value }); // { source: 1, result: 2 }, { source: 2, result: 4 }
}
```

```js
// PostbackThread.js

var thread = new Thread("", function(event, key, value) {
        thread.post(event, key, value * 2); // value の値を2倍にして返します
    });
```

## Transferable

post(, key, value ) の key と value の値は、実は毎回コピーが行われています。  
この仕組は [Structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) と呼ばれています。

この Structured clone によるクローニングは少量のデータにおいては十分に高速ですが、実は物量に比例して遅くなってしまうため、 

- 画像処理やZipファイルのデコード結果など、大量のメモリはどうやって扱ったら良いの?
- 通信による大量のメモリコピーを発生させたくない場合はどうしたら良いの?
- 大量のデータを扱ってもパフォーマンスは大丈夫なの?

といった心配をしてしまう方もいる事でしょう。

幸いにも Thread.js には、Transferable Object という仕組みが実装されており、この仕組を使うとメモリの所有権を他のスレッドに譲渡することができます。  
C/C++をご存知の方は、メモリの先頭ポインタを渡すと考えるとイメージをつかみやすいでしょう。

Transferable Object を使うと、メッセージのやり取りにおけるメモリのコピーを抑止しゼロコピーを実現することができます。

### MainThread to WorkerThread
この例では、メインスレッド上の TypedArray の配列をワーカースレッドに譲渡しています。  

Transferable Object の機能を使うために、post の 第三引数(value) には ArrayBuffer を指定し、第四引数には `[ArrayBuffer]` を指定しています。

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


