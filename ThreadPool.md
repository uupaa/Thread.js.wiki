Thread.js の ThreadPool API の一覧です。  
使い方については [Examples](./Examples) も参照してください。

- [new ThreadPool](#threadpool) スレッドプールを作成します
- [ThreadPool#post](#threadpoolprototyperepost) プールされている何れかの Thread を使いワーカースレッドにメッセージを送信します
- [ThreadPool#add](#threadpoolprototypeadd) スレッドプールに Thread のインスタンスを追加します
- [ThreadPool#remove](#threadpoolprototyperemove) スレッドプールから Thread のインスタンスを削除します
- [ThreadPool#clear](#threadpoolporottypeclear) スレッドプールをクリアします

## ThreadPool

new ThreadPool(threads:ThreadArray = []):ThreadPool は、[Thread](./Thread#new-thread) のインスタンスを格納するスレッドプールを作成します。

```js
var pool = new ThreadPool([
            new Thread("worker.js"),
            new Thread("worker.js"),
            new Thread("worker.js"),
        ]);

pool.post(["HELLO"]);
```


## ThreadPool.prototype.post

ThreadPool#post(args:AnyArray, postback:Function = null, transfer:TransferableObjectArray = null):void は、ワーカースレッドにメッセージを送信します。  
引数は詳細は [Thread](./Thread#threadprototypepost) を参照してください。

このメソッドは、スレッドプール内のスレッドを順番に使い [Thread#post](#threadprototypepost) を行います。


## ThreadPool.prototype.add

ThreadPool#add(thread:Thread):this は、スレッドプールに thread を追加します。  
既に追加済みのスレッドや none active なスレッドは追加せず無視します。

## ThreadPool.prototype.remove

ThreadPool#remove(thread:Thread):this は、スレッドプールから thread を削除します。  
存在しない thread を指定してもエラーにはならず無視します。

## ThreadPool.prototype.clear

ThreadPool#clear():void は、スレッドプールから全ての thread を削除します。

