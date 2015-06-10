[Thread](./Thread#new-thread) の closeMessageHandler(exitCode) でワーカースレッドの終了コードを取得できます。

| exitCode            | value |         |
|---------------------|-------|---------|
| Thread.EXIT_OK      | 0     | ワーカースレッドは正常終了しました |
| Thread.EXIT_ERROR   | 1     | 例外が発生したためワーカースレッドを強制終了しました |
| Thread.EXIT_FORCE   | 2     | ユーザの指示でワーカースレッドを強制終了しました。<br />Thread#close(-1) による強制終了で、この終了コードで発生します |
| Thread.EXIT_TIMEOUT | 3     | タイムアウトしたためワーカースレッドを強制終了しました。<br />Thread#close(timeout) で、この終了コードが発生します |
