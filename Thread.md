Thread.js の API の一覧です。  
使い方については [Examples](./Examples) も参照してください。

# Thread API

- Thread.js
    - [new Thread](#new-thread) インスタンスを作成します
    - [Thread#post](#threadprototypepost) スレッドにメッセージを送信します
    - [Thread#close](#threadprototypeclose) ワーカースレッドを終了します
    - [Thread#isAlive](#threadprototypeisalive) ワーカースレッドが動作していればtrueを返します
- ThreadPool.js
    - [new ThreadPool](#threadpool) スレッドプールを作成します
    - [ThreadPool#post](#threadpoolprototyperepost) プールされている何れかの Thread を使いワーカースレッドにメッセージを送信します
    - [ThreadPool#add](#threadpoolprototypeadd) スレッドプールに Thread のインスタンスを追加します
    - [ThreadPool#remove](#threadpoolprototyperemove) スレッドプールから Thread のインスタンスを削除します
    - [ThreadPool#clear](#threadpoolporottypeclear) スレッドプールをクリアします

## new Thread

### in MainThread

メインスレッドで new Thread(...) を行うと、メインスレッド用の Thread インスタンスを生成します。

```js
function Thread(script,        // @arg URLString - Workers script or ""
                handlePost,    // @arg Function = null - handlePost(event:Event, key:Any, value:Any):void
                handleClose) { // @arg Function = null - handleClose(exitCode:Integer):void in MainThread
                               //                     or handleClose(yes:Function, no:Function):void in WorkerThread
}
```

- script には WorkerThread として動作する JavaScript のURLを指定します。
- handlePost には handlePost(event:Event, key:Any, value:Any):void を引数にとるコールバック関数を指定します。
    - handlePost はワーカースレッドで Thread#post(event, key, value) が実行されたタイミングで呼ばれます。
    - key と value には、ワーカースレッドから渡された値が格納されています。
- handleClose には handleClose(exitCode:Integer):void を引数にとるコールバック関数を指定します。
    - handleClose はワーカースレッドが終了したタイミングで呼ばれます。
    - exitCode にはワーカースレッドの終了コードが格納されています。

    | exitCode       | value | note    |
    |----------------|-------|---------|
    | Thread.OK      | 0     | ワーカースレッドは正常終了しました |
    | Thread.ERROR   | 1     | 例外が発生したためワーカースレッドを強制終了しました |
    | Thread.FORCE   | 2     | ユーザの指示でワーカースレッドを強制終了しました。<br />Thread#close(-1) による強制終了で、この終了コードで発生します |
    | Thread.TIMEOUT | 3     | タイムアウトしたためワーカースレッドを強制終了しました。<br />Thread#close(timeout) で、この終了コードが発生します |

```js
var thread = new Thread("thread.js", function(event, key, value) {
        console.log(key, value);
    }, function(exitCode) {
    });

thread.post(null, "HELLO", "WORKER");
```

### in WorkerThread

ワーカースレッドで new Thread(...) を行うと、ワーカースレッド用の Thread インスタンスを生成します。

```js
function Thread(script,        // @arg URLString - Workers script or ""
                handlePost,    // @arg Function = null - handlePost(event:Event, key:Any, value:Any):void
                handleClose) { // @arg Function = null - handleClose(exitCode:Integer):void in MainThread
                               //                     or handleClose(yes:Function, no:Function):void in WorkerThread
}
```

- ワーカースレッドでは script の値は無効です。空文字列("") を指定してください。
- handlePost には handlePost(event:Event, key:Any, value:Any):void を引数にとるコールバック関数を指定します。
    - handlePost はメインスレッドで Thread#post(event, key, value) が実行されたタイミングで呼ばれます
    - key と value には、メインスレッドから渡された値が格納されています。
- handleClose には handleClose(yes:Function, no:Function):void を引数にとるコールバック関数を指定します。
    - handleClose はメインスレッドで thread.close() が実行されたタイミングで呼ばれます。
    - 必要な終了処理を行い yes() を実行すると、ワーカースレッドが安全に終了します。
    - 即座に終了できない場合は no() を実行すると、終了要求を拒否できます。
        - 非同期処理を実行中などは no() を実行し、安全に終了可能になったタイミングで thread.close() を行い自分自身を終了させてください
    - メインスレッド側で指定した timeout 時間を過ぎても yes() または no() を実行しない場合は、ワーカースレッドが強制終了させられる場合があります

```js
var thread = new Thread("", function(event, key, value) {
        thread.post(event, key, value);
    }, function(yes, no) {
        yes();
    });

```

## Thread.prototype.post

### in MainThread

メインスレッドで Thread#post(...) を行うと、ワーカースレッドに key と value を送信します。

```js
function MainThread_post(event,    // @arg Event|null
                         key,      // @arg Any - keyword
                         value,    // @arg Any - value
                         transfer, // @arg TransferableObjectArray = null - [ArrayBuffer, CanvasPorxy, MessagePort, ...]
                         fn) {     // @arg Function = null - postback function

}
```

- メインスレッドでは event に null を指定してください。
- key と value には[Structured cloneがサポートしている型の一覧](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm#Supported_types) にある任意の値を指定できます。
- transfer に ArrayBuffer の配列を指定すると、メモリコピーを抑止できます。
    - [こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#transferable) を参照してください
- fn に ポストバック関数を指定すると、ポストバック機能が利用できます。
    - ポストバック機能は、ワーカースレッドに対してジョブを与え、ワーカースレッドで処理した結果をメインスレッドに送り返し、その結果をポストバック関数で受け取る機能です。
    - ポストバック機能を使ってメッセージを送った場合は、そのジョブに関しては handlePost 関数は呼ばれず、結果が直接ポストバック関数に送られます。
    - ポストバック関数は fn(event:Event, key:Any, value:Any):void の形でコールバックされます
    - [こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#postback) を参照してください。

ワーカースレッドで Thread#post(...) を行うと、メインスレッドに key と value を送信します。

```js
function WorkerThread_post(event,      // @arg Event|null
                           key,        // @arg Any - keyword
                           value,      // @arg Any - value
                           transfer) { // @arg TransferableObjectArray = null - [ArrayBuffer, CanvasPorxy, MessagePort, ...]
}
```

- Thread#post の第一引数(event) には引数で貰った event をそのまま渡してください(省略も可能です)  

    ```js
    var thread = new Thread("", function(event, key, value) {
            thread.post(event, key, value);
        });
    ```

- key, value, transfer はメインスレッドと同様に機能します。

## Thread.prototype.close

### in MainThread

メインスレッドで Thread#close(...) を行うとワーカースレッドを終了します。

```js
function MainThread_close(timeout) { // @arg Integer = 10000 - watch dog timer, -1 is force close.
}
```

- Thread#close() を使用すると、ワーカースレッドの handleClose(yes, no) が呼ばれます。
    - [こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#close-thread-by-mainthread) を参照してください。
- timeout には待機時間をms単位で指定できます。1000を指定すると1秒間待機します。
    - 待機時間を過ぎても応答がない場合はワーカースレッドを強制終了します。
    - timeout に -1 を指定すると即座にワーカースレッドを終了します。
    - -1 を指定した場合は、ワーカースレッドの handleClose(yes, no) をコールバックせず直接終了させます。
    - [こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#close-thread-by-timeout) を参照してください。

### in WorkerThread

ワーカースレッドで Thread#close() を行うとワーカースレッドを終了します。

```js
function WorkerThread_close() {
}
```

- ワーカースレッドで Thread#close() を使用すると、ワーカースレッド自身を終了させ、メインスレッドの handleClose() をコールバックします。
    - exitCode は Thread.OK になります。
    - [こちらの例](https://github.com/uupaa/Thread.js/wiki/Examples#close-thread-by-workerthread) を参照してください。


## Thread.prototype.isAlive

**Thread#isAlive():Boolean** は、メインスレッドで使用できるメソッドです。  
ワーカースレッドが終了していれば false を、終了していなければ true を返します。

<hr />
# ThreadPool

ThreadPool は メインスレッドで使用するクラスです。  
複数のスレッドを集約しておき、ジョブをローテーションで割り振る場合に便利です。

## ThreadPool

new ThreadPool(...) は、Thread のインスタンスを格納するスレッドプールを作成します。

```js
function ThreadPool(threads) { // @arg ThreadArray = [] - [thread, ...]
}
```

## ThreadPool.prototype.add

ThreadPool#add(...) は、スレッドプールに thread を追加します。  
既に追加済みの thread は無視されます。二重登録はされません。

```js
function ThreadPool_add(thread) { // @arg Thread
                                  // @ret this
}
```

## ThreadPool.prototype.remove

ThreadPool#remove(...) は、スレッドプールから thread を削除します。  
存在しない thread を指定してもエラーにはなりません。

```js
function ThreadPool_remove(thread) { // @arg Thread
                                     // @ret this
}
```

## ThreadPool.prototype.clear

ThreadPool#clear() は、スレッドプールから全ての thread を削除します。

```js
function ThreadPool_clear() {
}
```


## ThreadPool.prototype.post

ThreadPool#post(...) は、ワーカースレッドにメッセージを送信します。

```js
function ThreadPool_post(event,    // @arg Event|null
                         key,      // @arg Any - keyword
                         value,    // @arg Any - value
                         transfer, // @arg TransferableObjectArray = null
                         fn) {     // @arg Function = null - postback function.
                                   //      fn(event:Event, key:Any, value:Any):void
}
```

このメソッドは、スレッドプール内のスレッドを順番に使い [Thread#post](#threadprototypepost) を行います。


```js
var pool = new ThreadPool([
            new Thread("worker-thread.js", handlePost, handleClose),
            new Thread("worker-thread.js", handlePost, handleClose),
            new Thread("worker-thread.js", handlePost, handleClose)
        ]);

pool.post(null, 123, "HELLO");
```



