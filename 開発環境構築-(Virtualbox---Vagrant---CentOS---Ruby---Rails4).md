# はじめに

Rails開発環境をVirtualbox + Vagrantで構築した仮想環境のCentOS上に作ります。

できるだけ覚えることは少ない方がよいかと、最初はWindows上に構築する事も考えましたが、最終的に動かす環境と近い方がトラブルも少ないだろうと考え、今回は仮想のCentOSを基盤にし、仮想ゲストとホストの共有フォルダ上にソースを置いて、エディタでの開発はWindows上で行う形を考えています。


# 参考にしたページ

> 【Windows7】VirtualBox ＋ Vagrant ＋ Ruby + Rails4 開発環境の構築【初心者必見】
> http://qiita.com/Gin326M/items/01c8aef45f9a55b9b028

インストールからrailsのscaffold作成まではエラーなしで進んだものの、
rails serverを起動して、ホスト側のブラウザからアクセスするところで、「ERR_CONNECTION_RESET」でアクセスできず。
というところで止まっています。

Windows10環境で動作させるためにVirtualbox、Vagrant共に最新バージョンを使用している影響かもしれません。
Windows7環境なら上手く動作する可能性もあります。

開発環境の整備にもう少し時間が掛かりそうです。

→ デフォルトでは、外部からアクセスできないそうです。
　rails server --binding=0.0.0.0
  でサーバーを起動すれば、外部からアクセスできるようになります。
  