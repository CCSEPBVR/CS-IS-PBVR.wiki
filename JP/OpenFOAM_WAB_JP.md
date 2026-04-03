# OpenFOAMの都市風況サンプルコードの可視化手順 (v3.6.0)
OpenFOAMにpbvr付属のFoamToPbvrアダプターを挿入することで、OpenFOAMソルバーが可視化用粒子を生成できるようになる。このアダプターは以下のFilterディレクトリに格納されており、粒子サンプラ同様、粒子生成ライブラリを参照、リンクすることで使用可能となる。アダプターは計算された物理値の変数配列をvtkライブラリを用いてvtkUnstructuredGridクラスに変換し、粒子サンプラへと引き渡す。以下ではPBVRに付属したOpenFOAMの都市風況サンプルコードの動作手順を示す。
```
CS-IS-PBVR/Server/Insitulib/unstruct/Filter
```

## 環境設定
本事例ではJAEA所有のスパコン(SGI8600)でサンプルコードを動作させた。

【コードのバージョン】 release_v3.6.0

【モジュール】 gnu/12.4.0 openmpi/5.0.3

【OpenFOAM】 v2206（esi版）(プリインストール済 ``/home/app/OpenFOAM/OpenFOAM-v2206``)

【サンプルコード名】 wind around building

【vtk】 Version 9.2.2 (プリインストール済 ``/home/center/viztools/VTK-9.2.2``)

【shell】 bash

