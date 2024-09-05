# Mac上の環境構築
## コンパイラのインストール
Mac環境でQTPBVRを実行する場合、gcc(g++)およびmakeを利用する。コンパイルをインストールしていない場合は以下のコマンドで入力してインストールを行う。

```
xcode-select --install
```

またApp StoreでXcodeをインストール必要がある。

## Qt & QtCreatorのインストール
Qtの[公式Webサイト]( https://www.qt.io/ja-jp/download-open-source)からQtのオープンソース版のインストーラをダウンロードして実行する。Qtをインストールするディレクトリを選択し、カスタムインストールにチェックを入れ、コンポーネント選択画面で以下のコンポーネントにチェックを入れる。

* Qt 6.2.4 > macOS
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator Debug Symbols
* Developer and Designer Tools > Qt Creator Plugin Development
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.12.0

![Local Image](./setup_for_mac/mac1.png "workload")

コンポーネント選択後、使用許諾の許可やショートカット登録の設定を進めてインストールを開始する。インストールが完了したら「~/.zshrc」に以下のコマンドを追記する。

```
export PATH=/Users/to0603/Qt/6.2.4/macos/bin:$PATH
```
