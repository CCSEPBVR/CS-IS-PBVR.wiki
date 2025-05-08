# Linux環境でのビルド
CS/IS-PBVRのソースコードはC++で実装されており、コンフィグファイルで設定することで逐次処理版、スレッド並列処理用のOpenMP版、および、超並列処理用のMPI + OpenMP版を切り替えてビルドできる。
クライアントプログラムはC++、QtとOpenGLによって実装されている。

## ソースコードのクローン
gitコマンドを利用して以下のようにクローンを行う。

```
git clone https://github.com/CCSEPBVR/CS-IS-PBVR.git
cd CS-IS-PBVR
git checkout release/vX.X.X
```

## サーバ・フィルタ・KVSMLコンバータのビルド
任意のディレクトリにクローンされたソースコードパッケージの中でCS-IS-PBVR/CS_Server/ディレクトリは以下のpbvr.conf、Makefileによってコンパイルされる。
pbvr.confファイルによりmakeを設定し、フィルタ、サーバプログラムをビルドする。
CS-IS-PBVR/CS_server/ディレクトリの構成は以下の通りである。

```
CS-IS-PBVR
└── CS_server
    ├── main.cpp
    ├── Makefile        - CS_server/配下のソースコードをコンパイルする
    ├── pbvr.conf       - makeの設定ファイル
    ├── pbvr.sln
    ├── pbvr.v12.suo
    ├── Common          - プロトコル、通信、共通ライブラリ
    ├── Filter          - フィルタプログラム
    ├── FunctionParser  - 数式処理ライブラリ
    ├── arch            - 各環境のコンパイラの設定ファイル
    ├── VisModule       - 可視化ライブラリKVS※1とサーバプログラムを統合したもの
    ├── KVSMLConverter  - KVSMLコンバータ
```

※1. このKVSはクライアントプログラムでは使用されない、このKVSはサーバ上の並列可視化処理に特化した独自のバージョンである。

pbvr.confにおいて変数の入力値を変更することで、インストールする機能を指定する。  
pbvr.confの変数一覧を以下に示す。

| 変数                       | 入力値  | 説明                          |
|----------------------------|--------|------------------------------|
| PBVR_MACHINE               | 文字列  | arch/配下のコンパイル設定ファイル |
| PBVR_MAKE_FILTER           | 0 or 1 | フィルタのサポートの有無         |
| PBVR_MAKE_SERVER           | 0 or 1 | サーバのサポートの有無           |
| PBVR_MAKE_KVSML_CONVERTER  | 0 or 1 | KVSMLコンバータのサポートの有無   |
| PBVR_SUPPORT_VTK           | 0 or 1 | VTKサポートの有無（フィルタのみ） |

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

