# 設定するもの
* [`conf/reference.conf`](../blob/master/conf/reference.conf)にホスト名とノード間通信に使用するポートの設定をする
* [`conf/application.conf`](../blob/master/conf/reference.conf)に2ch専用ブラウザとの通信に使用するポートの設定をする
* ルータのポートを解放する

----

## conf/reference.conf
`hostname="127.0.0.1"`と記述されているので、そこをグローバルアドレスもしくは自身が持つドメイン名を使用したFQDNを指定する。
```
hostname="hostname.example.com" // example.comドメインを持っていて、ホスト名がhostnameのとき
hostname="1.2.3.4" // グローバルアドレスを指定する場合で、グローバルアドレスが1.2.3.4のとき
```
独自のドメインを持っておくと、自動的にグローバルアドレスの変化に追随してドメインも更新されるので通信が安定しやすい。
[ddo.jp](ddo.jp)などで取得しておくことをおすすめする。

## conf/application.conf
2ch専用ブラウザとの通信に使用するポートはデフォルトでは9000番を使用するが、これを変更する場合は以下の手順を実行する。
`conf/application.conf`を開き、以下の設定を追記する。
```
http.port=80 // 80番を使う場合
```
80番を指定すると、専用ブラウザに登録する際にポート番号を省略できるのでおすすめ。

## ルータのポートを解放する
ノード間の通信に使用するポートを解放し、フォワードするようにする。詳しくは手持ちのルータやCTUの設定を参照すること。

`conf/reference.conf`の設定により、UPnPによる自動ポート解放が利用できます。

```
automatic-portmap = true // 自動的にルータのポートマップを行う。falseにすると無効にする。
```

# ブラウザ側の設定
「2ch互換板の追加」といった設定を探し、以下のURLを指定して登録する。（P2P2chが起動していないと登録できないブラウザもあるので、その場合は起動を先に行う）
```
http://localhost:9000/bbs/
```
なお、ポート番号は`http.port`の設定により変動する。

# 起動
Windowsの場合は`bin/p2p2ch`は`bin/p2p2ch.bat`になる。
```
$ bin/p2p2ch -Dconfig.file=conf/reference.conf -Dconfig.file=conf/application.conf
```
このスクリプトをショートカットなどとして登録しておくと便利である。その場合は`.conf`ファイルは絶対パスで指定すること。