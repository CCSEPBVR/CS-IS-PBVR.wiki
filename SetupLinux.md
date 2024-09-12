# Linuxでの環境構築
## コンパイラのインストール
Linux環境でPBVRをビルドする場合、gcc(g++)およびmakeを利用する。
コンパイラをインストールをしてない場合はターミナルで以下のコマンドを実行してインストールを行う。

```
sudo apt install build-essential
```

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

![Local Image](./SetupLinux/SetupLinux_1.png "workload")

コンポーネント選択後、使用許諾の許可やショートカット登録の設定を進めてインストールを開始する。
インストールが完了後、「~/.bashrc」に以下のコマンドを追記する。

```
export PATH=/home/UserName/Qt/6.2.4/gcc_64/bin:$PATH
```