### サーバ・フィルタのビルド
1. CS-IS-PBVR/CS_server/ディレクトリ配下のpbvr.confを、各環境で使用する機能に合わせて編集する。

    gccコンパイラを使用してOpenMPにより並列化されたフィルタ、サーバプログラムをビルドする例を示す。

    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp 
    PBVR_MAKE_FILTER=1
    PBVR_MAKE_SERVER=1
    PBVR_MAKE_KVSML_COMVERTER=0
    PBVR_SUPPORT_VTK=0
    ```

1. CS-IS-PBVR/CS_server配下で下記のコマンドでビルドを行う

    ```
    make -j 16
    ```

    CS-IS-PBVR/CS_server配下で下記のように実行モジュールが作成される。  
    フィルタ:Filter/pbvr_filter  
    サーバ:pbvr_server

### データ形式を拡張したサーバのビルド
サーバプログラムは独自のKVSML形式によるボリュームデータのみ処理できるが、<br>
KVS・VTKライブラリを使用してサーバプログラムの対応データ形式を拡張することもできる。<br>
使用方法については[チュートリアル](Tutorial_JP#データ形式を拡張したサーバを使用した際のクライアントでのファイル指定方法)に記載している。

KVS及びVTKは事前にインストールされているものとする。<br>
インストール方法は各ライブラリリポジトリを参考にする。

-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2以降](https://gitlab.kitware.com/vtk/vtk)

ただしKVSをビルドする際にGCCコンパイラ以外のコンパイラを使用する場合は以下の環境変数を変更する必要がある。
| 環境変数 | GCC(g++)   | Intel(icpc) | Fujitsu(FCCpx) |
| :-----: | :--------: | :---------: | :------------: |
| KVS_CPP | g++        | icpc        | FCCpx          |

また、VTKのインストールにあたってはccmakeにおいて以下の設定を行うこと。
1. BUILD_SHARED_LIBSオプションをオンにする。
2. CMAKE_BUILD_TYPEオプションを”Release”にする。
3. CMAKE_INSTALL_PREFIXをVTKをインストールする場所に設定する。

1.以下の環境変数を設定する。

```
export KVS_DIR=<BASE_DIR>/KVS/install
export VTK_VERSION=n.n 
export VTK_LIB_PATH=/usr/local/lib 
export VTK_INCLUDE_PATH=/usr/local/include/vtk-n.n 
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```

ここで、n.nには使用するVTKのバージョンを入力し、PATHはVTKライブラリのインストール環境に合わせて書き換えること。

2.KVS/kvs.confの`KVS_SUPPORT_EXTENDED_FILE_FORMAT`を1に設定してKVSをビルド・インストールする。<br>
3.CS-IS-PBVR/CS_server配下で下記のコマンドでビルドを行う<br>
```
make -j 16
```

4.CS-IS-PBVR/CS_server配下に下記のように実行モジュールが作成される。<br>
サーバー：pbvr_server

### VTK用のフィルタビルド
VTK用のフィルタのビルドにはVTK6.0以上が必要である。
VTKライブラリのインストールについては[VTKウェブサイト](http://www.vtk.org/)を参照すること。
また、インストールにあたってはccmakeにおいて以下の設定を行うこと。

1. BUILD_SHARED_LIBSオプションをオンにする。
1. CMAKE_BUILD_TYPEオプションを”Release”にする。
1. CMAKE_INSTALL_PREFIXをVTKをインストールする場所に設定する。

VTK用フィルタに必要な設定を以下に示す。

```
export VTK_VERSION=n.n 
export VTK_LIB_PATH=/usr/local/lib 
export VTK_INCLUDE_PATH=/usr/local/include/vtk-n.n 
```

ここで、n.nには使用するVTKのバージョンを入力し、PATHはVTKライブラリのインストール環境に合わせて書き換えること。

### KVSMLコンバータのビルド
KVS及びVTKは事前にインストールされているものとする。<br>
インストール方法は各ライブラリリポジトリを参考にする。

-   [CCSEPBVR/KVS](https://github.com/CCSEPBVR/KVS)
-   [VTK 9.2以降](https://gitlab.kitware.com/vtk/vtk)

ただしKVSをビルドする際にGCCコンパイラ以外のコンパイラを使用する場合は以下の環境変数を変更する必要がある。
KVSMLコンバータをビルドする際にもこの環境変数は使用する。
| 環境変数 | GCC(g++)   | Intel(icpc) | Fujitsu(FCCpx) |
| :-----: | :--------: | :---------: | :------------: |
| KVS_CPP | g++        | icpc        | FCCpx          |

また、VTKのインストールにあたってはccmakeにおいて以下の設定を行うこと。
1. BUILD_SHARED_LIBSオプションをオンにする。
2. CMAKE_BUILD_TYPEオプションを”Release”にする。
3. CMAKE_INSTALL_PREFIXをVTKをインストールする場所に設定する。

1.以下の環境変数を設定する。

```
export KVS_DIR=<BASE_DIR>/KVS/install
export VTK_VERSION=n.n 
export VTK_LIB_PATH=/usr/local/lib 
export VTK_INCLUDE_PATH=/usr/local/include/vtk-n.n 
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```

ここで、n.nには使用するVTKのバージョンを入力し、PATHはVTKライブラリのインストール環境に合わせて書き換えること。

2.CS-IS-PBVR/CS_Server/pbvr.confのPBVR_MAKE_KVSML_COMVERTERを1に設定する。<br>
3.CS-IS-PBVR/CS_server配下で下記のコマンドでビルドを行うとサーバ・フィルタと一緒にビルドされる。<br>
```
make -j 16
```
4.以下の場所に実行モジュールが作成される。<br>
CS-IS-PBVR/CS_server/KVSMLConverter/Example/Release/kvsml-converter

## デーモン・粒子サンプラのビルド
任意のディレクトリにクローンされたソースコードパッケージの中でCS-IS-PBVR/IS_DaemonAndSampler/ディレクトリは以下のpbvr.conf、MakeFileによってコンパイルされる。
pbvr.confファイルによりmakeを設定し、デーモン、粒子サンプラをビルドする。
CS-IS-PBVR/IS_DaemonAndSampler/ディレクトリの構成は以下の通りである。

```
CS-IS-PBVR
└── IS_DaemonAndSampler
    ├── pbvr.conf                           - makeの設定ファイル
    ├── Makefile                            - IS_DaemonAndSampler/配下のソースコードをコンパイルする
    ├── Common                              - プロトコル、通信、共通ライブラリ
    ├── Daemon                              - デーモンプログラム
    ├── Example                             - テストシミュレーションコードのサンプル
    │   ├── C                               - C版
    │   │   ├── Hydrogen_AMR                - 階層構造格子テストプログラム
    │   │   ├── Hydrogen_struct             - 構造格子テストプログラム
    │   │   ├── Hydrogen_unstruct           - 非構造格子テストプログラム
    │   │   ├── Hydrogen_unstruct_prism     - プリズム要素非構造格子テストプログラム
    │   │   ├── Hydrogen_unstruct_pyramid   - ピラミッド要素非構造格子テストプログラム
    │   │   ├── Hydrogen_unstruct_quadhexa  - 六面体二次要素非構造格子テストプログラム
    │   │   ├── Hydrogen_unstruct_quadtetra - 四面体二次要素非構造格子テストプログラム
    │   │   └── Hydrogen_unstruct_tetra     - 四面体要素非構造格子テストプログラム
    │   └── Fortran                         - Fortran版
    │       ├── Hydrogen_AMR                - 構造格子テストプログラム
    │       ├── Hydrogen_struct             - 階層構造格子テストプログラム
    │       └── Hydrogen_unstruct           - 非構造格子テストプログラム
    ├── FunctionParser                      - 数式処理ライブラリ
    ├── InSituLib                           - 粒子生成ライブラリ
    │   ├── AMR                             - 構造格子向け粒子生成ライブラリ
    │   ├── struct                          - 階層構造格子向け粒子生成ライブラリ
    │   └── unstruct                        - 非構造格子向け粒子生成ライブラリ
    ├── KVS                                 - 可視化ライブラリ KVS
    ├── arch                                - 各環境のコンパイラの設定ファイル
    └── shell
