# チュートリアル
# ソケット通信によるクライアント・サーバの接続
クライアントとサーバはTCP上で動作するWebSocketプロトコルを用いて接続し、粒子データや可視化パラメータを送受信する。  
異なるマシン間で接続する場合は、sshのポートフォワード機能を利用する。  

## ローカル接続
1台のマシンでクライアントとサーバをスタンドアロンで起動し、同一マシン内で接続する方法を示す。  
この例では、**machineA**上でサーバがポート番号**60000**で待ち受け、クライアントが同じポート番号**60000**に接続することで通信を行う。  
1. サーバを起動
    ```
    machineA_trem1> ./pbvr_server
    ```
    <p align="center">
        <img src="img/Tutorial/01.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. クライアントを起動
    ```
    machineA_trem2> ./pbvr_client
    ```
    <p align="center">
        <img src="img/Tutorial/02.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス `ws://127.0.0.1:60000`
    - Connectボタンを押す
    <p align="center">
        <img src="img/Tutorial/03.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>

## リモート接続
異なるマシンをssh ポートフォワードで接続し**machineA**でクライアント、**machineB**でサーバを起動し接続する例を示す。  
基本的にsshポートフォワードが確立した後の起動方法はスタンドアロンと同じである。  
1. sshポートフォワード
    ```
    machineA_term1> ssh -L 60000:localhost:60000 machineB
    machineB_term1> # sshでmachineBに接続したためプロンプトが接続先マシンに変わる
    ```
1. サーバを起動
    ```
    machineB_trem1> ./pbvr_server
    ```
1. クライアントを起動
    ```
    machineA_trem2> ./pbvr_client
    ```
1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス `ws://127.0.0.1:60000`
    - Connectボタンを押す

## ログインノード経由で対話ノードに接続する例(PBS環境)
HPCクラスタ環境では、計算ノード**interactive**に外部から直接接続することはできない。  
そのため、ログインノード**machineB**を経由して対話ノードを確保しsshポートフォワードを用いて接続する。
1. sshポートフォワード
    ```
    machineA_term1> ssh -L 50000:interactive:60000 machineB
    machineB_term1>
    ```    
    ※ `interactive` には、後で割り当てられる対話ノード名を指定する。(ノード名が固定されている場合のみ)
1. インタラクティブノードをを確保(PBS)
    ```
    machineB_term1> qsub -I -q sc4di -P job -l select=1:ncpus=4:mpiprocs=1:ompthreads=4 -l walltime=0:10:00
    interactive>
    ```
    ※ 表示された `interactive` が今回割り当てられた対話ノード名となる。
1. サーバ起動
    ```
    interactive> ./pbvr_server
    ```
1. クライアント起動
    ```
    machineA_term2> pbvr_client.exe
    ```

1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス`ws://127.0.0.1:50000`
    - Connectボタンを押す

## サンプルデータを使用した可視化事例
sample_data.tar.gzに格納されている`fld`データを使用した可視化処理例を以下に示す。  
1. フィルタ処理  
sample_data/fldに格納されているparam.txtを以下のように編集する
    ```
    #
    in_dir=/sample_data/fld
    out_dir=/sample_data/fld/out #指定したディレクトリが存在していない場合は手動で作成すること。
    out_prefix=gt5d
    field_file=gt5d.fld
    start_step=0
    end_step=4
    ```
1. フィルタプログラムを実行
    ```
    ./pbvr_filter param.txt
    ```
    上記の例ではデフォルトのSPLITファイル形式、領域分割数を1としている。この処理によって指定ディレクトリ(`out_dir`)に以下のファイルが生成される。
    ```
    gt5d.pfi                             - pfiファイル
    gt5d_YYYYYYY_ZZZZZZZ_connect.dat     - 要素構成ファイル
    gt5d_YYYYYYY_ZZZZZZZ_coord.dat       - ノード座標ファイル
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ.kvsml     - kvsmlファイル
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ_value.dat - 成分ファイル
    ```

1. クライアントとサーバを起動
    <p align="center">
        <img src="img/Tutorial/04.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. クライアントとサーバを接続
    <p align="center">
        <img src="img/Tutorial/05.png" width="80%">
        <br>
        <em>接続後</em>
    </p>
