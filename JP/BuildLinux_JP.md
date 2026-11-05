# PBVRビルドガイド(Linux)

# スクリーンリーダーの設定
Linuxでクライアントアプリケーションを実行するとクラッシュすることがあるため、スクリーンリーダーをオフにしてください。
1. System Settingsを開く
1. アクセシビリティを開く
1. Screen Reader を無効にする
<p align="center">
    <img src="img/BuildLinux/08.png" width="80%">
</p>

# コンパイラのインストール(必須)
```
sudo apt install build-essential
```

# Qt 6.11.0のインストール
1. [ダウンロード](https://www.qt.io/ja-jp/download-open-source)


1. コンポーネントを選択する
    - Qt
        - Qt 6.11.0
            - Desktop gcc 64-bit
            - Qt Debug Information Files
            - Additional Libraries
                - Qt WebSockets
    - Qt for Development
        - Build Tools
            - CMake X.X.X
            - Ninja X.X.X
    - Qt Creator
        - Qt Creator X.X.X
        - Debug Symbols
        - Plugin Development

1. インストール
1. ~/.bashrcに追記
    ```
    export PATH=/Path/To/Qt/6.11.0/gcc_64/bin:$PATH
    ```
1. 環境変数の適用
    ```
    source ~/.bashrc
    ```

# PBVRソースコードのクローン
```
git clone git@github.com:CCSEPBVR/CS-IS-PBVR.git
```

# PBVR依存ライブラリのインストール
## ASSIMP(任意)
1. [ダウンロード](https://github.com/assimp/assimp/releases/tag/v5.0.0)
1. ビルド
    ```
    cd assimp-5.0.0/
    cmake -DCMAKE_BUILD_TYPE=Release \
          -DASSIMP_BUILD_ZLIB=ON \
          -DBUILD_SHARED_LIBS=OFF \
          .
    make -j$(nproc)
    ```
1. ~/.bashrcに追記
    ```
    export KVS_ASSIMP_DIR=/Path/To/assimp-5.0.0
    ```
1. 環境変数の適用
    ```
    source ~/.bashrc
    ```

## KVS(必須)
1. KVS依存ライブラリのインストール
    ```
    sudo apt install freeglut3-dev
    sudo apt install libglew-dev
    ```
1. ~/.bashrcに追記
    ```
    export KVS_GLUT_DIR=/usr
    export KVS_GLEW_DIR=/usr
    export KVS_DIR=/Path/To/KVS/install
    export PATH=$KVS_DIR/bin:$PATH
    ```
1. 環境変数の適用
    ```
    source ~/.bashrc
    ```
1. CS-IS-PBVR/KVS/kvs.confの編集
    ```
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
1. ビルド
    ```
    export KVS_CPP=g++  # gccコンパイラの場合(デフォルト)
    export KVS_CPP=icpx # intelコンパイラの場合
    cd CS-IS-PBVR/KVS
    make -j$(nproc)
    make install
    ```

## uWebSockets(必須)
1. uWebSocketsの依存ライブラリのインストール
    ```
    sudo apt install libssl-dev
    sudo apt install zlib1g-dev
    ```
1. クローン
    ```
    git clone https://github.com/uNetworking/uWebSockets.git
    ```
1. ビルド

    Linuxは以下のコマンド

    ```
    cd uWebSockets
    git submodule update --init --recursive
    make -j$(nproc) WITH_OPENSSL=1
    ```

    スパコンは以下のコマンド

    ```
    cd uWebSockets
    git submodule update --init --recursive
    cd uSockets
    make CC=gcc WITH_LTO=0 # gccコンパイラの場合
    make CC=icx WITH_LTO=0 # intelコンパイラの場合
    ```

1. ~/.bashrcに追記
    ```
    export KVS_UWS_DIR=/Path/To/uWebSockets
    ```
1. 環境変数の適用
    ```
    source ~/.bashrc
    ```

## VTK(任意)
1. VTKのソースコードをダウンロードして解凍する[ダウンロードリンク(version 9.3.1)](https://gitlab.kitware.com/vtk/vtk/-/archive/v9.3.1/vtk-v9.3.1.zip?ref_type=tags)
2. ビルド
    ```
    cd /Path/To/VTK-9.3.1
    mkdir build
    cd build
    cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install
    make -j$(nproc)
    make install
    ```
3. ~/.bashrcに追記
    ```
    export VTK_VERSION=9.3 
    export VTK_LIB_PATH=/Path/To/VTK-9.3.1/install/lib 
    export VTK_INCLUDE_PATH=/Path/To/VTK-9.3.1/install/include/vtk-9.3
    export LD_LIBRARY_PATH=/Path/To/VTK-9.3.1/install/lib:$LD_LIBRARY_PATH
    ```
4. 環境変数の適応
    ```
    source ~/.bashrc
    ```

- 富岳の計算ノードでビルドする時にはspackのmesaをロードしておく必要がある

# クライアントのビルド
- Qt Creatorでのビルド
    1. CS-IS-PBVR/Client/pbvr_client.proをQt Creatorで開く
    1. ビルド設定をreleaseに変更する
        <p align="center">
            <img src="img/BuildLinux/03.png" width="80%">
        </p>
    1. 環境変数が設定されていることを確認する
        <p align="center">
            <img src="img/BuildLinux/04.png" width="80%">
        </p>
    1. qmake
        <p align="center">
            <img src="img/BuildLinux/05.png" width="80%">
        </p>
    1. ビルド
        <p align="center">
            <img src="img/BuildLinux/06.png" width="80%">
        </p>
    1. 実行可能か確認する
        <p align="center">
            <img src="img/BuildLinux/07.png" width="80%">
        </p>

- コマンドラインでのビルド
    ```
    cd CS-IS-PBVR/Client
    mkdir -p build-release
    cd build-release
    qmake ../pbvr_client.pro CONFIG+=release+CONFIG+=c++17
    make -j$(nproc)
    ```
    
# サーバのビルド
* pbvr.conf の設定について  
pbvr.conf では、各種変数の入力値を変更することで、インストール時に有効化する機能やコンパイル環境を指定する。本ファイルにより、ビルド対象（フィルタ、サーバ、コンバータなど）および使用するコンパイラ・並列化設定を切り替えることができる。

    | 変数 | 入力値 | 説明 |
    |------|--------|------|
    | PBVR_MACHINE | 文字列 | arch/ 配下のコンパイル設定ファイル |
    | PBVR_MAKE_FILTER | 0 or 1 | フィルタのサポートの有無 |
    | PBVR_MAKE_SERVER | 0 or 1 | サーバのサポートの有無 |
    | PBVR_MAKE_KVSML_CONVERTER | 0 or 1 | KVSMLコンバータのサポートの有無 |
    | PBVR_SUPPORT_VTK | 0 or 1 | VTKサポートの有無（フィルタのみ） |

* スパコンでのビルドに関する注意点

    各スパコンでビルドできることを確認したコンパイラおよびMPIは以下の通り。

    | System         | Compiler          | MPI                     |
    |----------------|-------------------|-------------------------|
    | SGI8600        | intel/2024.2.0    | mpt/2.29                |
    | Odyssey        | gcc-toolset/10    | fjmpi/1.2.42            |
    | Aquarius       | intel/2024.0.0    | impi/2021.11.0          |
    | Miyabi-C       | intel/2023.2.0    | impi/2021.10.0          |
    | Miyabi-G       | gcc/11.4.1        | ompi/4.1.6              |
    | Fugaku(pre)    | compiler/2025.3.2 | mpi/2021.17             |
    | Fugaku(calc)   | gcc@12.2.0        | fujitsu-mpi@head-gcc12  |

* Odysseyおよび富岳でのビルドに関する注意点

    Odysseyおよび富岳の計算ノード（calc）では、ログインノード上で富士通コンパイラと富士通MPIを使用してクロスコンパイルするのではなく、計算ノード上でgccコンパイラと富士通MPIを使用してネイティブコンパイルする必要があります。

* PBVR_MACHINE の設定について  
変数 `PBVR_MACHINE` では、コンパイル環境に応じて `arch/` ディレクトリ配下に格納されている Makefile の設定ファイルを指定する。使用するコンパイラ（gcc / Intel など）や並列化方式（逐次 / OpenMP / MPI+OpenMP）に応じて適切なファイルを選択する。

    | ファイル名 | 説明 |
    |------------|------|
    | Makefile_machine_fujitsu | Fujitsuコンパイラによる逐次版コンパイルの設定 |
    | Makefile_machine_fujitsu_omp | FujitsuコンパイラによるOpenMP版コンパイルの設定 |
    | Makefile_machine_fujitsu_mpi_omp | FujitsuコンパイラによるMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_gcc | gccによる逐次版コンパイルの設定 |
    | Makefile_machine_gcc_omp | gccによるOpenMP版コンパイルの設定 |
    | Makefile_machine_gcc_mpi_omp | gccによるMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_gcc_test | gccによるテスト用コンパイル設定 |
    | Makefile_machine_intel | Intelコンパイラによる逐次版コンパイルの設定 |
    | Makefile_machine_intel_omp | IntelコンパイラによるOpenMP版コンパイルの設定 |
    | Makefile_machine_intel_mpi_omp | IntelコンパイラによるMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_mac_gcc | macOS環境におけるgccによる逐次版コンパイルの設定 |
    | Makefile_machine_mac_gcc_omp | macOS環境におけるgccによるOpenMP版コンパイルの設定 |
    | Makefile_machine_s86 | s86環境での逐次版コンパイルの設定 |
    | Makefile_machine_s86_omp | s86環境でのOpenMP版コンパイルの設定 |
    | Makefile_machine_s86_mpi_omp | s86環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_aquarius_mpi_omp | Aquarius環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_odyssey_mpi_omp | Odyssey環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_miyabi_c_mpi_omp | Miyabi-C環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_miyabi_g_mpi_omp | Miyabi-G環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_fugaku_calc_mpi_omp | 富岳計算ノード環境でのMPI+OpenMP版コンパイルの設定 |
    | Makefile_machine_fugaku_prepost_mpi_omp | 富岳プリポストノード環境でのMPI+OpenMP版コンパイルの設定 |

1. CS-IS-PBVR/Server/pbvr.confの編集(例)
    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp
    PBVR_MAKE_FILTER=0
    PBVR_MAKE_SERVER=1
    PBVR_MAKE_KVSML_COMVERTER=0
    PBVR_SUPPORT_VTK=0
    ```

2. VizModule,FunctionParserのビルド
    ```
    cd CS-IS-PBVR/Server/VizModule
    make clean && make -j$(nproc)
    cd ../FunctionParser
    make clean && make -j$(nproc)
    ```

3. サーバプログラムのビルド
    ```
    cd CS-IS-PBVR/Server
    make clean && make -j$(nproc)
    ```

    データ形式を拡張したサーバをビルドするにはサーバプログラムをビルドする前に以下の2点を行う必要がある。
    1. VTKをインストール(詳細の説明は[こちら](#vtk任意))
    2. `CS-IS-PBVR/KVS/kvs.conf`の`KVS_SUPPORT_EXTENDED_FILE_FORMAT`を1に設定してKVSをビルド・インストールする必要がある。

4. KVSMLコンバータのビルド(※VTKが必要)
   ```
   cd CS-IS-PBVR/Server/KVSMLConverter
   make clean && make -j$(nproc)
   ```

5. フィルタプログラムのビルド
   ```
   cd CS-IS-PBVR/Server/Filter
   make clean && make -j$(nproc)
   ```

6. 実行ファイルの生成場所
   実行ファイルは以下の場所に生成される。
   ```
   CS-IS-PBVR/Server/pbvr_server # サーバプログラム
   CS-IS-PBVR/Server/Filter/pbvr_filter # フィルタプログラム
   CS-IS-PBVR/Server/KVSMLConverter/Example/Release/kvsml-converter # KVSMLコンバータ
   ```

# InSituLibのビルド(CS-IS-PBVR/Server/Exampleビルド時必須)
```
cd CS-IS-PBVR/Server/InSituLib
make clean && make -j$(nproc)
```
