# KVSMLコンバータ

## 概要
KVSMLコンバータはCFDの出力として利用される様々なファイル形式をCS-PBVR向けのKVSML形式に変換するライブラリです.出力ファイルはKVSMLデータ本体と, そのメタデータを記述するPFI/PFLファイルです.

## 必要環境

-   C++17に対応したC++コンパイラ
-   GNU Make (ただしCygwinは除く)またはVisual Studio nmake
-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2以降](https://gitlab.kitware.com/vtk/vtk)

<!-- 
## 実行方法

事前に各種動的ライブラリへのパスは通しているか, DLL を bin 以下などにコピーしてください.<br>
インストール先の bin ディレクトリ以下のバイナリに対し, 以下実行します.

```bash
kvsml-converter <入力ファイル>
```

MPI を有効化してビルドしたならば, OpenMPI の場合以下実行してください.

```bash
mpirun -np <並列数> kvsml-converter-mpi <設定ファイル>
```

## 設定ファイル概要

設定ファイルの例を以下示します.

```xml
<kvsmlConverter version="0">
  <target>
    <input>
      <single>
        ../Example/Input/periodicPiece.vtu
      </single>
    </input>
  </target>
  <target>
    <input meshDeformation="0">
      <serial>
        <directoryPath>
          ../Example/Input/Hex
        </directoryPath>
        <prefix>hex</prefix>
        <extension>vtu</extension>
      </serial>
    </input>
    <output>
      <directoryPath>
        /tmp/hex
      </directoryPath>
      <prefix>
        output
      </prefix>
    </output>
  </target>
  <target>
    <input>
      <distributed stepId="0" lastStepId="1">
        <directoryPath>
          ../Example/Input/Pvtu/example_0
        </directoryPath>
        <wildcard>example*.vtu</wildcard>
      </distributed>
      <distributed stepId="1" lastStepId="1">
        <directoryPath>
          ../Example/Input/Pvtu/example_1
        </directoryPath>
        <wildcard>example*.vtu</wildcard>
      </distributed>
    </input>
    <output>
      <directoryPath>
        /tmp/pvtu
      </directoryPath>
      <prefix>
        output
      </prefix>
    </output>
  </target>
</kvsmlConverter>
```

kvsmlConterter 要素の version 属性は**必ず指定してください**.<br>
kvsmlConterter/target 要素はファイルのまとまりです.<br>
kvsmlConterter/target/input 要素は入力ファイルを設定します.<br>
以下子要素を設定します.

- kvsmlConterter/target/input/single 要素は単一ファイルを設定します.
- kvsmlConterter/target/input/serial 要素は単一領域の時刻歴ファイルを設定します.
- kvsmlConterter/target/input/distributed 要素は複数領域の 1 ファイル, または時刻歴ファイルを設定します.
- kvsmlConterter/target/input/\*/directoryPath 要素は入力ファイルディレクトリです.
- kvsmlConterter/target/input/\*/wildcard 要素は入力ファイルのファイルパターンです. 後述の prefix, extension 要素より優先されます.
- kvsmlConterter/target/input/\*/prefix 要素は入力ファイルプレフィックスです. 未指定が可能です.
- kvsmlConterter/target/input/\*/extension 要素は入力ファイルのドットなし拡張子です. 未指定が可能です.

また, kvsmlConterter/target/input 要素の子要素に以下属性を設定可能です.

| `single`, `serial`と`distribution`属性 | 概要                                           |
| -------------------------------------- | ---------------------------------------------- |
| `stepId`                               | ステップ番号. 0 始まり. `distibuted`要素に必須 |
| `lastStepId`                           | 最終ステップ番号. `distibuted`要素に必須       |
| `gridType`                             | `Structured` か `unstructured`                 |
| `binary`                               | 1 のとき, EnsightGold バイナリ形式             |
| `q`                                    | Plot3D Q ファイルパス                          |
| `f`                                    | Plot3D F ファイルパス                          |

ファイルフォーマットごとに, 以下属性を設定する必要があります.

| ファイルフォーマット | 指定すべき属性       |
| -------------------- | -------------------- |
| \*.vtk               | `gridType`           |
| \*.vtm               | `gridType`           |
| \*.case              | `binary`             |
| \*.xyz               | `q`, `f`, `gridType` |

kvsmlConterter/target/output 要素は出力を設定します.<br>
未指定も可能です.

- kvsmlConterter/target/output/directoryPath 要素は出力ディレクトリを設定します. 未指定の場合, 入力と同じディレクトリに出力されます.
- kvsmlConterter/target/output/prefix 要素は出力ファイルプレフィックスを設定します. 未指定の場合, 適当に設定されるため, 意図しない結果になる場合があります.

## 設定ファイル例

以下 Example/Input 以下に格納されています.

| ファイル名        | 概要                                                |
| ----------------- | --------------------------------------------------- |
| convert\*.xml     | kvsml-converter, kvsml-converter-mpi の入力ファイル |
| merge-config0.xml | マルチブロックデータのマージ設定ファイル例          |

-->

## 実行方法

ビルド成功後, Example/Release, またはインストール先/binにkvsml-converterというバイナリが生成されます.<br>
このバイナリは入力ファイルをKVSML形式に変換し, 出力先ディレクトリに保存します.<br>
出力ファイルはKVSMLデータと, そのメタデータを記述するPFI/PFLファイルです.<br>
サンプルコードの実行方法は以下の通りです.<br>

```bash
<パス>/kvsml-converter <入力ファイル> <出力先ディレクトリ>
```

例として.vtuファイルをKVSML形式に変換します.<br>
カレントディレクトリがCS-IS-PBVR/CS_server/KVSMLConverterの場合, 以下コマンドとなります.

```bash
# 入力ファイルの場所はExample/Input/VTKExamples/src/Testing/Data/fire_ug.vtu
# 出力先ディレクトリはfire_ug
Example/Release/kvsml-converter ./Example/Input/VTKExamples/src/Testing/Data/fire_ug.vtu ./fire_ug
```

実行すると, 以下ファイルが作成されます.

-   KVSMLファイル一式
    -   fire_ug_2_00000_0000001_0000001.kvsml
    -   fire_ug_2_00000_0000001_0000001_coord.dat
    -   fire_ug_2_00000_0000001_0000001_connect.dat
    -   fire_ug_2_00000_0000001_0000001_value.dat
-   fire_ug.pfi
-   fire_ug.pfl

時系列ファイルの例として.vtuの時系列ファイルをKVSML形式に変換します.<br>
入力ファイルとして時系列ファイルを指定する場合はワイルドカード(*)を使用してください.<br>
macOSかLinuxの場合, 入力ファイルはシングルクォーテーションで囲んで指定してください．<br>
Windowsの場合, 入力ファイルはシングルクォーテーションで囲まずに指定してください．<br>
カレントディレクトリがCS-IS-PBVR/CS_server/KVSMLConverterの場合, 以下コマンドとなります.

```bash
# 入力ファイルの場所はExample/Input/Tetra/tetra_only_*.vtu
# 出力先ディレクトリはTetra
(macOS or Linux):Example/Release/kvsml-converter 'Example/Input/Tetra/tetra_only_*.vtu' Tetra
(Windows):Example\Release\kvsml-converter.exe Example\Input\Tetra\tetra_only_*.vtu Tetra
```

実行すると, 以下ファイルが作成されます.

-   KVSMLファイル一式(*:0~9)
    -   tetra_only_1_0000*_0000001_0000001.kvsml
    -   tetra_only_1_00000_0000001_0000001_coord.dat
    -   tetra_only_1_00000_0000001_0000001_connect.dat
    -   tetra_only_1_0000*_0000001_0000001_value.dat
-   tetra_only_1.pfi
-   tetra_only.pfl
   
## サンプル一覧

以下 Example 以下に格納されています.

| ファイル名         | 関数名                 | 概要                                                                   |
| ------------------ | ---------------------- | ---------------------------------------------------------------------|
| AVSExample.cpp     | AvsUcd2Kvsml           | AVS UCD ファイルの読み込み                                             |
| CgnsExample.cpp    | Cgns2Kvsml             | CGNS ファイルの読み込み                                                |
| EnSightExample.cpp | Case2Kvsml             | EnSight Gold バイナリファイルの読み込み                                 |
| Plot3dExample.cpp  | Plot3d2Kvsml           | PLOT3D ファイルの読み込み                                              |
| PvtsExample.cpp    | Pvts2Kvsml             | PVTS 形式ファイル読み込み                                              |
| PvtuExample.cpp    | Pvtu2Kvsml             | 単一 PVTU 形式ファイル読み込み                                         |
| PvtuExample.cpp    | SeriesPvtu2Kvsml       | 時系列 PVTU 形式ファイル分散読み込み                                   |
| PvtuExample.cpp    | SeriesPvtu2KvsmlWhole  | 時系列 PVTU 形式ファイル一括読み込み                                   |
| StlExample.cpp     | Stl2Stl                | STL 読み込み                                                         |
| StlExample.cpp     | Stl2Kvsml              | STL 読み込み                                                         |
| VtiExample.cpp     | StructuredPoints2Kvsml | StructuredPoints 形式(レガシー VTK 形式)読み込み                       |
| VtiExample.cpp     | Vti2Kvsml              | 単一 VTI 形式ファイル読み込み                                          |
| VtiExample.cpp     | SeriesVti2Kvsml        | 時系列 VTI 形式ファイル読み込み                                        |
| VtmExample.cpp     | Vtm2Kvsml              | 非構造格子のみの VTK MultiBlock 読み込み                               |
| VtmExample.cpp     | SeriesVtm2Kvsml        | 非構造格子のみの時系列 VTK MultiBlock 読み込み                          |
| VtpExample.cpp     | Vtp2Kvsml              | VTP 形式ファイル読み込み                                               |
| VtrExample.cpp     | Vtr2Kvsml              | VTR 形式ファイル読み込み                                               |
| VtsExample.cpp     | Vts2Kvsml              | VTS 形式ファイル読み込み                                               |
| VtuExample.cpp     | Vtu2Kvsml              | VTU 形式ファイル読み込み                                               |
| VtuExample.cpp     | SeriesVtu2Kvsml        | 時系列 VTU 形式ファイル読み込み                                        |
| VtuExample.cpp     | PointVtu2Kvsml         | 節点のみの VTU 形式ファイル読み込み                                    |
| VtuExample.cpp     | LineVtu2Kvsml          | 線分のみの VTU 形式ファイル読み込み                                    |
| VtuExample.cpp     | TriangleVtu2Kvsml      | 三角要素のみの VTU 形式ファイル読み込み                                |

## 入力例一覧

以下 Example/Input 以下に格納されています.

| ディレクトリ名         | 概要                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| Hex                    | 時系列六面体非構造格子                                                                     |
| MultiBlock             | 複数のデータ型を格納したマルチブロック                                                     |
| pbvr_sample_data       | [CCSEPBVR/pbvr_sample_data](https://github.com/CCSEPBVR/pbvr_sample_data) (外部リポジトリ) |
| Polygon                | ポリゴンデータ                                                                             |
| Pvts                   | 分散構造格子                                                                               |
| Pvtu                   | 時系列分散混合要素非構造格子                                                               |
| Tetra                  | 時系列四面体非構造格子                                                                     |
| TetraAndHex            | 時系列四面体と六面体混合非構造格子                                                         |
| Triangle               | 三角要素非構造格子                                                                         |
| UnstructuredMultiBlock | 時系列混合要素非構造格子マルチブロック                                                     |
| Vertex                 | 節点要素非構造格子                                                                         |
| Vti                    | 時系列構造格子                                                                             |
| VTKExamples            | [Kitware/vtk-examples](https://gitlab.kitware.com/vtk/vtk-examples) (外部リポジトリ)           |

## Ensight Gold形式のサンプルデータの作成方法について
Ensight Gold形式のサンプルデータとしてOpenFOAMのチュートリアル「depthCharge3D」のシミュレーション結果を利用している。<br>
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
OpenFOAMのインストールディレクトリのパスを($install_dir_foam)とすると、コピーコマンドは以下の通り、

```
cp -r /home/app/OpenFOAM/OpenFOAM-v2206  ($install_dir_foam)
cp -r /home/app/OpenFOAM/ThirdParty-v2206  ($install_dir_foam)
```

ここから、OpenFOAMコマンドを有効化する。まず、一度`bashrc`を実行する。

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
```

OpenFOAMディレクトリ内の`Allwmake`を実行する。

```
cd OpenFOAM-v2206
./Allwmake
```

`bashrc`を再び実行することで有効化準備は完了。以下のコマンドでヘルプログが出たら有効化されている。

```
source ($install_dir_foam)/OpenFOAM-v2206/etc/bashrc
icoFOAM –help 
```

### シミュレーションの実行
シミュレーションを実行する。実行方法は以下の通り。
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

## リンク

-   [遠隔可視化ソフトウェア：PBVR (Particle Based Volume Rendering)](https://ccse.jaea.go.jp/software/PBVR/)
-   [naohisas/KVS: Kyoto Visualization System - GitHub](https://github.com/naohisas/KVS)
-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)