1. ボリュームデータ(.pfi)と伝達関数ファイル(.json)を指定して初回導通を行う
    - 旧形式の `.tfe` を使用する場合は、[旧形式のtfeファイルからの変換](TransferFunctionEditor_JP#旧形式のtfeファイルからの変換)に従ってJSONに変換し、変換後のファイルを指定する。
1. ObjectEditorのApplyを押す
    <p align="center">
        <img src="img/Tutorial/06.png" width="80%">
        <br>
        <em>Apply押下後</em>
    </p>
1. 時系列の更新を行う
    <p align="center">
        <img src="img/Tutorial/07.png" width="80%">
        <br>
        <em>時系列更新後</em>
    </p>

### 伝達関数の設計
2変数の構造格子ボリュームデータであるgt5d.fldに対してPBVRの高度な伝達関数設計機能を適用した可視化事例を紹介する。

#### 単変量のボリュームレンダリング
伝達関数を下図のように設計して変数q1の概要を確認する。  
この例では、伝達関数パネルの左側の色の設計と右側の不透明度の設計の両方にq1を使用して単変量のボリュームレンダリングを行っている。
<p align="center">
    <img src="img/Tutorial/08.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O1 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O1 | f(q1) | -0.05 | 0.05 |

#### 多変量のボリュームレンダリング
変量q1と変量q2を合成する多変量のボリュームレンダリングの事例を示す。  
この例では、色の設計に変量q1を使用し、不透明度の設計に変量q2を使用している。  
不透明度の伝達関数では、変量q2のトーラス状の等値面2枚を抽出し、そこで変量q1の変化を色で示している。
<p align="center">
    <img src="img/Tutorial/09.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O2 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O2 | f(q2) | 0.0 | 1.0 |

#### 断面表示
多変量ボリュームレンダリングの応用例として断面表示例を示す。  
この例では、不透明度の設計に座標を使用している。PBVRでは伝達関数の設計に任意の関数を利用可能であり、この例ではX^2+Z^2=constという円筒形を抽出して、そこでの変量q1の変化を示している｡
<p align="center">
    <img src="img/Tutorial/10.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O3 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O3 | f(sqrt(X^2+Z^2)) | 180 | 380 |

#### 伝達関数の合成
PBVRにおける伝達関数の合成機能を説明する。以下の図では不透明度で座標Yを与え、Y>0の領域を透明につる伝達関数[O4]を定義し、伝達関数O4と先に定義した3つの伝達ン数、O1, O2, O3を(O1+O2)*O4+O3と合成することにより部分領域を抽出する可視化例を示している。  
伝達関数の合成にあたり、C2とC3の色は(R, G, B)=(0, 0, 0)と設定し、C4の色は(R, G, B)=(1, 1, 1)と設定している。  
これに上記合成式を適用すると、色の設計はC1で使用されているq1のレインボーによって定義される。  
一方、不透明度の設計はO1とO2を合成したものにO4をかけてY<0の領域を抽出し、それとO3の円筒面を合成したものが定義される。  
伝達関数による領域抽出機能は着目する等値面やボリュームレンダリングのみに適用できるので極めて自由度が高い。
<p align="center">
    <img src="img/Tutorial/11.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Synthesizer | (C1+C2)*C4+C3 |
| Opacity Synthesizer | (O1+O2)*O4+O3 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Color Map | C2 | f(q1) | -0.05 | 0.05 |
| Color Map | C3 | f(q1) | -0.05 | 0.05 |
| Color Map | C4 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O2 | f(q2) | 0.0 | 1.0 |
| Opacity Map | O3 | f(sqrt(X^2+Z^2)) | 180.0 | 380.0 |
| Opacity Map | O4 | f(Y) | -109.0 | 109.0 |

### 粒子データの結合
先で多次元伝達関数を用いたボリュームレンダリングの表示、等値面、断面の統合例を示したが、ObjectEditorパネルを用いても同様の複雑な可視化処理を実現できる。  
以下に手順を示す。
1. 保存したい粒子の伝達関数を設計する。(例)
    <p align="center">
        <img src="img/Tutorial/08.png" width="80%">
        <br>
    </p>

    | Type | Function |
    |------|----------|
    | Color Function Synthesizer | C1 |
    | Opacity Function Synthesizer | O1 |

    | Category | Item | Function | Range Min | Range Max |
    |----------|------|----------|-----------|-----------|
    | Color Map | C1 | f(q1) | -0.05 | 0.05 |
    | Opacity Map | O1 | f(q1) | -0.05 | 0.05 |

1. `Exportボタン`を押し粒子の保存先を選択する。
    <p align="center">
        <img src="img/Tutorial/13.png" width="80%">
        <br>
    </p>

1. 時系列を更新する  
    ※ この時、`Current Time Step`が4になっている場合、`0`に戻してください。
    <p align="center">
        <img src="img/Tutorial/14.png" width="80%">
        <br>
    </p>

1. 指定した保存先に粒子が保存されていることを確認する。

1. 合成を行いたい伝達関数を設計する。(例)
    <p align="center">
        <img src="img/Tutorial/09.png" width="80%">
        <br>
    </p>

    | Type | Function |
    |------|----------|
    | Color Function Synthesizer | C1 |
    | Opacity Function Synthesizer | O2 |

    | Category | Item | Function | Range Min | Range Max |
    |----------|------|----------|-----------|-----------|
    | Color Map | C1 | f(q1) | -0.05 | 0.05 |
    | Opacity Map | O2 | f(q2) | 0.0 | 1.0 |

1. ObjectEditorの`...`ボタンを押し、先ほど作成した粒子を選択する。  
    ※ ファイルダイアログでhoge`.kvsml`ファイルを選択しApplyしてください。
    <p align="center">
        <img src="img/Tutorial/15.png" width="80%">
        <br>
    </p>
1. ObjectEditorの'Apply`ボタンを押す。
1. 時系列を更新する。
1. 粒子が合成されて表示されることを確認する。
    <p align="center">
        <img src="img/Tutorial/16.png" width="80%">
        <br>
    </p>

### 粒子データの結合
SampleData_v3.6.0/VolumeData/spx/old/spx.inpと、その境界形状ポリゴンSampleData_v3.6.0/LocalObject/spx_00001.stlを使用した合成表示の例を示す。
1. kvsml-converterでデータ変換を行う
    ```
    ./kvsml-converter ./spx/old/spx.inp ./spx/out
    ```
    <p align="center">
        <img src="img/Tutorial/17.png" width="80%">
        <br>
    </p>
1. クライアントとサーバを起動
1. クライアントとサーバを接続
1. ボリュームデータ(.pfi)を指定して初回導通を行う
1. ObjectEditorの`...`ボタンを押し、spx_00001.stlを選択する。  
1. ObjectEditorのApplyを押す
1. 時系列の更新を行う
    <p align="center">
        <img src="img/Tutorial/18.png" width="80%">
        <br>
        <em>時系列更新後</em>
    </p>

### 点群データの可視化
点群データとは3次元空間の物体表面を位置・色等の情報を持った点の集合で表現するデータである。  
点群データを取得する方法はレーザスキャン、構造化光、フォトグラメトリが代表的で、用途に合わせて選択される。サンプルデータ公開ページからリンクしてある点群データの表示例を示す。
1. クライアントとサーバを起動
1. ObjectEditorの`...`ボタンを押し、hoge_00000`.las`または`.pts`を選択する。
1. ObjectEditorのApplyを押す
1. 時系列の更新を行う
    <p align="center">
        <img src="img/Tutorial/19.png" width="80%">
        <br>
        <em>時系列更新後</em>
    </p>
    <p align="center">
        <img src="img/Tutorial/20.png" width="80%">
        <br>
        <em>時系列更新後</em>
    </p>

### グリフの可視化
CCSEのWebページからダウンロードできる空気流体のサンプルデータを用いて、流速ベクトルを矢印グリフで可視化する例を示す。グリフパネルで、グリフの方向、大きさ、色に指定する変数を図のように選択する。グリフの配置方法も選択可能である。

### プロットオーバーライン
サンプルデータに含まれる非構造格子データspx.inpを用いて、任意の線分上のスカラー値をグラフで可視化する例を示す。Plot Over Lineパネルで図のように線分の端点を指定することで、線分上のスカラー値の分布をグラフで表示できる。
    <p align="center">
        <img src="img/Tutorial/21.png" width="80%">
    </p>

### データ形式を拡張したサーバを使用した際のクライアントでのファイル指定方法

データ形式を拡張していないサーバでは.pfiファイルをクライアントのコネクトパネルで指定していた。データ形式を拡張したサーバでは可視化したいデータをそのままクライアントのコネクトパネルに指定することができる。

|<img src="img/Tutorial/22.png" width="80%">|<img src="img/Tutorial/23.png" width="80%">|
|:-----------------------------------------:|:-----------------------------------------:|
|     拡張無し                              |拡張あり                                    |

ファイル名に含まれるタイムステップの部分をアスタリスクにすることで時系列ファイルとして扱うことができる。

|<img src="img/Tutorial/24.png" width="80%">|<img src="img/Tutorial/25.png" width="80%">|
|:-----------------------------------------:|:-----------------------------------------:|
|     拡張無し                              |拡張あり                                    |

デフォルトでは`.pfl`, `.pfi`ファイルしか選択することしかできない。
ファイル選択ダイアログですべてのファイルを選択できるようにすれば他の拡張子でも選択できるようになる。

<img src="img/Tutorial/28.png" width="20%">

#### NetCDFファイルへの対応

データ形式を拡張したサーバでNetCDFファイルを使うことができるようになった。
従来通りの方法ではないデータがあるため以下の通り説明する。

- Generic, CF, MPAS NetCDFデータ
    - 従来通りの方法で可視化することができる

- POP NetCDFデータ
    - 対応していない

- CAM NetCDFデータ
    - main fileとconnectivity fileを指定する必要がある
    - main fileはボリュームデータ入力欄で指定する
    - connectivity fileは初回導通時に表示されるダイアログで指定する

        <img src="img/Tutorial/27.png" width="30%">

- SLAC NetCDFデータ
    - mesh fileとmode fileを指定する必要がある
    - mesh fileはボリュームデータ入力欄で指定する
    - mode fileは初回導通時に表示されるダイアログで指定する

        <img src="img/Tutorial/26.png" width="30%">

- UGRID NetCDFデータ
    - ポリゴンデータのため対応していない
    - KVSMLコンバータで変換を行いObjectEditorからデータを指定して可視化することができる
