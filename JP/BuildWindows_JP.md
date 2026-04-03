# PBVRビルドガイド(Windows)
* コマンドプロントはx64 Native Tools Command Prompt for VS 2022を使用すること
# Visual Studio 2022のインストール(必須)
1. [ダウンロード](https://visualstudio.microsoft.com/ja/vs/community/)

1. ワークロードからC++によるデスクトップ開発を選択する
    <p align="center">
        <img src="img/BuildWindows/01.png" width="80%">
    </p>
1. 個別のコンポーネントから以下を選択する
    - Windows 11 SDK
    - 最新のv143ビルドツール用C++ ATL(x86およびx64)
    - Windows用C++ CMakeツール
    <p align="center">
        <img src="img/BuildWindows/02.png" width="80%">
    </p>
    <p align="center">
        <img src="img/BuildWindows/03.png" width="80%">
    </p>    

# Qt 6.2.4のインストール
1. [ダウンロード](https://www.qt.io/ja-jp/download-open-source)

1. Archiveのチェックを有効にする
    <p align="center">
        <img src="img/BuildWindows/04.png" width="80%">
    </p>

1. コンポーネントを選択する
    - Qt
        - Qt 6.2.4
            - MSVC 2019 64-bit
            - Qt Debug Information Files
            - Additional Libraries
                - Qt WebSockets
        - Build Tools
            - CMake X.X.X
            - Ninja X.X.X
    - Qt Creator
        - Qt Creator X.X.X
        - CDB Debugger Support
        - Debug Symbols
        - Plugin Development

    <p align="center">
        <img src="img/BuildWindows/05.png" width="80%">
    </p>

1. インストール
1. 環境変数を追加
    | 変数名 | 値 |
    |--------|-----|
    | Path   | C:\Qt\6.2.4\msvc2019_64\bin |

1. Qt Creatorの設定
    1. Qt Creatorを開く
    1. 編集(E)->Preferences
        <p align="center">
            <img src="img/BuildWindows/16.png" width="80%">
        </p>
    1. キットを選択
    1. Desktop Qt 6.2.4 MSVC2019を選択
    1. 使用しているコンパイラがMSVC2022のものが選択されていることを確認する
        <p align="center">
            <img src="img/BuildWindows/17.png" width="80%">
        </p>

# PBVRソースコードのクローン
```
git clone git@github.com:CCSEPBVR/CS-IS-PBVR.git
```

# PBVR依存ライブラリのインストール
## ASSIMP(任意)
1. [ダウンロード](https://github.com/assimp/assimp/releases/tag/v5.0.0)
1. ビルド
    ```
    cd assimp-5.0.0
    cmake -G "Visual Studio 17 2022"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Release;Platoform="x64"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Debug;Platoform="x64"
    ```
1. 環境変数を追加
    | 変数名 | 値 |
    |--------|-----|
    | KVS_ASSIMP_DIR | \Path\To\assimp-5.0.0 |
    | Path | \Path\To\assimp-5.0.0\bin\Release |
    | Path | \Path\To\assimp-5.0.0\bin\Debug |

## KVS(必須)
1. KVS依存ライブラリのインストール
    1. GLUT(クライアント側のみ必須)
        - [ダウンロード](https://www.transmissionzero.co.uk/software/freeglut-devel/)
    1. GLEW(クライアント側のみ必須)
        - [ダウンロード](https://glew.sourceforge.net)
    
    1. 以下のように配置する(x64の.dll, .libを使用すること)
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
    1. OpenXRの利用(クライアント側のみ任意)
        - クライアントでOpenXRを利用してHMDに可視化画面を表示したい場合のみ
        1. SteamVR
            1. [ダウンロード](https://store.steampowered.com/app/250820/SteamVR/)
            1. SteamVRを起動しメニューから設定を選択
                <p align="left">
                    <img src="img/BuildWindows/06.png" width="20%">
                </p>
            1. OpenXRからSTEAMVRをOPENXRランタイムとして設定に変更する
                <p align="left">
                    <img src="img/BuildWindows/07.png" width="50%">
                </p>
            1. 現在のOpenXRランタイムがSteamVRになっていることを確認する
                <p align="left">
                    <img src="img/BuildWindows/08.png" width="50%">
                </p>

        1. imgui
            1. クローン
                ```
                git clone https://github.com/ocornut/imgui.git
                cd imgui
                git checkout v1.91.0
                ```
            1. インストール
                ```
                mkdir include
                cd include
                mkdir imgui
                cd imgui
                xcopy "..\..\*.h" .
                xcopy "..\..\*.cpp" .
                xcopy "..\..\backends\imgui_impl_opengl3*" .
                ```
                以下のようなディレクトリ構成になっていれば問題ありません
                ```
                <BASE_DIR>
                └─lib
                  └─imgui
                    ├─.github
                    ├─backends
                    ├─docs
                    ├─examples
                    ├─include
                    │  └─imgui
                    │    ├─imconfig.h
                    │    ├─imgui.cpp
                    │    ├─imgui.h
                    │    ├─imgui_demo.cpp
                    │    ├─imgui_draw.cpp
                    │    ├─imgui_impl_opengl3.cpp
                    │    ├─imgui_impl_opengl3.h
                    │    ├─imgui_impl_opengl3_loader.h
                    │    ├─imgui_internal.h
                    │    ├─imgui_tables.cpp
                    │    ├─imgui_widgets.cpp
                    │    ├─imstb_rectpack.h
                    │    ├─imstb_textedit.h
                    │    └─imstb_truetype.h
                    └─misc
                ```
            1. 環境変数を追加
                | 変数名 | 値 |
                |--------|-----|
                | KVS_IMGUI_DIR   | Path\To\imgui |
        
        1. OpenXR-SDK
            1. クローン
                ```
                git clone https://github.com/KhronosGroup/OpenXR-SDK.git
                cd OpenXR-SDK
                git checkout release-1.0.34
                ```
            1. ビルド
                ```
                mkdir build
                cd build
                cmake .. -G "Visual Studio 17 2022" -A x64 -D DYNAMIC_LOADER=ON
                MSBuild OPENXR.sln /t:clean;rebuild /p:Configuration=Release;Platoform="x64"
                MSBuild OPENXR.sln /t:clean;rebuild /p:Configuration=Debug;Platoform="x64"
                cd ..
                mkdir bin
                mkdir lib
                xcopy  "build\src\loader\Release\openxr_loader.dll" bin
                xcopy  "build\src\loader\Release\openxr_loader.lib" lib
                ```
            1. 環境変数を追加
                | 変数名 | 値 |
                |--------|-----|
                | KVS_OPENXR_DIR | Path\To\OpenXR-SDK |            

1. 環境変数を追加
    | 変数名 | 値 |
    |--------|-----|
    | KVS_GLUT_DIR | \Path\To\OpenGL |
    | KVS_GLEW_DIR | \Path\To\OpenGL |
    | KVS_DIR | \Path\To\CS-IS-PBVR\KVS\install |
    | Path | %KVS_DIR%\bin |
    | Path | \Path\To\OpenGL\bin |

1. CS-IS-PBVR/KVS/kvs.confの編集(例)
    - OpenXRを利用する場合はKVS_SUPPORT_OPENXRを1にしてください
        ```
        KVS_ENABLE_OPENGL                = 1
        KVS_ENABLE_GLU                   = 1
        KVS_ENABLE_GLEW                  = 1
        KVS_ENABLE_OPENMP                = 0
        KVS_ENABLE_DEPRECATED            = 0
        KVS_SUPPORT_CUDA                 = 0
        KVS_SUPPORT_GLUT                 = 1
        KVS_SUPPORT_GLFW                 = 0
        KVS_SUPPORT_FFMPEG               = 0
        KVS_SUPPORT_OPENCV               = 0
        KVS_SUPPORT_QT                   = 1
        KVS_SUPPORT_OPENXR               = 1
        KVS_SUPPORT_PYTHON               = 0
        KVS_SUPPORT_MPI                  = 0
        KVS_SUPPORT_EGL                  = 0
        KVS_SUPPORT_OSMESA               = 0
        KVS_SUPPORT_EXTENDED_FILE_FORMAT = 0
        ```
1. ビルド
    ```
    cd CS-IS-PBVR/KVS
    nmake
    nmake install
    ```

## uWebSockets(必須)
1. uWebSocketsの依存ライブラリのインストール
    ```
    git clone https://github.com/microsoft/vcpkg.git
    cd vcpkg
    bootstrap-vcpkg.bat
    vcpkg.exe install uwebsockets:x64-windows-static
    vcpkg.exe install zlib:x64-windows-static
    ```

1. 環境変数を追加
    | 変数名 | 値 |
    |--------|-----|
    | VCPKG_ROOT | \Path\To\vcpkg |

## VTK(任意)
CMake-guiで設定を行いVisual Studioでビルドを行った。ここではVersion9.3.1のVTKをインストールする場合の手順を説明する。
1. `Where is the source code`に`/Path/To/VTK-9.3.1`と設定する
2. `Where to the build the binaries`に`/Path/To/VTK-9.3.1/build`と設定する
3. 以下の項目を設定する
   - BUILD_SHARED_LIBS：ON
   - CMAKE_BUILD_TYPE：Release
   - CMAKE_INSTALL_PREFIX：/Path/To/VTK-9.3.1/install
4. 「Configure」ボタンを押す
5. 「Generate」ボタンを押す
6. 「Open Project」ボタンを押すとVisual Studioが開く
7. プロジェクト「ALL_BUILD」を右クリックし「ビルド」を選択するとビルドが開始する
8. プロジェクト「INSTALL」を右クリックし「ビルド」を選択するとインストールが開始する
9. 環境変数を追加
   | 変数名             | 値                                         |
   |-------------------|--------------------------------------------|
   | VTK_VERSION       | 9.3                                        |
   | VTK_LIB_PATH      | /Path/To/VTK-9.3.1/install/lib             |
   | VTK_INCLUDE_PATH  | /Path/To/VTK-9.3.1/install/include/vtk-9.3 |
   | PATH              | /Path/To/VTK-9.3.1/install/bin             |
   
ビルドが失敗した場合、プロジェクト「CommonCore」の「Header Files」にある「vtkSMPToolslmpl.txx」の130~132行目をコメントアウトもしくは削除する。
```
130: //--------------------------------------------------------------------------------
131: template <>
132: bool vtkSMPToolsImpl<BackendType::STDThread>::IsParallelScope();
```

# クライアントのビルド
- Qt Creatorでのビルド
    1. CS-IS-PBVR/Client/pbvr_client.proをQt Creatorで開く
    1. ビルド設定をreleaseに変更する
        <p align="center">
            <img src="img/BuildWindows/09.png" width="80%">
        </p>
    1. 環境変数が設定されていることを確認する
        <p align="center">
            <img src="img/BuildWindows/10.png" width="80%">
        </p>
    1. qmake
        <p align="center">
            <img src="img/BuildWindows/11.png" width="80%">
        </p>
    1. ビルド
        <p align="center">
            <img src="img/BuildWindows/12.png" width="80%">
        </p>
    1. 実行可能か確認する
        <p align="center">
            <img src="img/BuildWindows/13.png" width="80%">
        </p>
    
    - OpenXRでのビルド
        1. CS-IS-PBVR\Client\SETTINGS.priを以下のように編集する(136行目)
            ```
            DEFINES += OPENXR_SCREEN # オプション
            ```
        1. qmake
        1. ビルド
        1. 実行
    
# サーバのビルド
1. CS-IS-PBVR/Server/pbvr_server.slnをVisual Studio 2022で開く

2. Releaseに変更する
    <p align="center">
        <img src="img/BuildWindows/14.png" width="80%">
    </p>

3. OpenMPを有効にする(推奨)
    1. FunctionParser, pbvr_server, VizModuleを右クリックしてプロパティを開く
    <p align="center">
        <img src="img/BuildWindows/18.png" width="80%">
    </p>
    2. C/C++ -> 言語からOpenMPのサポートを はい(/openmp)にする
    <p align="center">
        <img src="img/BuildWindows/19.png" width="80%">
    </p>

4. データ形式拡張なしのサーバをビルドする場合はプロジェクト「pbvr_server」を右クリックして「ビルド」を選択する。データ形式拡張ありのサーバをビルドする場合はプロジェクト「pbvr_server_vtk」を右クリックして「ビルド」を選択する。

5. Ctrl + F5で実行可能であることを確認する。下図の太文字になっているプロジェクトが実行される。実行するプロジェクトを変更したい場合はソリューションを右クリックし、「スタートアッププロジェクトの構成」を選択し、下図ダイアログの「シングルスタートアッププロジェクト」を変更する。

<img src="img/BuildWindows/20.png" width="45%">
<img src="img/BuildWindows/21.png" width="45%">