[Thread#post](./Thread#threadprototypepost) の第三引数(postbackMessageHandler) を指定し、ワーカースレッド側で、event.postback を使いメッセージをメインスレッドに送り返す機能をポストバックと呼びます。

ポストバックを使うと、ワーカースレッドでメッセージを処理した結果をメインスレッドに送り返す事ができます。


-------------

以下は、ポストバックを使いワーカースレッドで value の値を2倍にする例です。

```js
var thread = new Thread("worker.js");

thread.post([1, 1], null, postbackMessageHandler);
thread.post([2, 2], null, postbackMessageHandler);

function postbackMessageHandler(args, event) {
    console.log({ source: args[0], result: args[1] }); // { source: 1, result: 2 }
                                                       // { source: 2, result: 4 }
});
```

```js
/// worker.js
var proxy = new ThreadProxy(function(args, event) {
        event.postback( [ args[0], args[1] * 2 ] ); // value の値を2倍にして返します
    });
```
