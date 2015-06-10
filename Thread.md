Thread.js の API の一覧です。[Examples](./Examples) も参照してください。

- Thread.js
    - [new Thread](#new-thread) インスタンスを作成します
    - [Thread#post](#threadprototypepost) ワーカースレッドにメッセージを送信します
    - [Thread#close](#threadprototypeclose) ワーカースレッドを終了します
    - [Thread#active](#threadprototypeactive) ワーカースレッドがアクティブならtrueになります

## new Thread

new Thread(...) は Thread インスタンスを生成します。Thread クラスはメインスレッドで使用します。WebWorkers の中では使用できません。

```js
function Thread(script,                // @arg URLString - Workers script
                postMessageHandler,    // @arg Function = null - post message handler. postMessageHandler(args:AnyArray, event:Event):void
                closeMessageHandler) { // @arg Function = null - close message handler. closeMessageHandler(exitCode:Integer):void
}
```

- postMessageHandler には postMessageHandler(args:AnyArray, event:Event):void を引数にとるコールバック関数を指定します
    - postMessageHandler は [ThreadProxy#post](./ThreadProxy#threadproxyprototypepost) から呼ばれます
    - args には、ThreadProxy#post から渡された args がそのまま格納されています
- closeMessageHandler には closeMessageHandler([exitCode](#exitcode):Integer):void を引数にとるコールバック関数を指定します
    - closeMessageHandler はワーカースレッドが終了したタイミングで呼ばれます

```js
var thread = new Thread("worker.js", function postMessageHandler(args, event) {
        console.log(args);
    }, function closeMessageHandler(exitCode) {
        if (exitCode !== Thread.EXIT_OK) {
            alert("error: " + exitCode);
        }
    });

thread.post(["HELLO", "WORKER"]);
```


## Thread.prototype.post

Thread#post(...) は、ワーカースレッドにメッセージを送信します。

```js
function Thread_post(args,                     // @arg AnyArray = null - arguments
                     transfer,                 // @arg TransferableObjectArray = null - [ArrayBuffer, CanvasPorxy, MessagePort, ...]
                     postbackMessageHandler) { // @arg Function = null - postback message handler. postbackMessageHandler(args:AnyArray, event:Event):void
}
```

- args には [Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある任意の値を配列で指定可能です
- transfer の要素に ArrayBuffer を指定すると、ArrayBuffer の所有権をワーカースレッドに譲渡することで、ゼロコピーを実現できます。[こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#transferable) を参照してください
- postbackMessageHandler には postbackMessageHandler(args:AnyArray, event:Event):void を引数にとるコールバック関数を指定できます
    - [ポストバック](#postback)があった場合に postbackMessageHandler(args:AnyArray, event:Event):void の形でコールバックされます


```js
<script src="lib/WebModule.js"></script>
<script src="lib/Thread.js"></script>
<script>

/// index.html
var thread = new Thread("worker.js", function postMessageHandler(args, event) {
        console.log(args[0]); // "HELLO POST";
    }, function closeMessageHandler(exitCode) {
        //
    });

thread.post(["Job1"]);
thread.post(["Job2"], null, function postbackMessageHandler(args, event) {
    console.log(args[0]); // "HELLO POSTBACK";
});
</script>
```

```js
/// worker.js
importScript(./lib/WebModule.js");
importScript(./lib/ThreadProxy.js");

var proxy = new ThreadProxy(function postMessageHandler(args, event) {
        switch (args[0]) {
        case "Job1": proxy.post("HELLO POST"); break;
        case "Job2": event.postback("HELLO POSTBACK");
        }
    }, function closeRequestHandler(yes, no) {
        //
    });
```

## Thread.prototype.close

Thread#close(timeout:Integer = 10000):void を行うとワーカースレッドを終了させる事ができます。

- Thread#close() を使用すると、ThreadProxy の [closeRequestHandler](./ThreadProxy#closeRequestHandler)(yes, no) が呼ばれます
- timeout にはワーカースレッドが終了するまでの待機時間をms単位で指定できます。1000を指定すると1秒間待機します
    - 待機時間を過ぎても応答がない場合はワーカースレッドを強制終了し、[exitCode](#exitcode) を Thread.EXIT_TIMEOUT に設定します
    - timeout に -1 を指定すると即座にワーカースレッドを強制終了し、[exitCode](#exitcode) を Thread.EXIT_FORCE に設定します
        - -1 を指定した場合は、closeRequestHandler を呼ばずに直接終了させます

[強制終了する例](./Examples#close-thread-by-mainthread) や [タイムアウトさせる例](./Examples#close-thread-by-timeout) を参照してください。

## Thread.prototype.active

**Thread#active:Boolean** はワーカースレッドが終了していれば false を、終了していなければ true を返します。

## Postback

Thread#post の第三引数(postbackMessageHandler) を指定し、ワーカースレッド側で、event.postback を使いメッセージをメインスレッドに送り返す機能をポストバックと呼びます。

ポストバックを使うと、ワーカースレッドでメッセージを処理した結果をメインスレッドに送り返す事ができます。

[こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#postback) も参照してください。


## Exit code

exit code はワーカースレッドの終了コードです。

| exitCode            | value |         |
|---------------------|-------|---------|
| Thread.EXIT_OK      | 0     | ワーカースレッドは正常終了しました |
| Thread.EXIT_ERROR   | 1     | 例外が発生したためワーカースレッドを強制終了しました |
| Thread.EXIT_FORCE   | 2     | ユーザの指示でワーカースレッドを強制終了しました。<br />Thread#close(-1) による強制終了で、この終了コードで発生します |
| Thread.EXIT_TIMEOUT | 3     | タイムアウトしたためワーカースレッドを強制終了しました。<br />Thread#close(timeout) で、この終了コードが発生します |
