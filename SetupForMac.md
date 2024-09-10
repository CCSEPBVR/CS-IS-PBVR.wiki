# Macでの環境構築
## コンパイラのインストール
Linux環境でPBVRをビルドする場合、gcc(g++)、make並びにXcodeを利用する。
コンパイラをインストールしていない場合はターミナルで以下のコマンドを実行してインストールを行う。

```
xcode-select --install
```

App StoreよりXcodeのダウンロード、並びにインストールを行う。

![Local Image](./SetupForMac/SetupForMac_1.png "workload")

## Qt & QtCreatorのインストール
Qtの[公式Webサイト](https://www.qt.io/ja-jp/download-open-source)からQtのオープンソース版のインストーラをダウンロードして実行する。
Qtインストールするディレクトリほ選択し、カスタムインストールにチェックを入れ、コンポーネント選択画面で以下のコンポーネントにチェックを入れる。

* Qt 6.2.4 > macOS
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator Debug Symbols
* Developer and Designer Tools > Qt Creator Plugin Development
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.12.0

![Local Image](./SetupForMac/SetupForMac_2.png "workload")

コンポーネント選択後、使用許諾の許可やショートカット登録の設定を進めてインストールを開始する。
インストールが完了したら「~/.zshrc」に以下のコマンドを追記する。

```
export PATH=/Users/USERNAME/Qt/6.2.4/macos/bin:$PATH
```
