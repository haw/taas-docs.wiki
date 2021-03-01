# はじめに

このドキュメントでは、


## 前提条件

このドキュメントは、Ubuntu 20.04 を前提として書かれています。他のOSやバージョンでも基本的な部分は共有ですが、OSやバージョンに依存する部分は適宜読み替えてください。


## インストール

Ubuntu では、snap というパッケージ管理の仕組みがあり、tapyrus-core を簡単にインストールすることができます。

```
$ sudo snap install tapyrus-core --channel=0.4/latest
```

インストールが完了すると、`tapyrus-core.cli` というコマンドが実行できるようになっています。

```
$ tapyrus-core.cli
Tapyrus Core RPC client version v0.4.1

Usage:  tapyrus-cli [options] <command> [params]  Send command to Tapyrus Core
or:     tapyrus-cli [options] -named <command> [name=value]...  Send command to Tapyrus Core (with named arguments)
or:     tapyrus-cli [options] help                List commands
or:     tapyrus-cli [options] help <command>      Get help for a command

Options:
(略)
```


`socat`というツールも使用するので、合わせてインストールしておきます。こちらはaptでインストールします。


```
$ sudo apt install socat
```

## ポートフォワード

`tapyrus-core.cli` はHTTPSでのJSON-RPCアクセスに対応していないため、`socat`を使用してHTTPSをHTTPに変換するポートフォワードを行います。

以下のコマンドで、`localhost:2377 (平文) <-> playground.taas.haw.biz:2820 (TLS)` というポートフォワードが作成されます。

```
$ socat TCP-LISTEN:2377,reuseaddr,fork,bind=localhost OPENSSL:playground.taas.haw.biz:2820 &
```

試しに`curl`コマンドで `localhost:2377` へアクセスしてみると、レスポンスが返ってくることが確認できます。
```
$ curl -v http://localhost:2377
*   Trying 127.0.0.1:2377...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 2377 (#0)
> GET / HTTP/1.1
> Host: localhost:2377
> User-Agent: curl/7.68.0
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 405 Method Not Allowed
< Date: Mon, 01 Mar 2021 09:33:45 GMT
< Content-Length: 41
< Content-Type: text/html; charset=ISO-8859-1
<
* Connection #0 to host localhost left intact
JSONRPC server handles only POST requests
```

ここまでできたら、準備完了です。