```

ビルドに使用するコンパイラはpbvr.confを環境に合わせて編集することで制御される。変数の値として利用できるコンパイル設定ファイルの一覧を以下に示す。

| ファイル名                          | 説明                                                 |
|-------------------------------------|------------------------------------------------------|
| Makefile_machine_gcc                | gcc による逐次版コンパイルの設定                     |
| Makefile_machine_gcc_omp            | gcc による OpenMP 版コンパイルの設定                 |
| Makefile_machine_gcc_mpi_omp        | gcc による MPI+OpenMP 版コンパイルの設定             |
| Makefile_machine_intel              | intel による逐次版コンパイルの設定                   |
| Makefile_machine_intel_omp          | intel による OpenMP 版コンパイルの設定               |
| Makefile_machine_intel_mpi_omp      | intel による MPI+OpenMP 版コンパイルの設定           |
| Makefile_machine_fugaku_clang       | 富岳(ARM)clang モードのコンパイル設定               |
| Makefile_machine_fugaku_trad        | 富岳(ARM)trad モードのコンパイル設定                |
| Makefile_machine_s86_mpi_omp        | 機構 SGI8600(Intel Xeon Gold)向けのコンパイルの設定 |

1. CS-IS-PBVR/IS_DaemonAndSampler/ディレクトリ配下のpbvr.confを、各環境で使用する機能に合わせて編集する

1. CS-IS-PBVR/IS_DaemonAndSampler/ディレクトリ配下で下記のコマンドでビルドを行う
    ```
    make -j 16
    ```
    
    makeによって以下のファイルが生成される。
    
| 名前                    | ライブラリ名               | 説明                                            |
|-------------------------|----------------------------|-------------------------------------------------|
| KVS                     | libkvsCore.a               | KVS ライブラリ。粒子データフォーマットや可視化機能を提供する。|
| Common                  | libpbvrCommon.a            | 通信ライブラリ。ソケット通信用のプロトコルを提供する。|
| Daemon                  | pbvr_daemon                | デーモン                                         |
| FuctionParser           | libpbvrFunc.a              | 数式処理ライブラリ。数式処理の機能を提供する。    |
| InsituLib/struct        | libInSituPBVR.a            | 構造格子向け粒子生成ライブラリ                   |
| InsituLib/unstruct      | libInSituPBVR.a            | 非構造格子向け粒子生成ライブラリ                 |
| InsituLib/AMR           | libInSituPBVR.a            | 階層格子向け粒子生成ライブラリ                   |

## クライアントのビルド
クライアントプログラムは可視化ライブラリ[KVS](https://github.com/naohisas/KVS)と統合開発環境Qt Creatorを利用してビルドする。

## KVSの設定とビルド
本クライアントは、オリジナルのKVSを改良した[独自バージョンのKVS](https://github.com/TO0603/KVS)を利用してビルドする。  
KVSは描画基盤ソフトウェアとしてOpenGLを利用する。
可視化結果をウィンドウに表示するためにGLUTが必要となる。
また、OpenGLの拡張機能利用の環境依存性を減らすためにGLEWをインストールする必要がある。

* GLUTのインストール  
    ターミナルから以下のコマンドを実行してfreeglutをインストールする。
    ```
    sudo apt install freeglut3-dev
    ```
    
* GLEWのインストール  
    ターミナルから以下のコマンドを実行してglewをインストールする。
    ```
    sudo apt install libglew-dev
    ```

    glut、glewのインストール後「~/.bashrc」に以下のコマンドを追記する。
    ```
    export KVS_GLUT_DIR=/usr/
    export KVS_GLEW_DIR=/usr/
    ```

* KVSライブラリのインストール  
    ターミナルから以下のコマンドを実行しQTPBVR用KVSライブラリをクローンする。
    ```
    git clone https://github.com/TO0603/KVS.git
    cd KVS
    git checkout main
    ```
    
    KVS/kvs.confを以下の通りに編集する。    
    ```
    #=============================================================================
    #  KVS enable/support flags
    #  $Id: kvs.conf 1525 2013-04-11 02:58:08Z naohisa.sakamoto@gmail.com $
    #=============================================================================
    KVS_ENABLE_OPENGL                = 1
    KVS_ENABLE_GLU                   = 1
    KVS_ENABLE_GLEW                  = 0
    KVS_ENABLE_OPENMP                = 0
    KVS_ENABLE_DEPRECATED            = 0
    
    KVS_SUPPORT_CUDA                 = 0
    KVS_SUPPORT_GLUT                 = 1
    KVS_SUPPORT_GLFW                 = 0
    KVS_SUPPORT_FFMPEG               = 0
    KVS_SUPPORT_OPENCV               = 0
    KVS_SUPPORT_QT                   = 1
    KVS_SUPPORT_OPENXR               = 0
    KVS_SUPPORT_PYTHON               = 0
    KVS_SUPPORT_MPI                  = 0
    KVS_SUPPORT_EGL                  = 0
    KVS_SUPPORT_OSMESA               = 0
    KVS_SUPPORT_EXTENDED_FILE_FORMAT = 0
    ```
    
    編集後、「~/.bashrc」に以下のコマンドを追記する。    
    ```
    export KVS_DIR=<BASE_DIR>/KVS/install
    ```
    
    追記後、以下のコマンドを実行しインストールを行う。
    ```
    source ~/.bashrc
    make -j 16
    ~~ビルドが完了するのを待つ~~
    make install
    ```
    
* QTPBVRのビルド  

1. CS-IS-PBVR/QTPBVR/ディレクトリ配下のQTPBVR.proをQtCreatorで開く。  
    開いた際に「有効な設定が見つかりません」と表示された場合は、「OK」ボタンをクリックする。
    プロジェクトの設定画面で「Desktop Qt 6.2.4 GCC 64bit」のキットにチェックを入れ、「Configure Project」のボタンをクリックする。
    ![Local Image](img/BuildForLinux/BuildForLinux_1.png "workload")

1. ビルド設定をReleaseに切り替える。
    ![Local Image](img/BuildForLinux/BuildForLinux_2.png "workload")

1. 下にスクロールし、環境変数KVS_DIRが設定されていることを確認する。
    ![Local Image](img/BuildForLinux/BuildForLinux_3.png "workload")
    
1. 編集からqtpbvr.confの設定を確認します。.fbx、 .3dsフォーマットを読み込ませる場合はPBVR_SUPPORT_FBX、 PBVR_SUPPORT_3DSを1にし、FBXSDK、 Assimpライブラリのinclude、libディレクトリのフルパスを入力する。
    ![Local Image](img/BuildForLinux/BuildForLinux_4.png "workload")

1. プロジェクトを右クリックし、「qmakeの実行」をクリックする。
    ![Local Image](img/BuildForLinux/BuildForLinux_5.png "workload")
    
1. qmake完了後、プロジェクトを右クリックし、「ビルド」をクリックする。
    ![Local Image](img/BuildForLinux/BuildForLinux_6.png "workload")
    
1. ビルド完了後、画面左下の再生マークまたはCtrl+RでQTPBVRの実行ができることを確認する。
    ![Local Image](img/BuildForLinux/BuildForLinux_7.png "workload")
