# チュートリアル
## ソケット通信によるクライアント・サーバの接続　
クライアントプログラムとサーバプログラムは、ポートフォワードで接続したポートを利用してソケット通信を行い、粒子データや可視化パラメータを送受信する。
以下ではsshを用いたポートフォワードの方法を記述する。

### ローカル接続
1台のマシン上でクライアントプログラムとサーバプログラムをスタンドアロンで起動する例を示す。
この例ではクライアントプログラムとサーバプログラムの両方がマシンAにおけるデフォルトのポート番号60000を用いて連携する。

1. **サーバ起動**
ターミナル上で以下のコマンドを実行する。
    - Linux
    ```
    machineA $ ./pbvr_server
    ```
    
    - Windows
    ```
    machineA >pbvr_server.exe
    ```
    
    - Mac
    ```
    machineA % ./pbvr_server
    ```

1. **クライアント起動**
クライアントプログラムの実行可能ファイルをダブルクリックする。
(ターミナルから実行する場合は以下を参考にすること。)
    - Linux
    ```
    machineA $ ./QTPBVR
    ```
    
    - Windows
    ```
    machineA >QTPBVR.exe
    ```
    
    - Mac
    ```
    machineA % open QTPBVR.app
    ```

### リモート接続
手元のマシン(machineA)と遠隔地のマシン(machineB)をsshポートフォワードで接続し、machineA上でクライアントプログラムを、machineB上でサーバプログラムを起動する例を示す。
基本的にsshポートフォワードが確立した後の起動方法はスタンドアロンと同じである。
<p align="center">
<img src="./Tutorial/Tutorial_1.svg" alt="workload" style="width:80%;">
</p>
