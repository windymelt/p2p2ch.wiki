P2P技術により分散した2chライクな掲示板ソフトウェア

ユーザ向けのセットアップ
====================
[ここ](http://p2p2ch.web.fc2.com/)から最新版のZIPをダウンロードします。全てコンパイルされているので、あとは[わずかな設定](P2P2ch事始)で使うことができます。

デベロッパ向けのセットアップ
========================
1. 開発目的ですか？開発にはLinux/UNIX/Mac OSXをおすすめします。
2. GitHubからこのレポジトリをクローンする。
3. 別のディレクトリに最新版のPlay frameworkをダウンロードする。
4. <s>[ここ](https://gist.github.com/windymelt/7229756 play 2.1.0のエンコーディングをShift-JISに変更するdiff)</s>[最新のパッチ](https://gist.github.com/windymelt/7893820)を参考にPlayをShift-JISに対応させる。
5. Playをリコンパイルする。

リコンパイル手順
--------------
* Linux/UNIX/Mac OSXの場合
```bash
$ play-2.2.x/framework/build
```
* Windowsの場合
```shell
> play-2.2.x¥framework¥build.bat
```

6. レポジトリをクローンしたディレクトリに戻り、`reference.conf`などの諸設定を確認する。
7. `$ path/to/play/play run`で起動する。Playの使用方法については割愛する。

----

P2P2chはP2P通信のコア部分である[p2pscalaproto](../../p2pscalaproto)を内部で使用しています。これは[`build.sbt`](../blob/master/build.sbt#L9)の設定により[GitHub上](../../repo)から自動的にダウンロードされますが、並行して開発する場合は以下のような手順を踏むことになります。

1. p2pscalaprotoを編集する。
2. p2pscalaprotoをコンパイルする。 `$ sbt compile`
3. p2pscalaprotoのディレクトリで`$ sbt publish-local`を実行する。（p2pscalaprotoはPlay frameworkを使用しません）
4. P2P2chのディレクトリで`$ /path/to/play/play clean compile`を実行する。
5. ローカルレポジトリからp2pscalaprotoがロードされる。