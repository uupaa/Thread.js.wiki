Thread は MainThread 上で動作するように設計されたクラスです。

## Namespace

Entity of Thread module is located in the global.WebModule.Thread.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> Thread モジュールの実体は、global.WebModule.Thread にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.Thread でもアクセス可能になります。




## API

Thread.js の API の一覧です。[ユースケース](./Examples) も参照してください。

- [new Thread](#new-thread) インスタンスを作成します
- [Thread#post](#threadprototypepost) ワーカースレッドにメッセージを送信します
- [Thread#close](#threadprototypeclose) ワーカースレッドを終了します
- [Thread#active](#threadprototypeactive) ワーカースレッドがアクティブならtrueになります

## new Thread

new Thread(...) は Thread インスタンスを生成します。Thread クラスはメインスレッドで使用します。WebWorkers の中では使用できません。

```js
function Thread(script,                // @arg URLString - Workers script
                postMessageHandler,    // @arg Function = null - post message handler. postMessageHandler(args:Any, event:Event):void
                closeMessageHandler) { // @arg Function = null - close message handler. closeMessageHandler(exitCode:Integer):void
}
```

- postMessageHandler にはコールバックされる関数 function(args:Any, event:Event):void を指定します
    - この関数は [ThreadProxy#post](./ThreadProxy#threadproxyprototypepost) から呼ばれます
    - args には、ThreadProxy#post から渡された args がそのまま格納されています
- closeMessageHandler にはコールバックされる関数 function([exitCode](./ExitCode):Integer):void を指定します
    - この関数はワーカースレッドが終了したタイミングで呼ばれます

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
function Thread_post(args,                     // @arg Any = null - arguments
                     transfer,                 // @arg TransferableObjectArray = null - [ArrayBuffer, CanvasPorxy, MessagePort, ...]
                     postbackMessageHandler) { // @arg Function = null - postback message handler. postbackMessageHandler(args:Any, event:Event):void
}
```

- args には [Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある任意の値を指定できます
- transfer の要素に ArrayBuffer を指定すると、ArrayBuffer の所有権をワーカースレッドに譲渡することで、ゼロコピーを実現できます。[Transferable](https://github.com/uupaa/Thread.js/wiki/Transferable) を参照してください
- postbackMessageHandler にはコールバックされる関数 function(args:Any, event:Event):void を指定できます
    - この関数は [ポストバック](./Postback) のタイミングで呼ばれます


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

- Thread#close(...) を実行すると、ThreadProxy の [closeRequestHandler](./ThreadProxy#new-threadproxy)(yes, no) が呼ばれます
    - [メインスレッドからワーカースレッドをクローズする](./Examples#close-thread-by-mainthread) を参照してください

- timeout にはワーカースレッドが終了するまでの待機時間をms単位で指定できます。1000を指定すると1秒間待機します
    - 待機時間を過ぎても応答がない場合はワーカースレッドを強制終了し、[exitCode](./ExitCode) を Thread.EXIT_TIMEOUT に設定します
    - timeout に -1 を指定すると即座にワーカースレッドを強制終了し、[exitCode](./ExitCode) を Thread.EXIT_FORCE に設定します
        - -1 を指定した場合は、closeRequestHandler を呼ばずに直接終了させます

[強制終了させる例](./Examples#close-thread-by-mainthread) や [タイムアウトさせる例](./Examples#close-thread-by-timeout) を参照してください。

## Thread.prototype.active

**Thread#active:Boolean** はワーカースレッドが終了していれば false を、終了していなければ true を返します。

```js
var thread = new Thread("worker.js");

thread.close();

setTimeout(function() {
    console.log( thread.active ); // false (maybe)
}, 1000);
```
