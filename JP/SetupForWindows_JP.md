# Windowsでの環境構築
## Visual Studioのインストール
Windows環境でCS/IS-PBVRをビルドする場合、Visual Studio 2022を利用する。
インストールしていない場合は、Microsoftの[Webサイト](https://visualstudio.microsoft.com/ja/vs/community/)からダウンロードし、Visual Studio Installerを起動する。
次にVisual Studio 2022のインストールを選択し、以下のコンポーネントにチェックを入れる。

* 「ワークロード」から「C++によるデスクトップ開発」を選択する。
* 「個別のコンポーネント」から以下を選択する。
    * Windows 11 SDK
    * 最新のv143ビルドツール用 C++ ATL (x86 および x64)
    * Windows用 C++ CMakeツール

![Local Image](img/SetupForWindows/SetupForWindows_1.png "workload")
![Local Image](img/SetupForWindows/SetupForWindows_2.png "workload")
![Local Image](img/SetupForWindows/SetupForWindows_3.png "workload")

コンポーネント選択後、右下の「インストール」ボタンをクリックしてインストールを開始する。
インストールが完了したら「x64 Native Tools Prompt for VS 2022」が起動できることを確認する。

## FBXSDKのインストール(任意)
クライアントプログラムで.fbx形式のファイルを可視化したい場合はFBXSDKライブラリをインストールする必要がある。以下に手順を示す。
- [公式サイト](https://aps.autodesk.com/developer/overview/fbx-sdk)からDownload SDK for Windowsを選択しfbx2XXXXX_fbxsdk_vs2022_win.exeをダウンロードする。
- fbx2XXXXX_fbxsdk_vs2022_win.exeを実行しインストーラーに従いインストールを完了する。

## Assimpのインストール(任意)
クライアントプログラムで.3ds形式のファイルを可視化したい場合はAssimpライブラリをインストールする必要がある。以下に手順を示す。
- [公式サイト](https://github.com/assimp/assimp/releases/tag/v5.0.0)からソースコードをダウンロードし展開する。
- 「x64 Native Tools Command Prompt for VS 2022」でassimp-5.0.0¥に移動し以下のコマンドを実行する。
    ```
    cmake .. -G "Visual Studio 17 2022"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Release;Platoform="x64"
    MSBuild Assimp.sln /t:clean;rebuild /p:Configuration=Debug;Platoform="x64"
    ```

- ビルド完了後assimp-5.0.0¥lib¥(Release/Debug)に(assimp-vc143-mt.lib/assimp-vc143-mtd.lib)が生成されていることを確認し、以下の環境変数を設定する。

    |変数|値|
    |:--|:--|
    |Path|&lt;BASE_DIR&gt;¥assimp-5.0.0¥bin¥Release|
    |Path|&lt;BASE_DIR&gt;¥assimp-5.0.0¥bin¥Debug|

## OpenXRの利用(任意)
クライアントプログラムでOpenXRを利用してHMDに可視化画面を表示したい場合はSteamVR、imguiライブラリ、OpenXR-SDKをインストールする必要がある。以下に手順を示す。

### SteamVRのインストール
OpenXRを利用したPBVRの動作にはSteamが提供するSteamVRのOpenXRランタイムを使用する。SteamVRのインストール方法については、Steamの[公式サイト](https://store.steampowered.com/app/250820/SteamVR/)を参照すること。  
使用するHMDについては、それぞれに対応したセットアップ手順を実行しておく。
以下にSteamVRのOpenXRランタイム設定方法を説明する。
1. SteamVRを起動し、上部のアイコンからメニューを開き「設定」を選択する。
<p align="center">
<img src="img/SetupForWindows/SetupForWindows_4.png" alt="workload" width=50%>
</p>

1. SteamVR設定のOpenXRを選択し「現在のOpenXRランタイム」が「SteamVR」に設定されていない場合は、「STEAMVRをOPENXRランタイムとして設定」ボタンを選択する。ユーザアカウント制御の画面が表示された場合は許可する。
<p align="center">
<img src="img/SetupForWindows/SetupForWindows_5.png" alt="workload" width=50%>
</p>

1. 「SteamVR」に設定されていることを確認する。
<p align="center">
<img src="img/SetupForWindows/SetupForWindows_6.png" alt="workload" width=50%>
</p>

### imguiのインストール
- [公式サイト](https://github.com/ocornut/imgui)からソースコードをクローンする。
- 「x64 Native Tools Command Prompt for VS 2022」でimgui¥に移動し以下のコマンドを実行する。
    ```
    cd imgui
    git checkout v1.91.0
    mkdir include
    cd include
    mkdir imgui
    cd imgui
    xcopy "..\..\*.h" .
    xcopy "..\..\*.cpp" .
    xcopy "..\..\backends\imgui_impl_opengl3*" .
    ```

- 以下のディレクトリ構造になっていることを確認する。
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
    
- 環境変数の設定
    | 変数           | 値                         |
    |----------------|----------------------------|
    | KVS_IMGUI_DIR  | `<BASE_DIR>¥lib¥imgui`     |
    
### OpenXR-SDKのインストール
- [公式サイト](https://github.com/KhronosGroup/OpenXR-SDK)からソースコードをクローンする。
- 「x64 Native Tools Command Prompt for VS 2022」でOpenXR-SDK¥に移動し以下のコマンドを実行する。
    ```
    git checkout release-1.0.34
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
    
- 環境変数の設定
    | 変数           | 値                         |
    |----------------|----------------------------|
    | KVS_OPENXR_DIR | `<BASE_DIR>¥lib¥OpenXR-SDK`    |

## Qt & QtCreatorのインストール
Qtの[公式Webサイト](https://www.qt.io/ja-jp/download-open-source)からQtのオープンソース版のインストーラをダウンロードして実行する。
Qtインストールするディレクトリほ選択し、カスタムインストールにチェックを入れ、コンポーネント選択画面で以下のコンポーネントにチェックを入れる。

* Qt 6.2.4 > MSVC 2019 64-bit
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator CDB Debugger Support
* Developer and Designer Tools > Debugger Tools for Windows
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.10.0

![Local Image](img/SetupForWindows/SetupForWindows_7.png "workload")

コンポーネント選択後、使用許諾契約の許可やショートカット登録の設定を進めてインストールを開始する。  
インストールが完了したら、以下のユーザ環境変数を設定する。

|変数|値|
|:--|:--|
|Path|C:¥Qt¥6.2.4¥msvc2019_64¥bin

## QtCreatorの設定
QtCreatorを開き[編集]->Preferenceを選択する。
![Local Image](img/SetupForWindows/SetupForWindows_8.png "workload")

キットの設定からコンパイラのC, C++がMicrosoft Visual C++ Compiler 17.X.XXXX(amd64)になっていることを確認する。
![Local Image](img/SetupForWindows/SetupForWindows_9.png "workload")

17.X.XXXでない場合はコンボボックスをクリックし17.X.XXXX(amd64)に変更する。
変更後適用ボタンを押す。
![Local Image](img/SetupForWindows/SetupForWindows_10.png "workload")

