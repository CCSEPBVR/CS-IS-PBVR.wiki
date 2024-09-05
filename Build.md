# ビルド
フィルタプログラムおよびサーバプログラムはC++で実装されており、コンフィグファイルで設定することで逐次処理版、スレッド並列処理用のOpenMP版、および、超並列処理用のMPI + OpenMP版を切り替えてビルドできる。クライアントプログラムはC++、QtとOpenGLによって実装されている。

## フィルタ・サーバプログラムのビルド
フィルタおよびサーバプログラムは任意のディレクトリに展開されたソースコードパッケージの中でPBVR/ディレクトリ配下のpbvr.conf、Makefileによりコンパイルされる。pbvr.confファイルによりmakeを設定し、フィルタ、サーバプログラムをコンパイルする。PBVR/ディレクトリの構成は以下の通りである。

```
PBVR
├── KMATH/          -並列乱数生成ライブラリKMATH 
├── KVS/            -KVS（サーバプログラム用）※2 
├── glui/           -GUI用ウィジェットライブラリ
├── Client/         -OpenGL版のクライアントプログラム
├── FunctionParser/ -関数エディタライブラリ
├── Common/         -プロトコル、通信、共通のライブラリ
├── Filter/         -フィルタプログラム
├── Server/         -サーバプログラム 
├── arch/           -各コンパイルの設定ファイル 
├── pbvr.conf ※1    -make設定ファイル
└── Makefile ※1     -PBVR/配下のソースコードをコンパイルする
```

※1. Windows環境では、Makefileとpbvr.confの代わりにVisual Studio用のソリューションファイルpbvr.slnを用いる。

※2. このKVSはクライアントプログラムでは使用されない、このKVSはサーバ上の並列可視化処理に特化した独自のバージョンである。

pbvr.confにおいて変数の入力値を変更することで、インストールする機能を指定する。pbvr.confの変数の一覧を以下に示す。

| 変数                | 入力値      | 説明                              |
|---------------------|-------------|-----------------------------------|
| PBVR_MACHINE        | 文字列      | arch/配下のコンパイル設定ファイル   |
| PBVR_MAKE_CLIENT    | 0 or 1      | OpenGL版クライアントのサポートの有無|
| PBVR_MAKE_FILTER    | 0 or 1      | フィルタのサポートの有無            |
| PBVR_MAKE_SERVER    | 0 or 1      | サーバのサポートの有無              |
| PBVR_SUPPORT_KMATH  | 0 or 1      | KMATHサポートの有無（サーバのみ）※1   |
| PBVR_SUPPORT_VTK    | 0 or 1      | VTKサポートの有無（フィルタのみ）   |

※1. Mac版、Windows版サーバでは並列乱数生成ライブラリKMATHを使用できないため、逐次乱数生成ライブラリTinyMTを用いる。

変数PBVR_MACHINEではコンパイル環境に応じてarch/ディレクトリに配下に格納されているMakefileの設定ファイルを指定する。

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

### Linux/Mac
以下にLinux、Mac上でビルドする手順を示す。

1. PBVR/ディレクトリ配下のpbvr.confを、各環境で使用する機能に合わせて編集する。gccコンパイラを使用してOpenMPにより並列化されたフィルタ、サーバプログラムをビルドする例を示す。

    ```
    PBVR_MACHINE=Makefile_machine_gcc_omp 
    PBVR_MAKE_CLIENT=0 
    PBVR_MAKE_FILTER=1 
    PBVR_MAKE_SERVER=1 
    PBVR_SUPPORT_KMATH=0 
    ```

    Qt版クライアントを利用する場合、PBVR_MAKE_CLIENTを= 0と記述してOpenGL版クライアントのサポートを無効化する。

1. PBVR/配下で下記のようにビルドを行う。

    ```
    $make -j 16
    ```

    PBVR配下で下記のように実行モジュールが作成される。
    
    フィルタ:Filter/pbvr_filter
    
    サーバ:Server/pbvr_server

1. 生成されたロードモジュールをパスの通った適当なディレクトリにコピーする。

