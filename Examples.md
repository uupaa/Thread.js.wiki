Thread.js の使い方について、例を交えながら説明していきます。

## シンプルな例

メインスレッドからワーカースレッドにメッセージ "HELLO" を渡し、ワーカースレッドで "HELLO WORLD" に加工したものを送り返す例です。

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


## もうちょっと複雑な例(postback)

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

## メモリを効率的に使用する例(Transferable)

時間がかかる処理をワーカースレッドで行い結果を受け取りたい場合に、メモリのコピーがその都度発生してしまうようだと、魅力も半減してしまいます。  
WebWorkers には、Transferable Object という仕組みがあります。この仕組を使うと、メモリの所有権を他のスレッドに譲渡できるため、メモリのコピーが発生しません。

この例では、メインスレッド上の TypedArray の配列をワーカースレッドに譲渡しています。  
反対にワーカースレッド上のメモリをメインスレッドに譲渡することもできます。

post の 第三引数(value) には ArrayBuffer を指定し、第四引数には `[ArrayBuffer]` を指定します。

```js
var thread = new Thread("TransferableThread.js", function(event, key, value) {
    });

var u8 = new Uint8Array(1024);

thread.post(null, 1, u8.buffer, [u8.buffer]);
```

```js
// TransferableThread.js

var thread = new Thread("", function(event, key, value) {
        var u8 = new Uint8Array(value);

    });
```

