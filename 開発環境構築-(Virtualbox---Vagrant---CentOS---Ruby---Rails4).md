# 開発環境構築 (Virtualbox Vagrant CentOS Ruby Rails4)

## はじめに

Rails開発環境をVirtualbox + Vagrantで構築した仮想環境のCentOS上に作ります。

できるだけ覚えることは少ない方がよいかと、最初はWindows上に構築する事も考えましたが、最終的に動かす環境と近い方がトラブルも少ないだろうと考え、今回は仮想のCentOSを基盤にし、仮想ゲストとホストの共有フォルダ上にソースを置いて、エディタでの開発はWindows上で行う形を考えています。


## 参考にしたページ

> 【Windows7】VirtualBox ＋ Vagrant ＋ Ruby + Rails4 開発環境の構築【初心者必見】
> http://qiita.com/Gin326M/items/01c8aef45f9a55b9b028

基本的には上記のリンク先の方法で開発環境を作成できます。
が、一部RubyやRailsのバージョンの指定等でコマンドを変える必要があるので、以下を参考にして読み替えながら進めてください。

### Boxの選択

仮想環境OSのBOXはCentOS 6.7 を使用します。

http://www.vagrantbox.es/

のサイトから

> CentOS 6.7 x64 (Minimal, Puppet 4.2.3, Guest Additions 4.3.30)

のURLをvagrant box add コマンドのパラメーターで指定します。
Box名もCentOS6.7に変更します。

`vagrant box add CentOS6.7 https://github.com/CommanderK5/packer-centos-template/releases/download/0.6.7/vagrant-centos-6.7.box`


### Rubyのインストール

Rubyは2.1系列の最新バージョン 2.1.8 を使用します。
Rubyのインストールの項で、インストールするバージョンの指定を2.1.8に変更します。

`rbenv install -v 2.1.4`

### Railsのインストール

Railsは4.2系列の最新バージョン 4.2.5 を使用します。
Railsのインストールの項で、インストールするバージョンを指定するようにコマンドオプションを指定します。

`gem install rails --version="4.2.5"`

### Railsサーバーの起動

Railsサーバーを起動してアプリケーションを動かす際にアクセス元IPの制限を外します。
以下のコマンドでRailsサーバーを起動します。

`Rails s -b 0.0.0.0`


## トラブルシューティング

### /vagrantの共有フォルダがマウントされない場合

vagrantのデフォルトでは、Vagrantファイルのあるフォルダ(今回の開発環境では c:\