# Windows環境でのビルド
フィルタプログラムおよびサーバプログラムはC++で実装されており、コンフィグファイルで設定することで逐次処理版、スレッド並列処理用のOpenMP版、および、超並列処理用のMPI + OpenMP版を切り替えてビルドできる。
クライアントプログラムはC++、QtとOpenGLによって実装されている。

## ソースコードのクローン
gitコマンドを利用して以下のようにクローンを行う。

```
git clone https://github.com/CCSEPBVR/CS-IS-PBVR.git
cd CS-IS-PBVR
git checkout release/vX.X.X
```

## フィルタ・サーバのビルド
任意のディレクトリにクローンされたソースコードパッケージの中でCS-IS-PBVR/CS_Server/ディレクトリは以下のpbvr.conf、Makefileによってコンパイルされる。
pbvr.confファイルによりmakeを設定し、フィルタ、サーバプログラムをビルドする。
CS-IS-PBVR/CS_server/ディレクトリの構成は以下の通りである。

```
CS-IS-PBVR
└── CS_server
    ├── Makefile ※2     - CS_server/配下のソースコードをコンパイルする
    ├── pbvr.conf ※2    - makeの設定ファイル
    ├── pbvr.sln
    ├── pbvr.v12.suo
    ├── Client          - OpenGL版クライアントプログラム(旧クライアント)
    ├── Common          - プロトコル、通信、共通ライブラリ
    ├── Filter          - フィルタプログラム
    ├── FunctionParser  - 数式処理ライブラリ
    ├── KMATH           - 並列乱数生成ライブラリKMATH
    ├── KVS             - 可視化ライブラリ KVS
    ├── Script          
    ├── Server          - サーバプログラム
    ├── arch            - 各環境のコンパイラの設定ファイル
    └── glui            - GUI用ウィジェットライブラリ
```

※1. このKVSはクライアントプログラムでは使用されない、このKVSはサーバ上の並列可視化処理に特化した独自のバージョンである。
※2. Windows環境ではMakefileとpbvr.confの代わりにVisual Studio用のソリューションファイルpbvr.slnを用いる。

pbvr.confにおいて変数の入力値を変更することで、インストールする機能を指定する。  
pbvr.confの変数一覧を以下に示す。

| 変数                | 入力値      | 説明                              |
|---------------------|-------------|-----------------------------------|
| PBVR_MACHINE        | 文字列      | arch/配下のコンパイル設定ファイル   |
| PBVR_MAKE_CLIENT    | 0 or 1      | OpenGL版クライアントのサポートの有無|
| PBVR_MAKE_FILTER    | 0 or 1      | フィルタのサポートの有無            |
| PBVR_MAKE_SERVER    | 0 or 1      | サーバのサポートの有無              |
| PBVR_SUPPORT_KMATH  | 0 or 1      | KMATHサポートの有無（サーバのみ) ※1   |
| PBVR_SUPPORT_VTK    | 0 or 1      | VTKサポートの有無（フィルタのみ）   |

※1. Windows版サーバでは並列乱数生成ライブラリKMATHを使用できないため、逐次乱数整数ライブラリTinyMTを用いる。  
変数PBVR_MACHINEではコンパイル環境に応じてarch/ディレクトリ配下に格納されているMakeFileの設定ファイルを指定する。

| ファイル名                       | 説明                                             |
|----------------------------------|--------------------------------------------------|
| Makefile_machine_gcc             | gccによる逐次版コンパイルの設定                   |
| Makefile_machine_gcc_omp         | gccによるOpenMP版コンパイルの設定                 |
| Makefile_machine_gcc_mpi_omp     | gccによるMPI+OpenMP版コンパイルの設定             |
| Makefile_machine_intel           | intelによる逐次版コンパイルの設定                 |
| Makefile_machine_intel_omp       | intelによるOpenMP版コンパイルの設定               |
| Makefile_machine_intel_mpi_omp   | intelによるMPI+OpenMP版コンパイルの設定           |
| Makefile_machine_s86_mpi_omp     | JAEA大型計算機上でコンパイルの設定                |
|                                  | Intelコンパイラとmptライブラリを使用              |
| Makefile_machine_fugaku_clang    | 富岳（ARM）clangモードでのコンパイルの設定        |
| Makefile_machine_fugaku_trad     | 富岳（ARM）tradモードでのコンパイルの設定         |

