# フィルタプログラム
フィルタプログラムはストレージ上の一ヶ所にまとめられた時系列ボリュームデータを、PBVRサーバ並列処理を目的として分割可視化用のサブボリュームデータを生成するプログラムであり、PBVRとは独立な前処理プログラムである。
データ分割には8分木構造モデルを適用し、構造格子および非構造格子データに対し、任意の8分木領域で分割を行う、PBVRサーバの並列処理に有効な入力となるファイル出力を行う。

## 分割方式
8分木構造の領域分割は下図に示すように直方体の各辺を2分割し、1つに直方体の8個の直方体に分割する。
この分割を再起的に繰り返すことにより領域の細分化を行う。
1つの直方体には8個の子となる直方体が存在し、子の直方体には1つの親となる直方体が存在することになる。

<p align="center">
<img src="img/Filter/Filter_1.png" alt="workload" style="width:80%;">
</p>

8分木の領域分割の座標値は下図に示すとおり、親となる直方体の頂点座標に対して、各軸の最小値と最大値および最小値と最大値の和を2で割ることによる中点で求めることができる。
各軸方向の座標を各軸の中点との大小関係を比較することにより、ある点がどの領域(子の直方体)内の点となるかが判断可能となる。

<p align="center">
<img src="img/Filter/Filter_2.png" alt="workload" style="width:80%;">
</p>

## 起動方法
実行コマンド(filter)直後にパラメータを記述したパラメータファイル名(任意)を指定することによりパラメータが読みとられ実行される。
パラメータファイル名が指定されない場合や、存在しないファイル名を指定した場合はエラーとなり正しく起動されない。

```
(MPI + OpenMPでの起動方法、Nにプロセス並列数を入力する)
$ mpiexec -n N filter param.txt

(OpenMPのみでの起動方法)
$ filter param.txt
```

上記のどちらの場合もOpenMPスレッド数は環境変数OMP_NUM_THREADSで指定する。

### VTKデータ用フィルタの起動
VTK用フィルタを起動するには、環境に合わせた環境変数の設定が必要になる。

* Linux  
以下のように環境変数を設定する。

```
export LD_LIBRARY_PATH=${VTK_LIB_PATH}:$LD_LIBRARY_PATH
```

* Mac  
以下のように環境変数を設定する。

```
export DYLD_LIBRARY_PATH=${VTK_LIB_PATH}:$DYLD_LIBRARY_PATH
```

* Windows  
[コントロールパネル]->[システム]->[詳細設定]->[環境変数]に移動し、以下の環境変数を設定する。

| 変数 | 値                           |
|------|------------------------------|
| Path | C:¥Program Files¥VTK 6.3.0¥bin |

値はVTKのインストールディレクトリ配下のbinディレクトリを指定する。

## ファイル形式
フィルタの入出力ファイル形式に関して以降に示す。
なお、出力されるファイルの中でバイナリ形式のファイルは全てヘッダ、フッタなしの単精度であり、リトルエンディアンに統一されている。
ファイル形式としては下図に示すSPLIT形式(別名KVSML形式)、サブボリューム集約形式、ステップ集約形式の3種類が利用可能である。
SPLIT形式では全てのステップ・サブボリューム毎に独立なファイルを生成する。
しかしながら、この方式では8分木の階層が増大するとファイル数が爆発的に増大するためサブボリューム毎に時間方向にファイルを集約するサブボリューム集約形式、および、ステップ毎に空間方向にファイルを集約するステップ集約形式を利用可能とした。
ファイル形式の詳細を以下で説明する。

<p align="center">
<img src="img/Filter/Filter_3.png" alt="workload" style="width:80%;">
</p>

### 入力データ形式
フィルタプログラムで処理できる入力データは以下の通り。
1. AVSFLDバイナリデータ※1
1. AVSUCDアスキー・バイナリデータ※1
1. STLバイナリデータ※2
1. PLOT3Dバイナリデータ※3
1. VTK Legacyバイナリデータ※4

