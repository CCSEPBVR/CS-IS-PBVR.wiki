# Linux上の環境構築
## コンパイラのインストール
Linux環境でQTPBVRを行う場合、gcc(g++)およびmakeを利用する。コンパイラをインストールしてない場合はターミナルで以下のコマンドを入力してインストールを行う。

```
sudo apt install build-essential
```

## Qt & QtCreatorのインストール
Qtの[公式Webサイト]( https://www.qt.io/ja-jp/download-open-source)からQtのオープンソース版のインストーラをダウンロードして実行する。Qtをインストールするディレクトリを選択し、カスタムインストールにチェックを入れ、コンポーネント選択画面で以下のコンポーネントにチェックを入れる。

* Qt 6.2.4 > Desktop gcc 64-bit
* Qt 6.2.4 > Qt Debug Information Files
* Developer and Designer Tools > Qt Creator 
* Developer and Designer Tools > Qt Creator Debug Symbols
* Developer and Designer Tools > Qt Creator Plugin Development
* Developer and Designer Tools > CMake 
* Developer and Designer Tools > Ninja 1.12.0

![Local Image](./setup_for_linux/linux1.png "workload")

コンポーネント選択後、使用許諾の許可やショートカット登録の設定を進めてインストールを開始する。インストールが完了したら「~/.bashrc」に以下のコマンドを追記する。

```
export PATH=/home/UserName/Qt/6.2.4/gcc_64/bin:$PATH
```
