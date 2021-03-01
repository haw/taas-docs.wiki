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


socat というツールも使用するので、合わせてインストールしておきます。こちらは apt でインストールします。


```
$ sudo apt install socat
```