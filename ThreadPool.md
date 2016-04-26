ThreadPool は MainThread 上で動作するように設計されたクラスです。

## API

- [new ThreadPool](#new-threadpool) スレッドプールを作成します
- [ThreadPool#post](#threadpoolprototypepost) プールされている Thread を順番に使用しワーカースレッドにメッセージを送信します
- [ThreadPool#add](#threadpoolprototypeadd) スレッドプールに Thread のインスタンスを追加します
- [ThreadPool#remove](#threadpoolprototyperemove) スレッドプールから Thread のインスタンスを削除します
- [ThreadPool#clear](#threadpoolprototypeclear) スレッドプールをクリアします

## new ThreadPool

new ThreadPool(threads:ThreadArray = []):ThreadPool は、[Thread](./Thread#new-thread) のインスタンスを格納するスレッドプールを作成します。

```js
var pool = new ThreadPool([
            new Thread("worker.js"),
            new Thread("worker.js"),
            new Thread("worker.js"),
        ]);

pool.post(["HELLO"], null, function postbackMessageHandler(args) {
});
```


## ThreadPool.prototype.post

ThreadPool#post(args:Any, transfer:TransferableObjectArray = null, postbackMessageHandler:Function = null):void は、ワーカースレッドにメッセージを送信します。  

このメソッドは、スレッドプール内のスレッドを順番に使い [Thread#post](./Thread#threadprototypepost) を行います。
引数についても [Thread#post](./Thread#threadprototypepost) と同様です。


## ThreadPool.prototype.add

ThreadPool#add(thread:Thread):this は、スレッドプールに thread を追加します。  
既に追加済みのスレッドや none active なスレッドは追加せず無視します。

## ThreadPool.prototype.remove

ThreadPool#remove(thread:Thread):this は、スレッドプールから thread を削除します。  
存在しない thread を指定してもエラーにはならず無視します。

## ThreadPool.prototype.clear

ThreadPool#clear():void は、スレッドプールから全ての thread を削除します。