1. CS-IS-PBVR/CS_serverディレクトリ配下のpbvr.slnを実行し、MSVCを起動する。

1. OpenMPにより並列化されたプログラムを生成する場合は、下記プロジェクトファイルのOpenMPのサポートを有効化する。
    * Common
    * Filter
    * FunctionParser
    * KVS_Core
    * Server
    
    ServerプロジェクトファイルのOpenMPのサポートを有効化する例を示す。
    1. Serverを右クリックする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_1.png "workload")
    
    1. プロパティを選択する。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_2.png "workload")
    
    1. C/C++ -> 言語からOpenMPのサポートを「はい(/openmp)」にする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_3.png "workload")

1. ビルドの構成がRelease x64であることを確認する。
![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_4.png "workload")

1. ビルド -> ソリューションのビルドを選択してビルドを開始する。
![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_5.png "workload")

1. ビルド完了後、CS-IS-PBVR¥CS_server¥x64¥Release配下に、pbvr_filter.exe(フィルタ)、pbvr_server.exe(サーバ)の実行モジュールが生成されることを確認する。

### VTK用のフィルタビルド
以下の環境変数を設定する。

| 変数              | 値                                  |
|-------------------|-------------------------------------|
| VTK_VERSION       | n.n                                 |
| VTK_LIB_PATH      | d:\environments\VTK\lib             |
| VTK_INCLUDE_PATH  | d:\environments\VTK\include\vtk-n.n |

ここで、n.nには使用するVTKのバージョンを入力し、パスはVTKライブラリのインストール環境に合わせて書き換えること。

## クライアントのビルド
本クライアントプログラムは、オリジナルのKVSではなく改良した[独自バージョンのKVS](https://github.com/TO0603/KVS)を利用してビルドされる。
* GLUTのインストール  
    freeglutの[Webサイト](https://www.transmissionzero.co.uk/software/freeglut-devel/)から'freeglut-MSVC-3.0.0-2.mp.zip'をダウンロードし解凍する。解凍後、以下のディレクトリ構造に合わせて配置する。
        
* glewの配置  
    GLEWの[Webサイト](https://glew.sourceforge.net)から'glew-2.1.0-win32.zip'をダウンロードし解凍する。解凍後、以下のディレクトリ構造に合わせて配置する。

```
<BASE_DIR>
└── lib
    └── OpenGL
        ├── bin
        │   ├── freeglut.dll
        │   └── glew32.dll
        ├── include
        │   └── GL
        │       ├── eglew.h
        │       ├── freeglut.h
        │       ├── freeglut_ext.h
        │       ├── freeglut_std.h
        │       ├── glew.h
        │       ├── glut.h
        │       ├── glxew.h
        │       └── wglew.h
        └── lib
            ├── freeglut.lib
            ├── glew32.lib
            └── glew32s.lib
```

配置が完了したら以下のユーザー環境変数を設定する。

|変数|値|
|:--|:--|
|KVS_GLUT_DIR|&lt;BASE_DIR&gt;¥OpenGL
|KVS_GLEW_DIR|&lt;BASE_DIR&gt;¥OpenGL
|Path|&lt;BASE_DIR&gt;¥OpenGL¥bin

* KVSライブラリのインストール  
「x64 Native Tools Command Prompt for VS 2022」を起動し任意のインストール先に移動する。その後、QTPBVR用KVSライブラリをクローンする。

```
git clone git@github.com:TO0603/KVS.git
cd KVS
git checkout issueFix/Linux
```
    
KVS/kvs.confを以下の通りに編集する。
```
#=============================================================================
#  KVS enable/support flags
#  $Id: kvs.conf 1525 2013-04-11 02:58:08Z naohisa.sakamoto@gmail.com $
#=============================================================================
KVS_ENABLE_OPENGL     = 1
KVS_ENABLE_GLU        = 1
KVS_ENABLE_GLEW       = 1
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 1
KVS_SUPPORT_GLFW      = 0
KVS_SUPPORT_FFMPEG    = 0
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 1
KVS_SUPPORT_OPENXR    = 0 #imgui並びにOpenXR-SDKをインストールしている場合は1にする。
KVS_SUPPORT_PYTHON    = 0
KVS_SUPPORT_MPI       = 0
KVS_SUPPORT_EGL       = 0
KVS_SUPPORT_OSMESA    = 0
```

編集後、以下のユーザ環境変数を設定してプロンプトを再起動する。

|変数|値|
|:--|:--|
|KVS_DIR|&lt;BASE_DIR&gt; ¥KVS¥install

再起動後、&lt;BASE_DIR&gt; ¥KVSに移動し、ビルドとインストールを行なう。

```
c:¥>cd <BASE_DIR>¥lib¥KVS
<BASE_DIR>¥lib¥KVS>nmake
    ~~ビルドが完了するまで待つ~~
<BASE_DIR>¥lib¥KVS>nmake install
```

* QTPBVRのビルド  
1. CS-IS-PBVR/QTPBVR/ディレクトリ配下のQTPBVR.proをQtCreatorで開く。  
    開いた際に「有効な設定が見つかりません」と表示された場合は、「OK」ボタンをクリックする。
    プロジェクトの設定画面で「Desktop Qt 6.2.4 MSVC2019 64bit」のキットにチェックを入れ、「Configure Project」のボタンをクリックする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_6.png "workload")

1. ビルド設定をReleaseに切り替える。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_7.png "workload")

1. 下にスクロールし、環境変数KVS_DIRが設定されていることを確認する。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_8.png "workload")
    
