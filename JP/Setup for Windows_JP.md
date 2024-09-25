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

![Local Image](img/Setup%20for%20Windows/Setup%20for%20Windows_1.png "workload")
![Local Image](img/Setup%20for%20Windows/Setup%20for%20Windows_2.png "workload")
![Local Image](img/Setup%20for%20Windows/Setup%20for%20Windows_3.png "workload")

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

![Local Image](img/Setup%20for%20Windows/Setup%20for%20Windows_4.png "workload")

コンポーネント選択後、使用許諾契約の許可やショートカット登録の設定を進めてインストールを開始する。  
インストールが完了したら、以下のユーザ環境変数を設定する。

|変数|値|
|:--|:--|
|Path|C:¥Qt¥6.2.4¥msvc2019_64¥bin