### Windows
以下にWindows上でビルドする手順を示す。
1.	glut(64bit)のインストール
    1. [Webサイト](https://user.xmission.com/~nate/glut.html)よりglut-3.7.6-bin_x64.zip(64bit)をダウンロードする。
    1. 解凍し上記のWebサイトのインストール手順を参考に適切な場所に配置する。
        * glut.h
        * glut32.lib
        * glut32.dll
        尚、pbvr.sln(後述)の設定では、上記ファイルは以下のディレクトリに配置される設定となっている。
    
        ```
        C:¥pbvr¥glut-3.7.6¥include¥GL¥glut.h
        C:¥pbvr¥glut-3.7.6¥lib¥glut32.lib
        ```
    
        また、glutのdllファイルであるglut32.dllはクライアントの実行モジュール(pbvr_client.exe)と同じディレクトリに配置される必要がある。(後述)

2. MSVC環境のある端末上で、PBVR環境を展開する。
3. 展開したディレクトリ配下のpbvr.slnを実行し、MSVCを起動する。
4. 各環境で使用する機能を選択するため、MSVCのソリューションエクスプローラーから”ソリューションのプロパティ”を選択する。そして”構成プロパティ”で各プロジェクトのサポートの有無を選択する。Qt版クライアントを利用する場合、Clientのチェックボックスを外してOpenGL版クライアントのサポートを無効化する。

<p align="center">
<img src="./build/build_1.png" alt="workload" style="width:80%;">
</p>

5. OpenMPにより並列化されたプログラムを生成する場合は、下記プロジェクトファイルのOpenMPのサポートを有効化する。
    * Client
    * Common
    * Filter
    * FunctionParser
    * glui
    * KVS_Core
    * KVS_SupportGLUT
    * Server

    下図はServerプロジェクトファイルのOpenMPサポートを有効化する例を示す。

<p align="center">
<img src="./build/build_2.png" alt="workload" style="width:80%;">
</p>

6. ビルドのためにpbvr.slnの構成(下図参照)をRelease x64に変更する。

<p align="center">
<img src="./build/build_3.png" alt="workload" style="width:80%;">
</p>

7. MSVC メニューの[ビルド] ⇒[ソリューションのビルド]を実行する。\x64\Release配下にpbvr_filter.exe（フィルタ）、pbvr_server.exe（サーバ）、pbvr_client.exe（クライアント）それぞれの実行モジュールが作成される。

### VTK用のフィルタビルド
VTK用フィルタのビルドにはVTK6.0以上が必要である。VTKライブラリのインストールについては[VTKウェブサイト](http://www.vtk.org/)を参照すること。また、インストールにあたってはCMake-guiにおいて以下の設定を行うこと。

1. BUILD_SHARED_LIBSオプションをオンにする。
1. CMAKE_BUILD_TYPEオプションほ”Release”にする。
1. CMAKE_INSTALL_PREFIXをVTKをインストールする場所に設定する。
VTK用フィルタに必要な設定を以下に示す。

#### Linux/Mac
以下のように環境変数を設定する。

```
% export VTK_VERSION=n.n 
% export VTK_LIB_PATH=/usr/local/lib 
% export VTK_INCLUDE_PATH=/usr/local/include/vtk-n.n 
```

ここで、n.nには使用するVTKのバージョンを入力し、パスはVTKライブラリのインストール環境に合わせて書き換えること。

#### Windows
[コントロールパネル]->[システム]->[詳細設定]->[環境変数]に移動し、以下の環境変数を指定する。

| 変数              | 値                                  |
|-------------------|-------------------------------------|
| VTK_VERSION       | n.n                                 |
| VTK_LIB_PATH      | d:\environments\VTK\lib             |
| VTK_INCLUDE_PATH  | d:\environments\VTK\include\vtk-n.n |

ここで、n.nには使用するVTKのバージョンを入力し、パスはVTKライブラリのインストール環境に合わせて書き換えること。

## KVSMLコンバータのビルド
未整備

## クライアントプログラムのビルド
クライアントプログラムは可視化ライブラリ[KVS](https://github.com/naohisas/KVS)と統合開発環境Qt Creatorを利用してビルドされる。

### KVSの設定とビルド
本クライアントプログラムは、オリジナルのKVSではなく改良した[独自バージョンのKVS](https://github.com/TO0603/KVS)を利用してビルドされる。

KVSは描画基盤ソフトウェアとしてOpenGLを利用する。可視化結果ほウィンドウに表示するためにGLUT必要となる。また、OpenGLの拡張機能利用の環境依存性を減らすためにGLEWをインストールする必要がある。

#### Linux環境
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
KVS_ENABLE_GLEW       = 0
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 1
KVS_SUPPORT_GLFW      = 0
KVS_SUPPORT_FFMPEG    = 0
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 1
KVS_SUPPORT_PYTHON    = 0
KVS_SUPPORT_MPI       = 0
KVS_SUPPORT_EGL       = 0
KVS_SUPPORT_OSMESA    = 0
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
ターミナルから以下のコマンドを実行する。

```
git clone git@github.com:CCSEPBVR/CS-IS-PBVR.git
cd CS-IS-PBVR
git checkout release/v3.0.0 
```
クローン後、CS-IS-PBVR/QTPBVR¥QTPBVR.proをQtCreatorで開く。開いた際に「有効な設定が見つかりません」と表示された場合は、「OK」ボタンをクリックする。プロジェクトの設定画面で「Desktop Qt 6.2.4 GCC 64bit」のキットにチェックを入れ、「Configure Project」のボタンをクリックする。

![Local Image](./setup_for_linux/linux2.png "workload")

ビルド設定をReleaseに切り替える。

![Local Image](./setup_for_linux/linux3.png "workload")

下にスクロールし、KVS_DIRが設定されているか確認する。

![Local Image](./setup_for_linux/linux4.png "workload")

編集からqtpbvr.confの設定を確認します。.fbx, .3dsフォーマットを読み込ませる場合は別途FBXSDK、Assimpライブラリをインストールする必要があります。(後述)

![Local Image](./setup_for_linux/linux5.png "workload")

プロジェクトを右クリックし、「qmakeの実行」をクリックする。

![Local Image](./setup_for_linux/linux6.png "workload")

qmake完了後、プロジェクトを右クリックし、「ビルド」をクリックする。

![Local Image](./setup_for_linux/linux7.png "workload")

ビルド完了後、画面左下の再生マークまたはCtrl+RでQTPBVRの実行ができることを確認する。

![Local Image](./setup_for_linux/linux8.png "workload")

#### Windows環境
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
「x64 Native Tools Command Prompt for VS 2022」を起動し任意のインストール先に移動する。移動後QTPBVRをクローンする。

```
git clone git@github.com:CCSEPBVR/CS-IS-PBVR.git
cd CS-IS-PBVR
git checkout release/v3.0.0
```

クローン後、CS-IS-PBVR¥QTPBVR¥QTPBVR.proをQtCreatorで開く。開いた際に「有効な設定が見つかりません」と表示された場合は、「OK」ボタンをクリックする。プロジェクトの設定画面で「Desktop Qt 6.2.4 MSVC2019 64bit」のキットにチェックを入れ、「Configure Project」のボタンをクリックする。

![Local Image](./setup_for_windows/windows5.png "workload")

ビルド設定をReleaseに切り替える。

![Local Image](./setup_for_windows/windows6.png "workload")

下にスクロールし、KVS_DIRが設定されているか確認する。

![Local Image](./setup_for_windows/windows7.png "workload")

編集からqtpbvr.confの設定を確認します。.fbx, .3dsフォーマットを読み込ませる場合は別途FBXSDK、Assimpライブラリをインストールする必要があります。(後述)

![Local Image](./setup_for_windows/windows9.png "workload")

プロジェクトを右クリックし、「qmakeの実行」をクリックする。

![Local Image](./setup_for_windows/windows10.png "workload")

qmake完了後、プロジェクトを右クリックし、「ビルド」をクリックする。

![Local Image](./setup_for_windows/windows11.png "workload")

ビルド完了後、画面左下の再生マークまたはCtrl+RでQTPBVRの実行ができることを確認する。

![Local Image](./setup_for_windows/windows12.png "workload")


#### Mac環境
* KVSライブラリのインストール
ターミナルから以下のコマンドを実行し、QTPBVR用KVSライブラリをクローンする。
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
KVS_ENABLE_GLEW       = 0
KVS_ENABLE_OPENMP     = 0
KVS_ENABLE_DEPRECATED = 0

KVS_SUPPORT_CUDA      = 0
KVS_SUPPORT_GLUT      = 1
KVS_SUPPORT_GLFW      = 0
KVS_SUPPORT_FFMPEG    = 0
KVS_SUPPORT_OPENCV    = 0
KVS_SUPPORT_QT        = 1
KVS_SUPPORT_PYTHON    = 0
KVS_SUPPORT_MPI       = 0
KVS_SUPPORT_EGL       = 0
KVS_SUPPORT_OSMESA    = 0
```

編集後の、「~/.zshrc」に以下のコマンドを追記する。

```
export KVS_DIR=<BASE_DIR>/KVS/install
```

追記後、以下のコマンドを実行しインストールを行う。

```
source ~/.zshrc
make -j 16
~~ビルドが完了するのを待つ~~
make install
```

クローン後、CS-IS-PBVR/QTPBVR/QTPBVR.proをQtCreatorで開く、開いた際に「有効な設定が見つかりません」と表示された場合は、「OK」ボタンをクリックする。
プロジェクトの設定画面で「Qt 6.2.4 for macOS」のキットにチェックを入れ「Configure Project」ボタンをクリックする。

![Local Image](./setup_for_mac/mac2.png "workload")

ビルド設定をReleaseに切り替える。

![Local Image](./setup_for_mac/mac3.png "workload")

下にスクロールし環境変数KVS_DIRが設定されていることを確認する。もし設定されていない場合は手動で設定を行う。

![Local Image](./setup_for_mac/mac4.png "workload")

編集からqtpbvr.confの設定を確認する。.fbx, .3dsフォーマットを読み込ませる場合は別途FBXSDK、 Assimpライブラリをインストールする必要がある。(後述)

![Local Image](./setup_for_mac/mac5.png "workload")

プロジェクトを右クリックし「qmakeの実行」をクリックする。

![Local Image](./setup_for_mac/mac6.png "workload")

qmake完了後、プロジェクトを右クリックし「ビルド」をクリックする。

![Local Image](./setup_for_mac/mac7.png "workload")

ビルド完了後、画面左下の再生マークまたはCommand+RでQTPBVRの実行ができることを確認する。

![Local Image](./setup_for_mac/mac8.png "workload")
