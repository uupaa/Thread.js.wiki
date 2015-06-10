ThreadProxy の API の一覧です。  

- [new ThreadProxy](#new-threadproxy) インスタンスを作成します
- [event.postback](#eventpostback) メッセージを[ポストバック](./Postback)します。
- [ThreadProxy#post](#threadproxyprototypepost) メインスレッドにメッセージを送信します
- [ThreadProxy#close](#threadproxyprototypeclose) ワーカースレッドを終了します


## new ThreadProxy

new ThreadProxy(...) は、ThreadProxy のインスタンスを返します。ThreadProxy クラスは WebWorkers で使用します。メインスレッドの中では使用できません。

```js
function ThreadProxy(postMessageHandler,    // @arg Function - post message handler. postMessageHandler(args:AnyArray, event:Event):void
                     closeRequestHandler) { // @arg Function - close request handler. closeRequestHandler(yes:Function, no:Function):void
}
```

- postMessageHandler には postMessageHandler(args:AnyArray, event:Event):void を引数にとるコールバック関数を指定します
    - postMessageHandler は [Thread#post](./Thread#threadprototypepost) から呼ばれます
    - args には、Thread#post から渡された args がそのまま格納されています
- closeRequestHandler には closeRequestHandler(yes:Function, no:Function):void を引数にとるコールバック関数を指定します
    - closeRequestHandler は [Thread#close](./Thread#threadprototypeclose) から呼ばれます
    - 速やかに終了処理を行い yes() を実行すると、ワーカースレッドを安全に終了することができます
    - 即座に終了できない場合は no() を実行すると、終了要求を拒否できます。
    - 非同期処理を実行中などで終了できない場合は no() を実行し、安全に終了可能になったタイミングで [ThreadProxy#close](#threadproxyprototypeclose) を実行し、自分自身を終了させてください
    - [Thread#close](./Thread#threadprototypeclose) で指定された timeout 時間を過ぎても yes() または no() を実行しない場合は、ワーカースレッドが強制終了します

```js
var thread = new ThreadProxy(function postMessageHandler(args, event) {
    }, function closeRequestHandler(yes, no) {
        yes();
    });

```

## ThreadProxy.prototype.post

ThreadProxy#post(...) は、メインスレッドにメッセージを送信します。

```js
function ThreadProxy_post(args,       // @arg AnyArray = null
                          transfer) { // @arg TransferableObjectArray = null - [ArrayBuffer, CanvasPorxy, MessagePort, ...]
}
```

- args には [Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある任意の値を配列で指定可能です
- transfer の要素に ArrayBuffer を指定すると、ArrayBuffer の所有権をワーカースレッドに譲渡することで、ゼロコピーを実現できます。[Transferable](./Transferable) を参照してください



## ThreadProxy.prototype.close

ThreadProxy#close():void を行うとワーカースレッドを終了させる事ができます。

- ワーカースレッド自身を終了させ、メインスレッドの [closeMessageHandler](./Thread#new-thread)([exitCode](./ExitCode)) コールバックします
    - exitCode は Thread.EXIT_OK になります

[こちらの例](./Examples#close-thread-by-workerthread) を参照してください。

