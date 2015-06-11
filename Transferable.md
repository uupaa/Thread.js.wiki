[Thread#post](./thread#threadprototypepost)(args) や
[ThreadProxy#post](./threadproxy#threadproxyprototypepost)(args) の args の値は、実は毎回コピーが行われています。

この仕組は [Structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) と呼ばれています。

この Structured clone によるクローニングは少量のデータにおいては十分に高速ですが、送信するデータが増えると物量に比例して遅くなってしまいます。

- 画像処理やデコードの結果など、大量のメモリを扱う場合はどうしたら?
- 大量のデータを扱ってもパフォーマンスは大丈夫?

と心配する方もいるでしょう。

Thread.js は [Transferable Object](https://developer.mozilla.org/ja/docs/Web/Guide/Performance/Using_web_workers) をサポートしており、この仕組を使うとメモリをコピーせず、所有権だけを他のスレッドに譲渡することができます。  
(C/C++をご存知の方はメモリのアドレスを渡す…と考えるとイメージを掴みやすいでしょうか)

Transferable Object を使うと、不要なメモリコピーを抑止することができます。  
大きなメモリをスレッド間で移動させる場合は、できるだけ利用するようにしてください。
