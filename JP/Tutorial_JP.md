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
<img src="img/Tutorial/Tutorial_1.svg" alt="workload" style="width:50%;">
</p>

sshローカルフォワードのコマンド
```
クライアントPC> ssh -L 50000:ターゲットのアドレス:60000 遠隔サーバのアドレス
```

sshローカルフォワードのコマンドにおいて、遠隔サーバとターゲットが一致している場合、ターゲットのアドレスは"localhost"となる。
また、この例ではポート番号として50000番と60000番が利用されているが、TCPやUDPに割り当てられているポート番号をのぞいて任意のポート番号が利用可能である。
sshポートフォワードを用いてmachineAの50000番ポートをmachineBの60000番ポートに接続し、各マシンでクライアントプログラムとサーバプログラムを起動する例を示す。

1. sshポートフォワード
    machineAの50000番ポートをmachineBの60000番ポートに接続する。
    machineB自身がターゲットであるので、ターゲットのアドレスはlocalhostとなる。
    ```
    machineA $ ssh -L 50000:localhost:60000 username@machineB
    ```
    
1. サーバ起動
    ```
    machineB $ ./pbvr_server
    ```
    
1. クライアント起動
    ```
    machineA $ ./QTPBVR
    ```
    
## サンプルデータを用いた可視化事例
sample_data.tar.gzに格納されているfldデータを用いた可視化処理例を以下に示す。  

### フィルタ処理
sample_data/fldに格納されているparam.txtを以下のように編集する。
```
#
in_dir=/sample_data/fld
out_dir=/sample_data/fld/out #指定したディレクトリが存在していない場合は手動で作成すること。
out_prefix=gt5d
field_file=gt5d.fld
start_step=0
end_step=4
```


フィルタプログラムを実行する。
```
pbvr_filter param.txt
```

上記の例ではデフォルトのSPLITファイル形式、領域分割数1としている。
この処理によって指定ディレクトリに以下のファイルが生成される。

```
gt5d.pfi                                - pfiファイル
gt5d_YYYYYYY_ZZZZZZZ_connect.dat        - 要素構成ファイル
gt5d_YYYYYYY_ZZZZZZZ_coord.dat          - ノード座標ファイル
gt5d_XXXXX_YYYYYYY_ZZZZZZZ.kvsml        - kvsmlファイル
gt5d_XXXXX_YYYYYYY_ZZZZZZZ_value.dat    - 成分ファイル
```

### プログラム起動
sshポートフォワードを用いてmachineAの50000番ポートをmachineBの60000番ポートに接続し、各マシンでクライアントプログラムとサーバプログラムを起動する例を示す。

1. sshポートフォワード
    ```
    machineA % ssh -L 50000:localhost:60000 username@machineB
    ```

1. サーバ起動
    ```
    machineB % pbvr_server
    Server initialize done
    Server bind done
    Server listen done
    Waiting for connection ...
    ```
    
1. クライアント起動
    この例では、伝達関数ファイルdemo.tfを接続時に読み込み、粒子生成処理にメトロポリスサンプリングを使用している。
    
    <p align="center">
    <img src="img/Tutorial/Tutorial_2.svg" alt="workload" style="width:50%;">
    </p>
    
    1. Client Serverにチェックをつける
    1. Metropolisにチェックをつける
    1. ポート番号を指定する
    1. 遠隔サーバに存在するgt5d.pfiのフルパスをに指定する
    1. ローカルサーバに存在するdemo.tfeを指定する
    1. 接続を開始する
    
    <p align="center">
    <img src="img/Tutorial/Tutorial_3.svg" alt="workload" style="width:50%;">
    </p>
    赤枠のいずれかのボタンを押し粒子生成と表示が行われることを確認する。(図の例では右側のボタンを押している。)
    
### 伝達関数の設計
2変数の構造格子ボリュームデータであるgt5d.fldに対してPBVRの高度な伝達関数設計機能を適用した可視化事例を紹介する。

### 単変量のボリュームレンダリング
伝達関数t1を下図のように設定して変数q1の概要を確認する。
この例では、伝達関数パネル左側の色の設計と右側の不透明度の設計の両方にq1を使用して単変量のボリュームレンダリングをおこなっている。
* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O1
* Color Map Function : f(q1)
* Opacity Map Function : f(q1)

<p align="center">
<img src="img/Tutorial/Tutorial_4.svg" alt="workload" style="width:50%;">
</p>

### 多変量のボリュームレンダリング
次に変量q1と変量q2を合成する多変量のボリュームレンダリングの事例を示す。
この例では、色の設計に変量q1を使用し、不透明度の設計に変量q2を使用している。
不透明度の伝達関数では、変量q2のトーラス状の等値面2枚を抽出し、そこでの変量q1の変化を色で示している。

<p align="center">
<img src="img/Tutorial/Tutorial_5.svg" alt="workload" style="width:50%;">
</p>

* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O2
* Color Map Function : f(q1)
* Opacity Map Function : f(q2)

### 断面表示
多変量ボリュームレンダリングの応用例として断面表示例を示す。
この例では、不透明度の設計に座標を使用している。
PBVRでは伝達関数設計に任意の関数を利用可能であり、この例ではX^2+Z^2=constという円筒面を抽出して、そこでの変量q1の変化を示している。

<p align="center">
<img src="img/Tutorial/Tutorial_6.svg" alt="workload" style="width:50%;">
</p>

* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O3
* Color Map Function : f(q1)
* Opacity Map Function : f(sqrt(X^2+Z^2))
* Opacity Range Min[O3] : 180
* Opacity Range Max[O3] : 380

<p align="center">
<img src="img/Tutorial/Tutorial_7.svg" alt="workload" style="width:50%;">
</p>






