# Linuxでの環境構築
## Spackを使ったインストール(CS-PBVR)
### はじめに
CS-PBVRはパッケージマネージャーSpackに対応している。<br>
Spackにはオリジナルのレポジトリを追加する機能があり、それを利用してCS-PBVRをインストールする。<br>

### 公式のSpackと富士通コンパイラ対応のSpackについて
Spackには公式のSpackと富岳などで使用するための富士通コンパイラに対応したSpackが存在する。<br>
富士通コンパイラに対応したSpackは[理化学研究所](https://github.com/RIKEN-RCCS)が公式のSpackをフォークして開発している。<br>
公式のSpackのgithubのレポジトリは[こちら](https://github.com/spack/spack)<br>
富士通コンパイラに対応したSpackのgithubのレポジトリは[こちら](https://github.com/RIKEN-RCCS/spack)<br>
追加するオリジナルのレポジトリは公式のSpackと富士通コンパイラに対応したSpackで異なる。<br>
公式のSpackに追加するオリジナルのレポジトリは[こちら](https://github.com/CCSEPBVR/spack-pbvr-fujitsu)。<br>
富士通コンパイラに対応したSpackに追加するオリジナルのレポジトリは[こちら](https://github.com/CCSEPBVR/spack-pbvr-fujitsu)。

### インストール方法
公式のSpackでインストールする方法は以下の通り<br>
コンパイラはgcc@8.5.0と富士通コンパイラfj@4.12.0を使用してインストールできることを確認している。<br>
```
git clone https://github.com/CCSEPBVR/spack-pbvr.git # レポジトリのクローン
spack repo add /path/to/spack-pbvr # Spackにレポジトリを追加
spack install pbvr %gcc@8.5.0　# コンパイラgcc@8.5.0を使ってインストール
```
富士通コンパイラに対応したSpackでインストールする方法は以下の通り<br>
```
git clone https://github.com/CCSEPBVR/spack-pbvr-fujitsu.git # レポジトリのクローン
spack repo add /path/to/spack-pbvr-fujitsu # Spackにレポジトリを追加
spack install pbvr %gcc@8.5.0 # コンパイラgcc@8.5.0を使ってインストール
spack install pbvr %fj@4.12.0 # コンパイラfj@4.12.0を使ってインストール 
```

### インストールオプション
インストール時にオプションを設定することができる。<br>
すべてのオプションがデフォルトでONになっている。<br>
富士通コンパイラ(fj@4.12.0)は現在client, extended_fileformatに対応していない。
- client：クライアントをビルドする
- mpi：MPI並列化を有効にする
- extended_fileformat：データ形式拡張(VTK)を有効にする

オプションの設定方法のサンプルは以下の通り。
```
spack install pbvr +client +mpi +extended_fileformat %gcc@8.5.0 # すべて有効(デフォルト)
spack install pbvr ~client ~mpi ~extended_fileformat %gcc@8.5.0 # すべて無効
```

## Homebrewを使ったインストール(CS-PBVR)
macOS・Linuxで使用することができるパッケージ管理ツールHomebrewを使ってCS-PBVRをインストールすることができる。<br>
HomebrewのTapという機能を使用しパッケージを作成しており、公式のパッケージではない。<br>
Homebrewには[要件](https://docs.brew.sh/Homebrew-on-Linux)が設定されている。また、[Support Tiers](https://docs.brew.sh/Support-Tiers)が設定されておりTier1をサポートしている。<br>
以下のコマンドを実行してインストールする。通常版・データ形式拡張版どちらかを選択してインストールする。<br>
データ形式拡張版ではフィルタプログラム・KVSMLコンバータを使用せずにサンプルデータを可視化することができる。<br>
大規模データはフィルタプログラム・KVSMLコンバータを使用し、KVSML形式に変換して可視化することを推奨する。
```
brew tap ccsepbvr/pbvr
brew install pbvr # 通常版
brew install pbvr-extended-fileformat #データ形式拡張版
```
以下のコマンドが実行できるようになる。<br>
サーバ・クライアント・フィルタプログラムの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/Tutorial_JP)。
KVSMLコンバータの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/KVSMLConverter_JP)。
サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server # サーバプログラム
pbvr_client # クライアントプログラム
pbvr_filter # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```
## コンパイラのインストール
Linux環境でCS/IS-PBVRをビルドする場合、gcc(g++)およびmakeを利用する。
コンパイラをインストールをしてない場合はターミナルで以下のコマンドを実行してインストールを行う。

```
sudo apt install build-essential
```

## FBXSDKのインストール(任意)
クライアントプログラムで.fbx形式のファイルを可視化したい場合はFBXSDKライブラリをインストールする必要がある。以下に手順を示す。
- [公式サイト](https://aps.autodesk.com/developer/overview/fbx-sdk)からDownload SDK for Linuxを選択しfbx2XXXXX_fbxsdk_gcc_linux.tar.gzをダウンロードし展開する。
- ターミナルからfbx2XXXXX_fbxsdk_linuxを実行する。
    ```
    ./fbx202037_fbxsdk_linux
    Please confirm[y/n] ? y
    Type "yes" to agree and continue the installation. Agree [yes/no] ? yes
    Do you want to read the ReadMd file [y/n] ? y
    ```

## Assimpのインストール(任意)
クライアントプログラムで.3ds形式のファイルを可視化したい場合はAssimpライブラリをインストールする必要がある。以下に手順を示す。
- [公式サイト](https://github.com/assimp/assimp/releases/tag/v5.0.0)からソースコードをダウンロードし展開する。
- ターミナルでassimp-5.0.0/に移動し以下のコマンドを実行する。
    ```
    cmake -DCMAKE_BUILD_TYPE=Release -DASSIMP_BUILD_ZLIB=on -DBUILD_SHARED_LIBS=off CMakeLists.txt
    make -j 16
    ```

ビルド完了後assimp-5.0.0/libにlibassimp.a、libIrXML.a、libzlibstatic.aが生成されていることを確認する。

## Qt & QtCreatorのインストール
Qtの[公式Webサイト](https://www.qt.io/ja-jp/download-open-source)からQtのオープンソース版のインストーラをダウンロードして実行する。
Qtインストールするディレクトリほ選択し、カスタムインストールにチェックを入れ、コンポーネント選択画面で以下のコンポーネントにチェックを入れる。

* Qt 6.2.4 > Desktop gcc 64-bit
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator Debug Symbols
* Developer and Designer Tools > Qt Creator Plugin Development
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.12.0

![Local Image](img/SetupForLinux/SetupForLinux_1.png "workload")

コンポーネント選択後、使用許諾の許可やショートカット登録の設定を進めてインストールを開始する。
インストールが完了後、「~/.bashrc」に以下のコマンドを追記する。

```
export PATH=/home/UserName/Qt/6.2.4/gcc_64/bin:$PATH
```