モジュールのロードコマンドは以下の通り。
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
```

以下のライブラリはインストールしているものとする。
- uWebSockets(インストール方法は[こちら](./BuildLinux_JP.md#uwebsockets必須))
- VTK(インストール方法は[こちら](./BuildLinux_JP.md#vtk任意))
- KVS(インストール方法は[こちら](./BuildLinux_JP.md#kvs必須))
  - **※KVS/kvs.confの`KVS_SUPPORT_EXTENDED_FILE_FORMAT`を1に設定してビルド・インストールする必要がある**

以下の環境変数を設定しているものとする。
```
export KVS_DIR=/Path/To/CS-IS-PBVR/KVS/install
export KVS_UWS_DIR=/Path/To/uWebSockets
export VTK_VERSION=9.x (例:9.3.1の場合9.3)
export VTK_INCLUDE_PATH=/Path/To/VTK-9.x.x
export VTK_LIB_PATH=/Path/To/VTK-9.x.x
```

## OpenFOAMの設定
OpenFOAMにてpbvrのライブラリを用いるために、コンパイル設定をpbvrと一致させる。

### OpenFOAMのソースコードの用意
設定を変更するのでプリインストールされている場合はローカルにコピーし、設定を変更する。SGI8600の場合は以下のコマンドでコピーする。
```
mkdir /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/OpenFOAM-v2206 /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/ThirdParty-v2206 /Path/To/OpenFOAM
```

### OpenFOAMコマンドの有効化
下図の赤線部分のように`/Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc`の`WM_COMPILER`を`Gcc`、`projectDir`を`/Path/To/OpenFOAM/OpenFOAM-v2206`と設定する。

 <p align="center">
 <img src="../img/OpenFOAM/OpenFOAM_WAB_2.png" alt="workload" width=40%>
 </p>

以下のコマンドを実行する。
```
source /Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc # OpenFOAMコマンド有効化
cd /Path/To/OpenFOAM/OpenFOAM-v2206
./Allwmake -j$(nproc)                              # OpenFOAMビルド
source /Path/To/OpenFOAM/OpenFOAM-v2206/etc/bashrc # OpenFOAMコマンド更新
icoFOAM –help                                      # OpenFOAMコマンドが使用できるか確認
```

### OpenFOAMのコンパイル設定
`/Path/To/OpenFOAM/OpenFOAM-v2206/wmake/rules/General/Gcc/c++`にて項目`CC`を下図のように変更する。
```
CC          = mpic++$(COMPILER_VERSION) -std=c++14 -m64 -pthread -fopenmp
```
 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_3.png" alt="workload" width=60%>
 </p>

## ビルド方法
### PBVRのビルド
`/Path/To/CS-IS-PBVR/Server/pbvr.conf`の`PBVR_MACHINE`を`Makefile_machine_gcc_mpi_omp`に設定し、以下のコマンドを実行する。
```
cd /Path/To/CS-IS-PBVR/Server
make -j$(nproc)
```

### サンプルコードのビルド
以下のコマンドを実行し、サンプルコードをビルドすると、$FOAM_APPBINにバイナリが生成される。
```
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206 # サンプルコードのディレクトリに移動
wclean                                                                        # 必要があれば
wmake -j$(nproc)
```

## 実行方法
以下の手順で実行することを想定している
1. サンプルコードの実行
2. デーモンの実行
3. ポートフォワーディング
4. クライアントの起動・接続

### サンプルコードの実行
以下のコマンドを実行する。
```
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
mkdir particle_out
```

以下の通りに環境変数を設定する。`VIS_PARAM_DIR`は粒子パラメータを参照するための環境変数。`PARTICLE_DIR`は粒子データを格納するための環境変数。
```
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206/particle_out
```

以下のコマンドを実行する。
```
./Allrun.pre # 前処理
decomposePar # 領域分割
```

以下のコマンドでサンプルコードを実行する。
```
mpirun -n 2 simpleFoam -parallel
```

### デーモンの実行
新規タブを開き、スパコンに接続し、以下のコマンドを実行する。
```
module purge; module load gnu/9.5.0 openmpi/4.1.4
cd /Path/To/CS-IS-PBVR/Server
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/windAroundBuildings_v2206/particle_out
./pbvr_server [ポート番号] # ポート番号は任意(デフォルトは60000)
```

“waiting connection… ”　というログが出れば成功。接続待ち状態となっているので、停止せずにクライアント側からの接続操作に移る。

### ポートフォワーディング・クライアント実行
遠隔サーバーへのポートフォワーディング、クライアント実行、接続方法については[チュートリアル](./Tutorial2_JP.md#ログインノード経由で対話ノードに接続する例pbs環境)を参照する。

## サンプルコードの可視化結果
サンプルコードの可視化結果は以下の図の通りである。この時の可視化パラメータを以下に記載する。

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_5.png" alt="workload" width=80%>
 </p>

* 時間ステップ: 400（定常状態）

Transfer function
* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O1
* Color Map Function [C1] : $dq1x * dq2y + dq2y * dq3z + dq3z * dq1x - dq1y * dq2x - dq2z * dq3y - dq3x * dq1z$
* Opacity Map Function[O1] : $dq1x * dq2y + dq2y * dq3z + dq3z * dq1x - dq1y * dq2x - dq2z * dq3y - dq3x * dq1z$
* minmax mode: User defined Min Max

グリフ
* scale factor : 15
* Distribution mode: Uniform Distribution
* Size: constant
* Color : Variables Array
  * Number of variables: 3
    * q1
    * q2
    * q3

plot over line 
* Resolution:256
* Target: q1
* Start point: (-20, 160, 50)
* End point: (350, 160, 50) 

## サンプルコードについて

### 計算内容

このサンプルコードの計算内容は3次元空間における都市まわりの風況シミュレーション(WindAroundBuilding)である。x方向に（手前側の境界面から）風が流入している。

計算パラメータは以下の通りである。粒子はQ値、グリフは風速の大きさ、plot over line は風速のx成分分布を示す
* MPI並列数: 2MPI (並列数を変更したい場合は[後述](#MPI並列数の変更方法)を参照)
* 流入速度(m/s): 10
* セル数: 185,237
* セルタイプ:hexahedra, pyramid, polyhedron
* 計算領域(L_x, L_y, L_z): (350,280,140)
* レイノルズ数(動粘性係数): 2.33e8(0.00001)


### インクルードファイルについて

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_6.png" alt="workload" width=40%>
 </p>

上図はあくまで一例であり、必要なファイルはソルバーによって変化する。

### simpleFoam.CでのPBVR関数組込＆出力間隔制御

ここではsimpleFoam.CへのPBVR関数組込と出力間隔制御の事例を説明する。

アダプターはOpenFOAMと同様、インクルードファイルを挿入する方式を採用している。図のように指定のフィルターファイル（赤線）を展開することで、PBVRの関数を呼び出している。（詳細は後述）

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_WAB_7.png" alt="workload" width=40%>
 </p>

アダプターには2種類あり、polyhedronタイプと混合要素タイプがある。ただし、このサンプルコードではpolyhedronタイプのみ使用可能。

| 対応タイプ       | ファイル名                                                             |
|-----------------|------------------------------------------------------------------|
| 多面体タイプ　    | Conversion_from_OpenFOAM_to_vtkpolyhedron_***.h      |

アダプターは初回使用時には(**initial_step** )がついた.hファイルを、2回目以降は(**later_step**)が付いた.hファイルを使用する。

##  FoamToPbvrアダプターについて

ここではOpenFOAM形式からVTK形式への情報詰め替え処理を実施するFoamToPbvrアダプターについて説明する。
このアダプターはvtkライブラリ関数を用いて、OpenFOAM形式の座標、接続情報、変数データを粒子サンプラが対応しているvtk形式に変換を行うものである。
変数データについては毎出力ステップ毎に変換処理を行うが、座標、接続情報データに関しては初回出力ステップのみ変換処理を行い、処理コストを削減している。
また、変換処理の際にセルデータからポイントデータへの変換処理も行なっている。

### MPI並列数の変更方法

ここではサンプルコードのMPI並列数を変更する手順について説明する。
MPI並列数をNに変更したい場合、前処理の段階からやり直す必要がある。``system/decomposeParDict`` の　``numberOfSubdomains``の数値をNに変更し、
下記のように、``N = x*y*z``が成り立つようにsimpleCoeffsの値を設定する。

変更後、Allrun.preを再実行する。
（この時、前処理のlogファイル(log....)を削除しておく必要がある）

```
  1 /*--------------------------------*- C++ -*----------------------------------*\
  2 | =========                 |                                                 |
  3 | \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
  4 |  \\    /   O peration     | Version:  v2206                                 |
  5 |   \\  /    A nd           | Website:  www.openfoam.com                      |
  6 |    \\/     M anipulation  |                                                 |
  7 \*---------------------------------------------------------------------------*/
  8 FoamFile
  9 {
 10     version     2.0;
 11     format      ascii;
 12     class       dictionary;
 13     object      decomposeParDict;
 14 }
 15 // * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
 16 
 17 numberOfSubdomains N;   ←この数字
 18 
 19 method          simple;
 20 
 21 simpleCoeffs
 22 {
 23   n ( x y z );　← 三つの数字の積がNに等しくなるように設定
 24   delta 0.001;
 25 }
 26 
```

その後、サンプルコードを並列数Nで実行する。

```
mpirun -n N simpleFoam -parallel
```


### 可視化用変数を増やす手順

可視化したい計算パラメータを変更、追加したい場合はアダプターを編集する必要がある。

アダプターは`/Path/To/CS-IS-PBVR/Server/Insitulib/unstruct/Filter`ディレクトリに格納されている。

以下の図の黒枠部分について、コピー&ペーストし、可視化対象の変数配列をInsertNextValue()に挿入すると変数が増やせる。その際、変数名が重複しないように注意。

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_8.png" alt="workload" width=40%>
 </p>


