# パッケージマネージャー
## はじめに
CS-PBVRはパッケージマネージャーのapt/yumとHomebrewとSpackに対応している。<br>
apt/yumとHomebrewとSpackでのCS-PBVRのインストール方法を説明する。

## apt/yumを使ったインストール(CS-PBVR)
Linuxで使用することができるパッケージ管理システムapt/yumを使ってCS-PBVRをインストールできる。<br>
aptはDebian・Ubuntuなどで使用することができる。<br>
yum(dnf)はRed Hat Enterprise Linux・CentOSなどで使用することができる。<br>
パッケージはglibc 2.28で作成している。glibc 2.28よりも古いバージョンでは実行することができない。<br>
以下のコマンドでglibcのバージョンを確認することができる。<br>
```
ldd --version
```
aptのパッケージを作成したOSはUbuntu 18.10。<br>
yumのパッケージを作成したOSはCentOS 8.5。<br>
それぞれのパッケージを作成したアーキテクチャはx86_64(amd64)。

### aptでのインストール・アンインストール方法
`/etc/apt/sources.list.d/pbvr.list`を新規作成し、以下の文字列を貼り付けて保存し、レポジトリを追加する。
```
deb [arch=amd64 trusted=yes] https://ccsepbvr.github.io/apt-yum-pbvr/apt stable main
```
以下のコマンドでパッケージリストを更新する
```
sudo apt update # パッケージリストを更新
```
以下のコマンドでインストールする。
```
sudo apt install -y pbvr
```
以下のコマンドでアンインストールする
```
sudo apt purge pbvr
sudo apt autoremove # 依存パッケージを含む
```
以下のコマンドで追加したレポジトリを削除する
```
sudo rm /etc/apt/sources.list.d/pbvr.list
sudo apt update
```

### yum(dnf)でのインストール・アンインストール方法
`/etc/yum.repos.d/pbvr.repo`を新規作成し、以下の文字列を貼り付けて保存する。
```
[pbvr-repo]
name=pbvr
baseurl=https://ccsepbvr.github.io/apt-yum-pbvr/yum
enabled=1
gpgcheck=0
```
以下のコマンドでパッケージリストを更新する
```
sudo dnf makecache
```
以下のどちらかのコマンドでインストールする。
```
sudo yum install -y pbvr
sudo dnf install -y pbvr
```
以下のコマンドでアンインストールする
```
sudo dnf remove pbvr
sudo dnf autoremove # 依存パッケージを含む
```
以下のコマンドで追加したレポジトリを削除する
```
sudo rm /etc/yum.repos.d/pbvr.repo
sudo dnf clean all
sudo dnf makecache
```

### 実行方法
以下のコマンドが実行できるようになる。<br>
サーバ・クライアント・フィルタプログラムの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/Tutorial_JP)。<br>
KVSMLコンバータの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/KVSMLConverter_JP)。<br>
サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server # サーバプログラム
pbvr_client # クライアントプログラム
pbvr_filter # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```

## Homebrewを使ったインストール(CS-PBVR)
macOS・Linuxで使用することができるパッケージ管理ツールHomebrewを使ってCS-PBVRをインストールできる。<br>
HomebrewのTapという機能を使用しパッケージを作成しており、公式のパッケージではない。<br>
Homebrewには[要件](https://docs.brew.sh/Installation)が設定されている。<br>
また、[Support Tiers](https://docs.brew.sh/Support-Tiers)が設定されておりTier1をサポートしている。<br>

### インストール方法
以下のコマンドを実行してインストールする。通常版・データ形式拡張版どちらかを選択してインストールする。<br>
データ形式拡張版ではフィルタプログラム・KVSMLコンバータを使用せずにサンプルデータを可視化することができる。<br>
大規模データを扱う場合は、フィルタプログラム・KVSMLコンバータを使用し、KVSML形式に変換して可視化することを推奨する。
```
brew tap ccsepbvr/pbvr
brew install pbvr # 通常版
brew install pbvr-extended-fileformat #データ形式拡張版
```

### 実行方法
以下のコマンドが実行できるようになる。<br>
サーバ・クライアント・フィルタプログラムの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/Tutorial_JP)。<br>
KVSMLコンバータの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/KVSMLConverter_JP)。<br>
サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server # サーバプログラム
pbvr_client # クライアントプログラム
pbvr_filter # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```

## Spackを使ったインストール(CS-PBVR)
HPC環境で使用することができるパッケージ管理ツールSpackを使ってCS-PBVRをインストールすることができる。<br>
Spackにはレポジトリを追加する機能があり、オリジナルのレポジトリを追加することでCS-PBVRをインストールできるようになる。

### 公式のSpackと富士通コンパイラ対応のSpackについて
Spackには公式のSpackと富岳などで使用するための富士通コンパイラに対応したSpackが存在する。<br>
富士通コンパイラに対応したSpackは[理化学研究所](https://github.com/RIKEN-RCCS)が公式のSpackをフォークして開発している。<br>
公式のSpackのgithubのレポジトリは[こちら](https://github.com/spack/spack)<br>
富士通コンパイラに対応したSpackのgithubのレポジトリは[こちら](https://github.com/RIKEN-RCCS/spack)<br>
追加するオリジナルのレポジトリは公式のSpackと富士通コンパイラに対応したSpackで異なる。<br>
公式のSpackに追加するオリジナルのレポジトリは[こちら](https://github.com/CCSEPBVR/spack-pbvr-fujitsu)。<br>
富士通コンパイラに対応したSpackに追加するオリジナルのレポジトリは[こちら](https://github.com/CCSEPBVR/spack-pbvr-fujitsu)。

### 動作を確認したコンパイラ
以下のコンパイラでインストールできることを確認している
- gcc@8.5.0(公式のSpack, 富士通コンパイラに対応したSpack)
- fj@4.12.0(富士通コンパイラに対応したSpack)

### 動作を確認したスパコン
以下のスパコンでインストールできることを確認している
- SGI8600(JAEA, 公式のSpack)
- Wisteria(東大, 富士通コンパイラに対応したSpack)
- Miyabi(東大, 公式のSpack)
- 富岳(理研, 富士通コンパイラに対応したSpack)

### インストール方法
公式のSpackでインストールする方法は以下の通り
```
git clone https://github.com/CCSEPBVR/spack-pbvr.git # レポジトリのクローン
spack repo add /path/to/spack-pbvr/repos/spack_repo/pbvr # Spackにレポジトリを追加
spack install pbvr %gcc@8.5.0　# コンパイラgcc@8.5.0を使ってインストール
```
富士通コンパイラに対応したSpackでインストールする方法は以下の通り
```
git clone https://github.com/CCSEPBVR/spack-pbvr-fujitsu.git # レポジトリのクローン
spack repo add /path/to/spack-pbvr-fujitsu/repos/spack_repo/pbvr_fujitsu # Spackにレポジトリを追加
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

データ形式拡張(VTK)を有効にすると、フィルタプログラム・KVSMLコンバータを使用せずにサンプルデータを可視化することができる。<br>
大規模データを扱う場合は、フィルタプログラム・KVSMLコンバータを使用し、KVSML形式に変換して可視化することを推奨する。

### 実行方法
以下のコマンドが実行できるようになる。<br>
サーバ・クライアント・フィルタプログラムの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/Tutorial_JP)。<br>
KVSMLコンバータの使い方は[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/wiki/KVSMLConverter_JP)。<br>
サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server # サーバプログラム
pbvr_client # クライアントプログラム
pbvr_filter # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```