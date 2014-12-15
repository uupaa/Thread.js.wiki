## Thread.js の使用例

以下は、MainThread(MT) から WorkerThread(WT) にメッセージ("HELLO")を渡し、WT で加工したメッセージ("HELLO WORLD")を MT で受け取るコードの例です。

```js
<script src="lib/Thread.js"></script>
<script>
// MainThread.js

var thread = new Thread("WorkerThread.js", function(key, value, postback, event) {
    console.log(value); // -> "HELLO WORLD";
}, function(exitCode, errorMessage) {
});

var key = Date.now() & 0xffffffff;
var value = "HELLO";
thread.post(key, value); // [1] WT に "HELLO" を送る
</script>
```

```js
// WorkerThread.js

importScripts("lib/Thread.js");

var thread = new Thread("", function(key, value, postback, event) { // [2]
    thread.post(key, value + " WORLD"); // [3] MT に "HELLO WORLD" を送る
}, function(ready, cancel) {
});
```

# API

- [new Thread](#thread) インスタンスを作成します
- [Thread#post](#threadprototypepost) WT または MT にメッセージを送信します
- [Thread#close](#threadprototypeclose) WT を終了します
- [Thread#isAlive](#threadprototypeisalive) WT が終了していなければtrueを返します
- [new ThreadPool](#threadpool) スレッドプールを作成します
- [ThreadPool#post](#threadpoolprototyperepost) いずれかの WT にメッセージを送信します
- [ThreadPool#add](#threadpoolprototypeadd) スレッドプールに Thread のインスタンスを追加します
- [ThreadPool#remove](#threadpoolprototyperemove) スレッドプールから Thread のインスタンスを削除します
- [ThreadPool#clear](#threadpoolporottypeclear) スレッドプールをクリアします

## Thread

new Thread(script:URLString, handlePost:Function, handleClose:Function) で Thread インスタンスを生成します。

Thread は MT と WT の両方で使用できますが、一部の動作が異なります。

### MT における動作

script には WT のソースコードのパスを指定します。

handlePost は handlePost(key:UINT32, value:Any, postback:UINT32, event:Event):void を引数にとるコールバック関数を指定します。

key と value は WT の Thread#post(key, value) から渡された値です。

handlePost は WT からのメッセージを受け取ったタイミングでコールバックします。  
WT 終了後に handleClose(exitCode:Integer, errorMessage:String):void の形でコールバックされます。  
exitCode には終了コードが格納されています。  

| exitCode       | value | note    |
|----------------|-------|---------|
| Thread.OK      | 0     | WT は正常終了しました |
| Thread.ERROR   | 1     | 例外が発生したため WT を強制終了しました。<br />詳細は errorMessage に格納されています |
| Thread.FORCE   | 2     | ユーザの指示で WT を強制終了しました。<br />Thread#close(-1) による強制終了で、この終了コードで発生します |
| Thread.TIMEOUT | 3     | タイムアウトしたため WT を強制終了しました。<br />Thread#close(timeout) で、この終了コードが発生します |


### WT における動作

script の値は無効です(無視されます)。

handlePost は handlePost(key:UINT32, value:Any, postback:UINT32, event:Event):void を引数にとるコールバック関数を指定します。

key と value は WT の Thread#post(key, value) から渡された値です。

handlePost は MT からのメッセージを受け取ったタイミングでコールバックします。  
MT からの Thread#close を受けて handleClose(ready:Function, cancel:Function):void の形でコールバックされます。  
WT の終了を許可する場合は ready を、終了を拒否する場合は cancel を実行してください。  

- WT を終了しても問題がない場合は、必要な終了処理を施した後で ready を実行してください(Thread.OK で終了します)
- WT を終了できない場合は、cancel を実行してください。cancel を実行すると MT側の Thread#close 処理は中断されます(WTは終了しません)
- MT 側で指定した timeout 時間を過ぎても ready または cancel を実行しない場合は、WTが強制的に終了します(Thread.TIMEOUT になります)


## Thread.prototype.post

Thread#post(key:UINT32, value:Any, postback:Function = null, transfer:TransferableObjectArray = null):void は、MT ⇔ WT 間でメッセージを送信します。  

### MT における動作

- key には 0x00000000 から 0xffffffff までの任意の値を指定できます
- value には [structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) にある型を指定できます。

通常は value のコピーが作成され送信されますが、value が ArrayBuffer の場合は transfer を指定することでメモリのコピーを作らずに送信できます。

postback に function(key:UINT32, value:Any, postback:UINT32, event:Event):void を指定すると、ポストバック機能が利用できます。

#### ポストバック機能

ポストバック機能は、WT に対してジョブを与え、WT で処理した結果を MT に送り返し、結果を postback 関数で受け取る機能です。

```js
// MainThread.js
var thread = new Thread(..., handlePost, handleClose);

thread.post(1, 2, handlePostback);


function handlePost(key, value, postback, event) {
    // postback 機能を使った場合は、handlePost はコールバックされません
}
function handlePostback(key, value, postback, event) {
    // postback 機能を使った場合は、handlePostback がコールバックされます
    console.log(key);   // 1
    console.log(value); // 4 = 2 * 2
}
```

```js
// WorkerThread.js

importScripts("lib/Thread.js");

var thread = new Thread("", function(key, value, postback, event) {

    thread.post(key, value * 2, postback); // 引数で渡された postback を第三引数に渡します

}, function(ready, cancel) {
});
```


### WT における動作

- key には 0x00000000 から 0xffffffff までの任意の値を指定できます
- value には [structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) にある型を指定できます。

通常は value のコピーが作成され送信されますが、value が ArrayBuffer の場合は transfer を指定することでメモリのコピーを作らずに送信できます。

- WT で transfer を使うためには Thread["ALLOW_TRANSFERABLE_OBJECT"] に true を指定する必要があります
    - Chrome には[MessageChannelの実装に不具合があるため](https://code.google.com/p/chromium/issues/detail?id=334408) transfer はまだ利用できません。

```js
var thread = new Thread(...);

// リテラルを送る
thread.post(123, "HELLO");

// Object を送る
thread.post(234, { a: 1 });

// transfer を使って、ArrayBuffer を送る
var array = new Uint8Array([1,2,3]);
thread.post(0, array.buffer, null, [array.buffer]);
```

## Thread.prototype.close
Thread#close(timeout:Integer = 10000):void は、ワーカースレッドを終了します。


### MT における動作

Thread#close() を使用すると、WT の handleClose(ready, cancel) が呼ばれます。  
timeout には待機時間をms単位で指定できます。1000を指定すると1秒間待機します。  
待機時間を過ぎても応答がない場合は WT を強制終了します。
timeout に -1 を指定すると即座に WT を終了します。  
-1 を指定した場合は、WT の handleClose(ready, cancel) をコールバックしません。

### WT における動作

WT では timeout の値は無効です。
WT で Thread#close() を使用すると、WT 自身を終了させ、MT の handleClose(Thread.OK, "") をコールバックします。

```js
// MainThread.js

var thread = new Thread("WorkerThread.js", function(key, value, postback, event) {
}, function(exitCode, errorMessage) { // [3]
    if (exitCode === Thread.OK) {
        console.log("ワーカースレッドが正常終了しました");
    }
});

thread.close(); // [1] ワーカースレッドの handleClose(ready, cancel) を呼び終了可否を問う
```

```js
// WorkerThread.js

importScripts("lib/Thread.js");

var thread = new Thread("", function(key, value, postback, event) {
}, function(ready, cancel) {
    // データの保存やコネクションのクローズなど
    // 必要な終了処理をここで行います。
    // 終了処理が完了したら、ready または cancel を実行します

    ready(); // [2] 終了が可能な事をメインスレッドに通知
});
```


## Thread.prototype.isAlive

Thread#isAlive():Boolean は、MT で使用するメソッドです。  
WT が終了していれば false を、終了していなければ true を返します。


===============
ThreadPool は MT で使用するクラスです。  
複数のスレッドを集約しておき、ジョブをローテーションで割り振る場合に便利です。

## ThreadPool

new ThreadPool(threads:ThreadArray = []) は、Thread を格納するスレッドプールを作成します。

## ThreadPool.prototype.add

ThreadPool#add(thread):this は、スレッドプールに thread を追加します。  
既に追加済みの thread は無視されます。二重登録はされません。

## ThreadPool.prototype.remove

ThreadPool#remove(thread):this は、スレッドプールから thread を削除します。  
存在しない thread を指定してもエラーにはなりません。

## ThreadPool.prototype.clear

ThreadPool#clear():this は、スレッドプールから全ての thread を削除します。


## ThreadPool.prototype.post

ThreadPool#post(key:UINT32, value:Any, postback:Function = null, transfer:TransferableObjectArray = null):void は、WT にメッセージを送信します。  

このメソッドは、スレッドプール内のスレッドを順番に使い [Thread#post](#threadprototypepost) を行います。


```js
var pool = new ThreadPool([
            new Thread("worker-thread.js", handlePost, handleClose),
            new Thread("worker-thread.js", handlePost, handleClose),
            new Thread("worker-thread.js", handlePost, handleClose)
        ]);

pool.post(123, "HELLO");
```

