# Sample Appの展開方法

サンプルアプリケーションの取得・デプロイ、テスト実行、起動方法を記載します。

# 環境の準備

> [開発環境の準備](開発環境構築-(Virtualbox---Vagrant---CentOS---Ruby---Rails4))

を参考に、「開発用パッケージのインストール」「Rubyのインストール」と「Ruby on Railsをインストール」の３つを実行します。


# サンプルアプリケーションの取得・デプロイ

git Cloneで取得します。
展開先（任意）のディレクトリを作成して

`
git clone https://github.com/tak-hasegawa/sample_app.git
`

で必要なファイル一式が、実行可能な状態そのままで取得できるかと思います。

サーバーからgithubにつながる場合は、上記のコマンドで取得。
もしくはPCにCloneしてからサーバーへ転送。


# 起動方法

sample_appディレクトリへ移動して

`
rails s -b 0.0.0.0
`

http://localhost:3000/

でブラウザからアクセスできるかと思います。
とりあえず、新規ユーザー登録（sign up)、ログイン、ログアウトは実装しています。
twitter bootstrapも組み込まれた状態です。

# テスト実行

sample_appディレクトリで以下のコマンドでテストを実行。

`
buncle exec rake test
`

![buncle exec rake test コマンド](images/rake_test.PNG)

21run, 55 assertions, 0 failer, 0 errorと出れば成功です。
(55件のテスト項目を通過しています)


ちなみに、テストコードは "sample_app/test" のcontrollers / models / integrationにありますので、興味があれば覗いてみて下さい。