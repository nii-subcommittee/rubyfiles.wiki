# Sample Appの展開方法

サンプルアプリケーションの取得・デプロイ、テスト実行、起動方法を記載します。

# 環境の準備

> https://github.com/nii-subcommittee/rubyfiles/wiki/%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89-(Virtualbox---Vagrant---CentOS---Ruby---Rails4)

を参考に、RubyとRailsをインストール。


# サンプルアプリケーションの取得・デプロイ

git Cloneで取得します。
展開先（任意）のディレクトリを作成して

`
git clone https://github.com/tak-hasegawa/sample_app.git
`

で必要なファイル一式が取得できます。

サーバーからgithubにつながる場合は、上記のコマンドで取得。
もしくはPCにCloneしてからサーバーへ転送。


# 起動方法

sample_appディレクトリへ移動して

`
rails s -b 0.0.0.0
`

ブラウザからアクセスできるかと思います。


# テスト実行

sample_appディレクトリで以下のコマンドでテストを実行。

`
buncle exec rake test
`

![buncle exec rake test コマンド](wiki/images/rake_test.PNG)

21run, 55 assertions, 0 failer, 0 errorと出れば成功です。
(55件のテスト項目を通過しています)

