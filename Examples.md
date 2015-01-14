Thread.js の使い方について、例を交えながら説明していきます。

# Index

- [Basic](#simple)
- [Postback](#postback)
- [Transferable](#transferable)
- [Thread Close](#thread-close)
- [MessagePack](#messagepack)

## Basic

メインスレッドからワーカースレッドにメッセージ "HELLO" を渡し、ワーカースレッドで "HELLO WORLD" に加工したものを送り返すシンプルな例です。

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

[Thread#post](./threadprototypepost) の key と value には 数値、文字列 や Object, Array などの基本的な型の他に、
[このエントリに書かれている](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) 型を使用できます。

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

こちらはもうちょっと複雑な例です。  
この例では、結果を個別に受け取る仕組み(ポストバック)を利用し、value の値を 2倍にしています。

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

この Structured clone によるクローニングは少量のデータにおいては十分に高速ですが、送信するデータが増えると物量に比例して遅くなってしまいます。

- 画像処理やデコードの結果など、大量のメモリを扱う場合はどうしたら良いの?
- 大量のデータを扱ってもパフォーマンスは大丈夫なの?

といった心配をしてしまう方もいる事でしょう。

幸いにも Thread.js では [Transferable Object](https://developer.mozilla.org/ja/docs/Web/Guide/Performance/Using_web_workers) を使用できます。  
この仕組を使うとメモリをコピーせず、所有権だけを他のスレッドに譲渡することができます。  
(C/C++をご存知の方はメモリのアドレスを渡す…と考えるとイメージを掴みやすいでしょうか)

Transferable Object を使うと、不要なメモリコピーを抑止する事ができます。

### MainThread to WorkerThread
この例では、メインスレッド上の TypedArray( Uint8Array ) の配列をワーカースレッドに譲渡しています。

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
デコードした結果をメインスレッドに返しています。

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

## Thread Close

Thread.js では、ワーカースレッドをメインスレッド側から終了させる事が可能です。  
また、ワーカースレッドの応答が無くなった場合に備えて、強制終了させる仕組みも備えています。

### Close Thread by MainThread

以下は、ワーカースレッドをメインスレッド側からクローズする例です。  

new Thread(src, handlePost, handleClose) のように、インスタンス作成時に handleClose を用意することで、
メインスレッド側ではワーカースレッドの終了状態(exitCode)を取得し、
ワーカースレッド側ではメインスレッドからの終了要求へ応答(YES, NO)を返すことが可能になります。

```js
var thread = new Thread("CloseThread1.js", function(event, key, value) {
    }, function(exitCode) {
        switch (exitCode) {
        case Thread.OK:      // 正常終了しました
        case Thread.ERROR:   // ワーカースレッドでエラーが発生したため終了しました
        case Thread.FORCE:   // ワーカースレッドを強制終了しました
        case Thread.TIMEOUT: // ワーカースレッドの終了処理が応答を返さなかったため強制終了しました
        }
    });

thread.close();
```

こちらはワーカースレッド側のコードです。handleClose の中で、メインスレッドからの要求に yes() or no() で応答できます。

```js
// CloseThread1.js

var thread = new Thread("", function(event, key, value) {
    }, function(yes, no) {
        // 必要な終了処理を行い、安全に終了できる場合は yes を実行します。
        yes();

        // 終了要求を拒否する場合は no を実行します。
        // no();
    });
```

### Close Thread by WorkerThread

以下は、ワーカースレッドが自分自身を終了させる例です。

```js
var thread = new Thread("CloseThread2.js", null, function(exitCode) {
        switch (exitCode) {
        case EXIT_OK:      // 正常終了しました
        case EXIT_ERROR:   // ワーカースレッドでエラーが発生したため終了しました
        case EXIT_FORCE:   // ワーカースレッドを強制終了しました
        case EXIT_TIMEOUT: // ワーカースレッドの終了処理が応答を返さなかったため強制終了しました
        }
    });

thread.post();
```

ワーカースレッドで [Thread#close](./threadprototypeclose) を呼ぶことで自分自身を終了させます。

```js
// CloseThread2.js

var thread = new Thread("", function() {
        thread.close();
    });
```

### Close Thread by Timeout

メインスレッドからの終了要求に対し、ワーカースレッドが適切に応答を返せない状況もあるかもしれません。  
そのような状況に備えるために、[Thread#close](./threadprototypeclose) にはタイムアウト時間を設定できます。


```js
var thread = new Thread("CloseThread3.js", function(event, key, value) {
    }, function(exitCode) {
        switch (exitCode) {
        case EXIT_OK:      // 正常終了しました
        case EXIT_ERROR:   // ワーカースレッドでエラーが発生したため終了しました
        case EXIT_FORCE:   // ワーカースレッドを強制終了しました
        case EXIT_TIMEOUT: // ワーカースレッドの終了処理が応答を返さなかったため強制終了しました
        }
    });

thread.close(1000); // ワーカースレッドから適切な応答(yes or no)がない場合は、1秒後に強制終了させます。
                    // この場合の exitCode は EXIT_TIMEOUT になります。
```

こちらはワーカースレッド側のコードです。handleClose の中で、メインスレッドからの要求に適切に応答していないため、
このままではタイムアウトしてしまいます。

```js
// CloseThread3.js

var thread = new Thread("", function(event, key, value) {
    }, function(yes, no) {
        // 必要な終了処理を行い、安全に終了できる場合は yes() を実行します。
        // yes();

        // 終了要求を拒否する場合は no() を実行します。
        // no();
    });
```

なおメインスレッドで、Thread#close(-1) とした場合は、即座に強制終了させます。  
この場合の exitCode は EXIT_FORCE になります。

## MessagePack

[Codec.MessagePack](https://github.com/uupaa/Codec.js/wiki/MessagePack) と組み合わせて使用する例です。

```js
    var thread = new Thread("thread11.js");

    var packed = Codec.MessagePack.encode({
            msg: "HELLO",
            date1: new Date(),
            date2: null,
            data: new Uint8Array(10)
        });

    thread.post(null, 1, packed.buffer, [packed.buffer], function(event, key, value) {
        var result = Codec.MessagePack.decode(new Uint8Array(value));
        console.log(result.msg);   // -> "HELLO WORLD";
        console.log(result.date1);
        console.log(result.date2);
        console.log(result.data);
        test.done(pass());
    });
```

```js
// thread11.js

importScripts("../node_modules/uupaa.codec.js/lib/Codec.js");
importScripts("../node_modules/uupaa.codec.js/lib/MessagePack.js");
importScripts("../lib/Thread.js");

var thread = new Thread("", function(event, key, value) {
        var obj = Codec.MessagePack.decode(new Uint8Array(value));

        obj.msg += " WORLD";
        obj.date2 = new Date();
        obj.data.set([ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

        var packed = Codec.MessagePack.encode(obj);

        thread.post(event, key, packed.buffer, [packed.buffer]);
    }, function(yes, no) {
        yes();
    });
```