※1. AVSのデータフォーマットの詳細については[Webサイト](http://www.cybernet.co.jp/avs/products/avsexpress/dataformat.html)を参照。
AVSUCDデータはdata形式のみで、geom形式、data_geom形式は未対応。
[要素タイプ](#要素タイプの混在した非構造格子の実行)は2次元要素、3次元要素に対応しており、混合要素も利用可能。  
※2. STLデータフォーマットの詳細については[Webサイト](https://en.wikipedia.org/wiki/STL_(file_format))等を参照。  
※3. PLOT3Dデータフォーマットの詳細については[Webサイト](http://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19900013774.pdf)等を参照。  
※4. VTKデータフォーマットの詳細については[Webサイト](http://www.vtk.org/)等を参照。VTK Structured Points、VTK Structured Grid、VTK Rectilinear Grid、VTK Unstructured Grid、およびVTK Polygon Dataを利用可能。  

### エンディアン
フィルタプログラムで扱うバイナリファイルは、リトルエンディアンに統一されている。
リトルエンディアンのマシン上ではエンディアンに関して特別な処理は必要ないが、ビックエンディアンのマシンだは可視化データをリトルエンディアンで出力する、あるいはリトルエンディアンに変換した上でフィルタプログラムを実行する必要がある。

### フィルタ出力情報ファイル(.pfi)
このファイルはバイナリ形式である。
サブボリューム分割前のモデル全体の錠法を1つのファイルにまとめて出力する。

<p align="left">
<img src="img/Filter/Filter_8.svg" alt="workload" width="190">
</p>

※1. 要素タイプの定義は[こちら](#要素タイプの混在した非構造格子の実行)を参照。  
※2. ファイルタイプは以下の3つの形式。

* 0 : SPLIT形式
* 1 : サブボリューム集約形式
* 2 : ステップ集約形式

※3. ファイルタイプが「サブボリューム集約形式」の場合のファイル総数を示す。  
※4. サブボリューム数は$`8^\texttt{n\_layer}`$となる。

* n_layer=0 : 1個
* n_layer=1 : 8個
* n_layer=2 : 64個
* n_layer=3 : 512個
* n_layer=4 : 4,096個
* n_layer=5 : 32,768個
* n_layer=6 : 262,144個
* n_layer=7 : 2,097,152個

### SPLITファイル形式
要素構成ファイルおよびノード座標ファイルはサブボリューム単位に分割される。
kvsmlファイルおよび成分ファイルは、サブボリューム単位、ステップ単位に分割される。
全ファイル数は、

```
サブボリューム数 * 2 + サブボリューム数 * ステップ数 * 2
```

となる。(例:n_layer=7&step=100: 423,624,704個)

#### ファイル構成
| ファイル名                            | 説明                               |
|---------------------------------------|------------------------------------|
| prefix_XXXXX_YYYYYYY_ZZZZZZZ.kvsml    | kvsmlファイル（アスキー形式）       |
| prefix_YYYYYYY_ZZZZZZZ_connect.dat    | 要素構成ファイル（バイナリ形式）   |
| prefix_YYYYYYY_ZZZZZZZ_coord.dat      | ノード座標ファイル（バイナリ形式） |
| prefix_XXXXX_YYYYYYY_ZZZZZZZ_value.dat| 成分ファイル（バイナリ形式）       |

* XXXXX : ステップ数(5桁数値)
* YYYYYYY : サブボリューム数(7桁数値)
* ZZZZZZZ : 全ボリューム数(5桁数値)

#### kvsmlファイル仕様
```
<?xml version="1.0" ?>
<KVSML>
    <Object type="UnstructuredVolumeObject">
        <UnstructuredVolumeObject cell_type="要素タイプ">
            <Node nnodes="サブボリューム内ノード数">
              <Value veclen="成分数">
                <DataArray type="float" file="prefix_XXXXX_YYYYYYY_ZZZZZZZ_value.dat" format="binary" />
              </Value>
              <Coord>
                 <DataArray type="float" file=" prefix_YYYYYYY_ZZZZZZZ_coord.dat" format="binary" />
              </Coord>
            </Node>
            <Cell ncells="サブボリューム内要素数">
              <Connection>
                 <DataArray type="uint"  file=" prefix_YYYYYYY_ZZZZZZZ_connect.dat" format="binary" />
              </Connection>
            </Cell>
        </UnstructuredVolumeObject>
    </Object>
</KVSML>
```

#### 要素構成ファイル仕様
<p align="left">
<img src="img/Filter/Filter_9.svg" alt="workload" width="190">
</p>

#### ノード座標ファイル仕様
<p align="left">
<img src="img/Filter/Filter_10.svg" alt="workload" width="190">
</p>

#### 成分ファイルの仕様
<p align="left">
<img src="img/Filter/Filter_11.svg" alt="workload" width="190">
</p>

### サブボリュームファイル形式
要素構成、ノード座標および全ステップの成分が、サブボリューム単位に分割される。
指定により複数サブボリューム情報を1ファイルに集約することも可能である。
全ファイル数は、最大でサブボリューム数となる。(n_layer=7 : 2,097,152個)

#### ファイル構成
prefix_YYYYYYY_ZZZZZZZ.dat …… (バイナリ形式)
* prefix : 接頭辞
* ファイル番号(7桁数値)
* 全ファイル総数(7桁数値)

#### ファイル仕様
サブボリュームが一つの場合
<p align="left">
<img src="img/Filter/Filter_12.svg" alt="workload" width="500">
</p>

サブボリュームが複数の場合
<p align="left">
<img src="img/Filter/Filter_13.svg" alt="workload" width="500">
</p>

### ステップ集約ファイル形式
要素構成ファイルおよびノード座標ファイルは、それぞれ1つのファイルとなり(全サブボリュームの錠法を1つのファイルに集約)、成分ファイルはステップ単位に分割される。
全ファイル数はステップ数 + 2となる。

#### ファイル構成
| ファイル名                            | 説明                               |
|---------------------------------------|------------------------------------|
| prefix_connect.dat    | 要素構成ファイル（バイナリ形式）   |
| prefix_coord.dat      | ノード座標ファイル（バイナリ形式） |
| prefix_XXXXX_value.dat| 成分ファイル（バイナリ形式）       |

* prefix : 接頭辞
* XXXXX : ステップ数(5桁数値)

#### 要素構成ファイル仕様
<p align="left">
<img src="img/Filter/Filter_14.svg" alt="workload" width="500">
</p>

#### ノード座標ファイル仕様
<p align="left">
<img src="img/Filter/Filter_15.svg" alt="workload" width="500">
</p>

#### 成分ファイル仕様
<p align="left">
<img src="img/Filter/Filter_16.svg" alt="workload" width="500">
</p>

## パラメータファイル
パラメータファイルは(AVSFLD/UCD、PLOT3D、STL用)フィルタ、および、VTK用フィルタで共通に使用されるアスキー形式のファイルである。
フィルタ実行時の引数としてファイル名を指定することにより、そのファイルが入力パラメータとして解釈され、パラメータがセットされる。

| パラメータ名            | パラメータ内容                  | デフォルト値  | 備考                                            |
|-------------------------|--------------------------------|--------------|------------------------------------------------|
| in_dir                  | 入力ファイルディレクトリ        | “.”          | 入力ファイルのディレクトリパス※１               |
| field_file              | AVSFLDファイル名                | -            | ※2、※3、※4                                    |
| stl_binary_file         | STLファイル名                   | -            | ※2                                             |
| plot3d_config_file      | PLOT3D設定ファイル名            | -            | ※2、※3                                        |
| vtk_file                | VTKファイル名                   | -            | ※2、※3、※5                                    |
| vtk_in_prefix           | VTK時系列ファイル名の接頭辞    | -            | ※2、※3、※5                                    |
| vtk_in_suffix           | VTK時系列ファイル名の接尾辞    | -            | ※2、※3、※5                                    |
| ucd_inp                 | AVSUCDファイル名                | -            | アスキー形式※2                                 |
| in_prefix               | AVSUCD時系列ファイル名の接頭辞 | -            | バイナリ形式※2                                 |
| in_suffix               | AVSUCD時系列ファイル名の接尾辞 | -            | バイナリ形式※2                                 |
| format                  | VTK、AVSUCD時系列ステップ数形式 | “%05d”       |                                                 |
| out_dir                 | 出力ファイルディレクトリ        | “.”          | 出力ファイルのディレクトリパス※1               |
| out_prefix              | 出力ファイル名の接頭辞         | “output.”    |                                                 |
| start_step              | 開始ステップ数                  | 1            | ※6                                             |
| end_step                | 終了ステップ数                  | 1            | ※6                                             |
| n_layer                 | 八分木分割数                    | 0            | 0～7までの整数                                  |
| output_type             | ファイル形式                    | 0            | 0:SPLIT形式<br>1:サブボリューム集約<br>2:ステップ集約<br>上記以外出力なし |
| file_number             | 出力ファイル数                  | 0            | 0以上の整数で、0の場合はサブボリューム数となる<br>サブボリューム集約ファイルの場合のみ有効 |
| mpi_volume_div          | サブボリューム分割数            | 1            | サブボリュームの分割数※7                        |
| mpi_step_div            | ステップ分割数                  | 1            | ステップの分割数※7                              |
| mpi_div                 | MPI並列における分割軸           | 2            | 0:ステップ分割数、サブボリューム分割数により決定<br>1:サブボリューム分割軸を優先<br>2:ステップ分割軸を優先<br>mpi_volume_divとmpi_step_divが指定された場合は無効 |
| multi_elem_type         | 非構造格子の混合要素データフラグ| 0            | 0:単一タイプの要素のみで構成<br>1:複数タイプの要素で構成 |
| temp_delete             | 混合要素データ実行時の一時ファイル削除指示 | 1 | 0:一時ファイルを残す<br>1:一時ファイルを消す |

※1. ディレクトリ指定は、絶対・相対パスで指定が可能であるが、~(チルダ)での指定は不可。  
※2. field_file、stl_binary、vtk_file、vtk_in_prefix(suffix)、ucd_inp、in_prefix(suffix)のどれ一つを指定すること。  
※3.入力データが構造格子の場合は、3次元では6面体一次元要素(非構造格子)、2次元では4角形一次元要素(非構造格子)として出力される。  
※4. nstep、ndim、dim1、dim2、dim3、veclen、coord[123]、variableに関するパラメータのみ参照。  
※5. VTK Legacy形式については、5つのデータ形式(VTK Unstructured Grid、および、VTK Polygonal Data)をプログラムが自動判別する。  
※6. 時系列データのみで指定すること。  
※7. mpi_volume_divとmpi_step_divが指定された場合、その積とプロセス数が一致しない場合はエラーとなる。

### PLOT3D設定ファイル
PLOT3D設定ファイルによってPLOT3Dデータのファイル形式を記述する。
ここでusebytecountはFortranバイナリで1、Cバイナリで0を設定する。

| パラメータ名                | パラメータ内容                   | デフォルト値 |
|-----------------------------|----------------------------------|--------------|
| coordinate_file_prefix      | 座標ファイル名の接頭辞           | -            |
| coordinate_file_suffix      | 座標ファイル名の接尾辞           | -            |
| coordinate_mode_precision   | 精度 (float \| double)           | double       |
| coordinate_mode_usebytecount| 1 for true、0 for false           | true         |
| coordinate_mode_endian      | エンディアン (little \| big)     | little       |
| coordinate_mode_iblanks     | 1 for true、0 for false           | false        |
| solution_file_prefix        | ソリューションファイル名の接頭辞 | -            |
| solution_file_suffix        | ソリューションファイル名の接尾辞 | -            |
| solution_mode_precision     | 精度 (float \| double)           | double       |
| solution_mode_usebytecount  | 1 for true、0 for false           | true         |
| solution_mode_endian        | エンディアン (little \| big)     | little       |
| function_file_prefix        | ファンクションファイル名の接頭辞 | -            |
| function_file_suffix        | ファンクションファイル名の接尾辞 | -            |
| function_mode_precision     | 精度 (float \| double)           | double       |
| function_mode_usebytecount  | 1 for true、0 for false           | true         |
| function_mode_endian        | エンディアン (little \| big)     | little       |

## MPI並列処理
MPI並列処理における分割数の決定方法を説明する。
以下では50ステップ * 8サブボリュームのデータ処理を考える。

1. ステップ分割軸優先
    * プロセス数がステップ数以下の時は、全ステップをプロセス数で分割する。例)8プロセスで起動する場合の各プロセスの担当領域は6ステップ * 8サブボリューム、もしくは7ステップ * 8サブボリュームとなる。
    * プロセス数がステップ数より大きい時は、フィルタ処理を行うプロセス数は、ステップ数の整数倍のプロセス数として、サブボリューム数側の分割も行う。例)128プロセスで起動する場合、50 * 2 = 100プロセス(余り28プロセス)の処理となり、各プロセスの担当領域は1ステップ * 4サブボリュームとなる。

1. サブボリューム分割軸優先
    * プロセス数がサブボリューム数以下の時は、全サブボリュームをプロセス数で分割する。例)8プロセスで起動する場合の各プロセスの担当領域は50ステップ * 1サブボリュームとなる。
    * プロセス数がサブボリュームより大きい時は、フィルタ処理を行うプロセス数は、サブボリューム数の整数倍のプロセス数とし、ステップ数側の分割も行う。
例) 128プロセスで起動する場合、8 * 16 = 128プロセス(余り0プロセス)の処理となり、各プロセスの担当領域は6ステップ*1サブボリューム、もしくし、7ステップ * 1サブボリュームとなる。

1. ユーザ指定分割
    * パラメータファイルによる指定では、分割数の積とプロセス数が一致しない場合はエラーとする。

## ステージング環境での実行方法
スーパーコンピュータにおけるステージング環境での実行方法に関して記述する。
パラメータファイルの指定とファイル転送の指定に関しては整合性を図り、フィルタプログラムを起動する必要がある。
また、フィルタプログラムの出力形式によっては、複数プロセスから1つのファイルに出力を行う場合がある。
そのような場合には出力先を複数プロセスからアクセス可能な共有ディレクトリを指定する必要がある。

### 実行シェルとパラメータファイル

    ```
    #!/bin/bash -x
    #
    #PJM --rsc-list "elapse=01:00:00"
    #PJM --rsc-list "node=64"
    #PJM --rsc-list "rscgrp=small"
    #PJM --stg-transfiles all
    #PJM --mpi "proc=64"
    #PJM --mpi "use-rankdir"
    #PJM --stgin  "rank=* ./filter             %r:./"		…………①
    #PJM --stgin  "rank=* ./param.txt          %r:./" 		…………②
    #PJM --stgin  "rank=0 /data/ucd/ucd*.dat    0:../"		…………③
    #PJM --stgout "rank=* %r:../output*.dat        ./" 		…………④
    #PJM --stgout "rank=* %r:./pbvr_filter.*      ./LOG/"	…………⑤
    #PJM -S
    
    . /work/system/Env_base
    
    export PARALLEL=8
    export OMP_NUM_THREADS=8
    
    mpiexec -n 64 lpgparm -p 4MB -s 4MB -d 4MB -h 4MB -t 4MB filter param.txt　　………⑥
    ```

1. 実行モジュールを各プロセスのランクディレクトリに転送
1. パラメータファイルを各プロセスのランクディレクトリに転送
1. 入力データを共有ディレクトリに転送(パラメータファイル内で指定するファイル)
1. 出力データを共有ディレクトリからローカルディレクトリに転送
1. ログおよびエラーファイルをランクディレクトリからローカルディレクトリに転送
1. 各プロセスのランクディレクトリ内のパラメータファイルを引数として各プロセスのランクディレクトリ内の実行モジュールを起動。

    ```
    #
    in_dir=../			…………⑦
    field_file=pd3d.fld		
    out_prefix=case0			
    out_dir=./			…………⑧
    file_type=0			…………⑨
    n_layer=3
    start_step=0
    end_step=511
    ```
    
1. 入力データのパスを指定(ステーシング環境では相対パスによる指定、上記例では、共有ディレクトリから入力データを読み込む)
1. 出力データのパスを指定(ステージング環境では相対パスによる指定、上記例では、各プロセス内のランクディレクトリへ出力
1. ファイル出力形式の指定(上記例では、SPLIT形式)

### 入出力ファイルとディレクトリ
ステージング環境におけるフィルタプログラムの入出力ファイルとディレクトリの関係を以下に示す。
入出力先を共有ディレクトリに指定した場合は問題ない(ログ&エラーファイルを除く)。
出力データに関しては、SPLIT形式のみランクディレクトリに出力可能である。
他のファイル形式ではデータ集約処理のため共有ディレクトリの使用が必要となる。

| IO | 種別 | ランクディレクトリ | 共有ディレクトリ |
|----|------|------------------|------------------|
| 入力 | パラメータファイル | ○※1 | ○ |
| 入力 | 入力データ | ○※2 | ○ |
| 出力 | 出力データ（SPLIT形式） | ○ | ○ |
| 出力 | 出力データ（ステップ集約形式） | × | ○ |
| 出力 | 出力データ（サブボリューム集約形式） | × | ○ |
| 出力 | ログ＆エラーファイル | ○※3 | × |

※1. パラメータファイルはランク0のみが入力  
※2. 全プロセスのランクディレクトリに全入力ファイルの転送が可能な場合。  
※3. 出力先はランクディレクトリに固定

## 要素タイプの混在した非構造格子の実行
複数要素タイプを含んだ非構造格子のボリュームデータの場合、フィルタプログラムでは、まず単一要素タイプ毎に分割したUCDバイナリデータを生成し、その後、その単一要素タイプのUCDバイナリデータをフィルタプログラムでサブボリューム分割をし、PBVRサーバの入力となるファイル出力を行う。  
次に示すようにパラメータファイル内のパラメータ名「multi_element_type」に1を設定することにより、フィルタプログラムは要素タイプ毎に分割したサブボリューム分割ファイルの出力を行う。

```
#
in_dir=.
in_prefix=MULTI
in_suffix=.dat
out_dir=.
out_prefix=div
out_prefix=.dat
format=%03
start_step=1
end_step=20
multi_element_type=1
```

要素タイプ毎に出力されるファイルは、ファイル名の先頭に要素タイプの2桁のコードが付加されたファイル名となる。
以下に要素名と要素タイプコードの一覧を示す。

| 要素名         | 要素タイプコード |
|--------------|------------------|
| 3角形         | 2                |
| 4角形         | 3                |
| 4面体         | 4                |
| ピラミッド     | 5                |
| プリズム       | 6                |
| 6面体         | 7                |
| 3角形2次       | 9                |
| 4角形2次       | 10               |
| 4面体2次       | 11               |
| 6面体2次       | 14               |

上記パラメータファイルで4面体一次元要素と4面体二次元要素から構成されるボリュームデータの場合には以下のような出力ファイル名となる。


| オリジナル混合データ |
|------------------|
| MULTI001.dat     |
| MULTI002.dat     |
| MULTI003.dat     |
| MULTI004.dat     |
| MULTI005.dat     |
| ...              |
| MULTI020.dat     |

↓分割

| 4面体一次データ | 4面体二次データ |
|----------------|-----------------|
| 04-div001_～   | 11-div001_～    |
| 04-div002_～   | 11-div002_～    |
| 04-div003_～   | 11-div003_～    |
| 04-div004_～   | 11-div004_～    |
| 04-div005_～   | 11-div005_～    |
| ...            | ...             |
| 04-div020_～   | 11-div020_～    |