1. 編集からqtpbvr.confの設定を確認します。.fbx、 .3dsフォーマットを読み込ませる場合はPBVR_SUPPORT_FBX、 PBVR_SUPPORT_3DSを1にし、FBXSDK、 Assimpライブラリのinclude、libディレクトリのフルパスを入力する。  またOpenXRを利用してHMDに可視化結果を表示させる場合はDESKTOP_SCREEN_MODE = 0, OPENXR_SCREEN_MODE = 1にする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_9.png "workload")

1. プロジェクトを右クリックし、「qmakeの実行」をクリックする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_10.png "workload")
    
1. qmake完了後、プロジェクトを右クリックし、「ビルド」をクリックする。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_11.png "workload")
    
1. ビルド完了後、画面左下の再生マークまたはCtrl+RでQTPBVRの実行ができることを確認する。
    ![Local Image](img/Build%20for%20Windows/Build%20for%20Windows_12.png "workload")
    
## KVSMLコンバータのビルド
### 依存ライブラリのインストール

本稿ではKVS及びVTKは事前にインストールされているものとする。<br>
インストール方法は各ライブラリリポジトリを参考にする。

-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2以降](https://gitlab.kitware.com/vtk/vtk)

特に動的ライブラリを生成した場合、パスを通すか今後のビルド時に動的ライブラリをバイナリと同一のディレクトリにコピーする。

### 設定ファイルの変更

CS-IS-PBVR/kvsml_converter/Makefile.vs.defを編集する。<br>
特に以下変数を編集する。

-   `KVS_INCLUDE_PATH` または `KVS_INCLUDE_OPTION` KVSのインストール先includeディレクトリ
-   `KVS_LIBRARY_PATH` または `KVS_LIBRARY_OPTION` KVSのインストール先libディレクトリ
-   `VTK_INCLUDE_PATH` または `VTK_INCLUDE_OPTION` VTKのインストール先includeディレクトリ<br>
インクルードが例えば `vtk-9.2/vtkSmartPointer.h` ではなく `vtkSmartPointer.h` となるよう指定する
-   `VTK_LIBRARY_PATH` または  `VTK_LIBRARY_PATH` VTKのインストール先libディレクトリ
-   `CVT_ENABLE_MPI` MPI を有効化

### ビルド

CS-IS-PBVR/kvsml_converterで `nmake /A` を実行する。

### インストール

ビルド成功後、 `nmake install` を実行する。

### 関数マニュアルのビルド

もしDoxygenをインストールしている場合、 `doxygen` コマンドなどによりHTML形式とLatex形式のマニュアルを生成することができる。

