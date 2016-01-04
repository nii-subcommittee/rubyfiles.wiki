# github desktopの使い方

Windows上でgithubを使用した開発をする場合、公式アプリケーションのgthub desktopを使用すると
リポジトリのクローンやコミットなどの操作が便利なので、これを使用します。

## github desktopのインストール

> https://desktop.github.com/

からダウンロード。
インストーラー形式なので、そのまま実行してインストール。

## リポジトリのクローン

github desktopを起動し、

1. 「＋」を押す
2. 「Clone」を選択 (Github上のリポジトリをローカルにクローンする)
3. 「nii-subcommittee」を選択
4. 「rubyfiles」を選択して、下部の「Clone Rubyfiles」でクローンを実行
5. 保存先を聞かれるので [環境構築時に作成した作業フォルダ]\CentOS6.7\を指定

![リポジトリのローカルへのクローン](images/githubdesktop_001.png)

以上で、指定したローカルのフォルダにリポジトリの内容がコピーされます。

## 仮想環境とのソースのやり取りについて

仮想環境の/vagrant ディレクトリがローカルPCの

>  [環境構築時に作成した作業フォルダ]\CentOS6.7

 と共有されています。

[環境構築時に作成した作業フォルダ]\CentOS6.7\ にリポジトリをクローンすると

> [環境構築時に作成した作業フォルダ]\CentOS6.7\rubyfiles\sample  --sampleはRailsプリケーションフォルダ

になる為、仮想環境からは

> /vagrant/rubyfiles/sample

でアクセスできます。

`
    cd /vagrant/rubyfiles/sample
    rails s -b 0.0.0.0
`

で、クローンしたリポジトリのRailsアプリケーションを実行できます。

