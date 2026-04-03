# OpenFOAMの出力結果の可視化方法
OpenFOAMの計算結果のデータをPBVRで可視化するには、PBVRで処理可能なファイル形式（VTK、EnSight Gold、CGNS等）に変換する必要がある。そのためにOpenFOAMの機能であるfoamToVTKやfoamToEnsightを利用する。<br>
実行例は以下の通り。(OpenFOAMコマンドを有効にする方法については、[この記事](#ensight-gold形式のサンプルデータの作成方法について)を参照。)
```
foamToEnsight -no-boundary -time 0:1 # Ensight Gold形式に変換する 
foamToVTK -no-boundary -time 0:1 # VTK形式に変換する
```
`time`オプションで変換するデータの時間を指定することができる。
`no-boundary`オプションで外側のポリゴンデータを取り除き、内側のボリュームデータのみを変換する。
PBVRでは外側のポリゴンを含むデータを表示できないので、内側のボリュームデータのみを変換する。
OpenFOAMのバージョンによっては対応していないコマンド・オプションが存在するのでマニュアルやヘルプコマンドで確認する必要がある。コマンド・オプションが存在しない場合、`paraFoam`コマンドを使用してParaView用のファイルを作成し、ParaViewで変換したいファイル形式で出力する方法もある。

# OpenFOAMへのpbvr組み込み
OpenFOAMにpbvr付属のFoamToPbvrアダプターを挿入することで、OpenFOAMソルバーが可視化用粒子を生成できるようになる、このアダプターは以下のFilterディレクトリに格納されており、粒子サンプラ同様、粒子生成ライブラリを参照、リンクすることで使用可能となる。アダプターは計算された物理値の変数配列をvtkライブラリを用いてvtkUnstructuredGridクラスに変換し、粒子サンプラへと引き渡す。以下ではPBVRに付属したOpenFOAMのサンプルコードの動作手順を示す。
```
CS-IS-PBVR/Server/Insitulib/unstruct/Filter
```

## 環境設定
本事例ではJAEA所有のスパコン(SGI8600)でサンプルコードを動作させた。

【コードのバージョン】 release_v3.6.0

【モジュール】 gnu/12.4.0, openmpi/5.0.3

【OpenFOAM】 10（財団版）(プリインストール済 ``/home/app/OpenFOAM/OpenFOAM-10``)

【サンプルコード名】 cavity flow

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
rsync -r /home/app/OpenFOAM/OpenFOAM-10 /Path/To/OpenFOAM
rsync -r /home/app/OpenFOAM/ThirdParty-10 /Path/To/OpenFOAM
```

### OpenFOAMコマンドの有効化
下図の赤線部分のように`/Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc`の`WM_COMPILER`を`Gcc`、`FOAM_INST_DIR`を`/Path/To/OpenFOAM/OpenFOAM-10`と設定する。

 <p align="center">
 <img src="../img/OpenFOAM/OpenFOAM_2.png" alt="workload" width=40%>
 </p>

以下のコマンドを実行する。
```
source /Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc # OpenFOAMコマンド有効化
cd /Path/To/OpenFOAM/OpenFOAM-10
./Allwmake -j$(nproc)                           # OpenFOAMビルド
source /Path/To/OpenFOAM/OpenFOAM-10/etc/bashrc # OpenFOAMコマンド更新
icoFOAM –help                                   # OpenFOAMコマンドが使用できるか確認
```

### OpenFOAMのコンパイル設定
`/Path/To/OpenFOAM/OpenFOAM-10/wmake/rules/linux64Gcc/c++`にて項目`CC`を下図のように変更する。
```
CC          = mpic++ -std=c++14 -m64 -fopenmp
```

<p align="center">
<img src="../img/OpenFOAM/OpenFOAM_3.png" alt="workload" width=60%>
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
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk # サンプルコードのディレクトリに移動
wclean                                                              # 必要があれば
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
cd /Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
mkdir particle_out
```

以下の通りに環境変数を設定する。`VIS_PARAM_DIR`は粒子パラメータを参照するための環境変数。`PARTICLE_DIR`は粒子データを格納するための環境変数。
```
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk/particle_out
```

以下のコマンドを実行する。
```
./Allrun.pre # 前処理
decomposePar # 領域分割
```

以下のコマンドでサンプルコードを実行する。
```
mpirun -n 2 icoFoam -parallel
```

### デーモンの実行
新規タブを開き、スパコンに接続し、以下のコマンドを実行する。
```
module purge; module load gnu/12.4.0 openmpi/5.0.3
cd /Path/To/CS-IS-PBVR/Server
export VIS_PARAM_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk
export PARTICLE_DIR=/Path/To/CS-IS-PBVR/Server/Example/C/gcc_mpi_omp/cavity_flow_vtk/particle_out
./pbvr_server [ポート番号] # ポート番号は任意(デフォルトは60000)
```

“waiting connection… ”　というログが出れば成功。接続待ち状態となっているので、停止せずにクライアント側からの接続操作に移る。

### ポートフォワーディング・クライアント実行
遠隔サーバーへのポートフォワーディング、クライアント実行、接続方法については[チュートリアル](./Tutorial2_JP.md#ログインノード経由で対話ノードに接続する例pbs環境)を参照する。


## サンプルコードの可視化結果
サンプルコードの可視化結果は以下の図の通りである。この時の可視化パラメータを以下に記載する。

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_5.png" alt="workload" width=80%>
 </p>

* 時間ステップ: 300（定常状態）

Transfer function
* Color Function Synthesizer : C1
* Opacity Function Synthesizer : O1
* Color Map Function [C1] : f(q1)
* Opacity Map Function[O1] : f(q1)
* minmax mode: server size Min Max

グリフ
* scale factor : 0.1
* Distribution mode: AllPoints
* Size: constant
* Color : Variables Array
  * Number of variables: 3
    * q1
    * q2
    * q3

plot over line 
* Resolution:256
* Target: q1
* Start point: (0.5, 0, 0.05)
* End point: (0.5, 1, 0.05) 

## サンプルコードについて

### 計算内容

このサンプルコードの計算内容は2次元cavity flowである。z方向は周期境界条件を課して一様としている。

計算パラメータは以下の通りである。
* MPI並列数: 2MPI
* 上壁面速度(m/s): 1
* セル数(n_x, n_y, n_z): 400(20, 20, 1)
* セルタイプ:hexahedra
* 計算領域(L_x, L_y, L_z): (1, 1, 0.5)
* レイノルズ数(動粘性係数): 100


### インクルードファイルについて

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_6.png" alt="workload" width=40%>
 </p>

上図はあくまで一例であり、必要なファイルはソルバーによって変化する。

### icoFoam.CでのPBVR関数組込＆出力間隔制御

ここではicoFoam.CへのPBVR関数組込と出力間隔制御の事例を説明する。

アダプターはOpenFOAMと同様、インクルードファイルを挿入する方式を採用している。図のように指定のフィルターファイル（赤線）を展開することで、PBVRの関数を呼び出している。（詳細は後述）

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_7.png" alt="workload" width=40%>
 </p>

アダプターには2種類あり、polyhedronタイプと混合要素タイプがある。混合要素タイプの方はOpenFOAM のcellModel Classに含まれるHEX, WEDGE、PRISM,　PYRタイプのセルのみ可視化可能だが処理速度が早い。一方で、polyhedronタイプはセルをそのまま扱えるので対応範囲が広い。

後述する使用方法について2つに違いはないが、混ぜ合わせて使用するとエラーの原因となるので、どちらか一方のみを使用するよう注意されたし。

| 対応タイプ       | ファイル名                                                             |
|-----------------|------------------------------------------------------------------|
| 混合要素タイプ    | Conversion_from_OpenFOAM_to_vtk_***.h    |
| 多面体タイプ　    | Conversion_from_OpenFOAM_to_vtkpolyhedron_***.h      |

アダプターは初回使用時には(**initial_step** )がついた.hファイルを、2回目以降は(**later_step**)が付いた.hファイルを使用する。

##  FoamToPbvrアダプターについて

ここではOpenFOAM形式からVTK形式への情報詰め替え処理を実施するFoamToPbvrアダプターについて説明する。
このアダプターはvtkライブラリ関数を用いて、OpenFOAM形式の座標、接続情報、変数データを粒子サンプラが対応しているvtk形式に変換を行うものである。
変数データについては毎出力ステップ毎に変換処理を行うが、座標、接続情報データに関しては初回出力ステップのみ変換処理を行い、処理コストを削減している。
また、変換処理の際にセルデータからポイントデータへの変換処理も行なっている。


### 可視化用変数を増やす手順

可視化したい計算パラメータを変更、追加したい場合はアダプターを編集する必要がある。

アダプターは``($install_dir_pbvr)/CS-IS-PBVR/IS_DaemonAndSampler /Insitulib/unstruct/Filter``ディレクトリに格納されている。

以下の図の黒枠部分について、コピー&ペーストし、可視化対象の変数配列をInsertNextValue()に挿入すると変数が増やせる。その際、変数名が重複しないように注意。

 <p align="center">
 <img src="img/OpenFOAM/OpenFOAM_8.png" alt="workload" width=40%>
 </p>


## Ensight Gold形式のサンプルデータの作成方法について
CS-PBVRで使用するEnsight Gold形式のサンプルデータとしてOpenFOAMのチュートリアル「depthCharge3D」のシミュレーション結果を利用している。<br>
シミュレーションの実行方法とデータの出力方法を説明する。

### 環境設定
このチュートリアルはJAEA所有のスパコン(SGI8600)で実行した。<br>
別サーバーで動作させる場合、モジュール等は別途読み替えるように。<br>
【モジュール】　gnu/9.5.0　 openmpi/4.1.4<br>
【OpenFOAM】　v2206（ESI版）(プリインストール済 ``/home/app/OpenFOAM/OpenFOAM-v2206``)<br>
【shell】 bash<br>
なおモジュールのロードコマンドは以下の通り。

```
module purge; module load gnu/9.5.0　openmpi/4.1.4 
```

### OpenFOAMコマンドの有効化
OpenFOAMのインストールディレクトリのパスを($install_dir_foam)とすると、コピーコマンドは以下の通り。

```
cp -r /home/app/OpenFOAM/OpenFOAM-v2206  ($install_dir_foam)
cp -r /home/app/OpenFOAM/ThirdParty-v2206  ($install_dir_foam)
```

`$(install_dir_foam)`/OpenFOAM-v2206/etc/bashrcの`WM_COMPILER`がGccであることを確認する。
<p align="center">
<img src="img/OpenFOAM/OpenFOAM_10.png" alt="workload" width=60%>
</p>

`$(install_dir_foam)`/OpenFOAM-v2206/etc/bashrcの`projectDir`を`$(install_dir_foam)`/OpenFOAM-v2206に設定する
<p align="center">
<img src="img/OpenFOAM/OpenFOAM_9.png" alt="workload" width=60%>
</p>

OpenFOAMコマンドを有効化する。`bashrc`を実行する。

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
```

OpenFOAMディレクトリ内の`Allwmake`を実行する。

```
cd OpenFOAM-v2206
./Allwmake
```

`bashrc`を再び実行する。以下のコマンドでヘルプログが出たら有効化されている。

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
icoFoam –help
```

### シミュレーションの実行
実行方法は以下の通り。
```
# チュートリアル「depthCharge3D」のディレクトリに移動
cd $(install_dir_foam)/OpenFOAM-v2206/tutorials/multiphase/compressibleInterFoam/laminar/depthCharge3D

# 初期条件をコピー
cp -r 0.orig 0

# メッシュを生成する
blockMesh
setFields　# 計算ドメインをサブドメインに分割し各サブドメインを割り当てる
decomposePar # メッシュを分割する

# シミュレーションを実行する
mpirun -np 4 compressibleInterFoam -parallel > output.log
tail -f output.log # シミュレーション状況を確認する
```

### サンプルデータの作成
シミュレーション結果からサンプルデータを作成する。実行方法は以下の通り。<br>
`time`オプションで変換するデータの時間を指定することができる。<br>
`no-boundary`オプションで外側のポリゴンデータを取り除き、内側のボリュームデータのみを変換する。

```
reconstructPar -time 0:0.1　# すべてのプロセッサのデータをまとめる
foamToEnsight -no-boundary -time 0:0.1 # Ensight Gold形式に変換する 
foamToVTK -no-boundary -time 0:0.1 # VTK形式に変換する
```

