# パッケージマネージャー
## はじめに
CS-PBVRはパッケージマネージャーのapt/dnf(yum)とHomebrewとSpackに対応している。apt/dnf(yum)とHomebrewとSpackでのCS-PBVRのインストール方法を説明する。**yumはRHEL(Red Hat Enterprise Linux)8からdnfに切り替わったので以後の説明ではdnf(yum)をdnfと記述する。**

## apt/dnfを使ったインストール(CS-PBVR)
Linuxで使用することができるパッケージ管理システムapt/dnfを使ってCS-PBVRをインストールできる。aptはDebian系(Ubuntu, Kubuntu, Debianなど)で使用することができる。dnfはRHEL系(AlmaLinux, CentOS, Rockey Linuxなど)で使用することができる。パッケージはglibc 2.28で作成している。glibc 2.28よりも古いバージョンでは実行することができない。以下のコマンドでglibcのバージョンを確認することができる。
```
ldd --version
```
aptのパッケージを作成したOSはUbuntu 20.04。dnfのパッケージを作成したOSはAlmaLinux 8。それぞれのパッケージを作成したアーキテクチャはx86_64(amd64)。

### aptでのインストール・アンインストール方法
`/etc/apt/sources.list.d/pbvr.list`を新規作成し、以下の文字列を貼り付けて保存し、レポジトリを追加する。
```
deb [arch=amd64 trusted=yes] https://ccsepbvr.github.io/apt-yum-pbvr/apt stable main
```
以下のコマンドでパッケージリストを更新する。
```
sudo apt update # パッケージリストを更新
```
以下のコマンドでインストールする。
```
sudo apt install -y pbvr
```
以下のコマンドでアンインストールする。
```
sudo apt purge pbvr
sudo apt autoremove # 依存パッケージを含む
```
以下のコマンドで追加したレポジトリを削除する。
```
sudo rm /etc/apt/sources.list.d/pbvr.list
sudo apt update
```

### dnfでのインストール・アンインストール方法
`/etc/yum.repos.d/pbvr.repo`を新規作成し、以下の文字列を貼り付けて保存する。
```
[pbvr-repo]
name=pbvr
baseurl=https://ccsepbvr.github.io/apt-yum-pbvr/yum
enabled=1
gpgcheck=0
```
以下のコマンドでパッケージリストを更新する。
```
sudo dnf makecache
```
以下のどちらかのコマンドでインストールする。
```
sudo yum install -y pbvr
sudo dnf install -y pbvr
```
以下のコマンドでアンインストールする。
```
sudo dnf remove pbvr
sudo dnf autoremove # 依存パッケージを含む
```
以下のコマンドで追加したレポジトリを削除する。
```
sudo rm /etc/yum.repos.d/pbvr.repo
sudo dnf clean all
sudo dnf makecache
```

### 実行方法
以下のコマンドが実行できるようになる。サーバ・クライアント・フィルタプログラムの使い方は[こちら](Tutorial_JP)。KVSMLコンバータの使い方は[こちら](KVSMLConverter_JP)。サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server     # サーバプログラム
pbvr_client     # クライアントプログラム
pbvr_filter     # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```

## Homebrewを使ったインストール(CS-PBVR)
macOS・Linuxで使用することができるパッケージ管理ツールHomebrewを使ってCS-PBVRをインストールできる。HomebrewのTapという機能を使用しパッケージを作成しており、公式のパッケージではない。Homebrewには[要件](https://docs.brew.sh/Installation)が設定されている。また、[Support Tiers](https://docs.brew.sh/Support-Tiers)が設定されておりTier1をサポートしている。

### インストール方法
以下のコマンドを実行してインストールする。通常版・データ形式拡張版どちらかを選択してインストールする。データ形式拡張版ではフィルタプログラム・KVSMLコンバータを使用せずにサンプルデータを可視化することができる。大規模データを扱う場合は、フィルタプログラム・KVSMLコンバータを使用し、KVSML形式に変換して可視化することを推奨する。
```
brew tap ccsepbvr/pbvr
brew install pbvr # 通常版
brew install pbvr-extended-fileformat #データ形式拡張版
```

### 実行方法
以下のコマンドが実行できるようになる。サーバ・クライアント・フィルタプログラムの使い方は[こちら](Tutorial_JP)。KVSMLコンバータの使い方は[こちら](KVSMLConverter_JP)。サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server     # サーバプログラム
pbvr_client     # クライアントプログラム
pbvr_filter     # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```

## Spackを使ったインストール(CS-PBVR)
HPC環境で使用することができるパッケージ管理ツールSpackを使ってCS-PBVRをインストールすることができる。Spackにはレポジトリを追加する機能があり、オリジナルのレポジトリを追加することでCS-PBVRをインストールできるようになる。

### 動作を確認したスパコン
以下のスパコンでインストールできることを確認している。
- SGI8600(JAEA)
- Wisteria(東大)
- Miyabi(東大)
- 富岳(理研)

### インストール方法
公式のSpackでインストールする方法は以下の通り
```
git clone https://github.com/CCSEPBVR/spack-pbvr.git # レポジトリのクローン
spack repo add /path/to/spack-pbvr/repos/spack_repo/pbvr # Spackにレポジトリを追加
spack install pbvr # パッケージのインストール
```

### 実行時の注意点
このパッケージでは、GitHub Releasesで公開されているバイナリを取得し、バイナリを所定の場所にコピーする。そのため、バイナリを実行する際には、ビルド時に使用したコンパイラおよびMPIをロードする必要がある。<br>
各スパコンで使用したコンパイラおよびMPIは以下の通り。

| System         | Compiler          | MPI                     |
|----------------|-------------------|-------------------------|
| SGI8600        | intel/2024.2.0    | mpt/2.29                |
| Odyssey        | gcc-toolset/10    | fjmpi/1.2.42            |
| Aquarius       | intel/2024.0.0    | impi/2021.11.0          |
| Miyabi-C       | intel/2023.2.0    | impi/2021.10.0          |
| Miyabi-G       | gcc/11.4.1        | ompi/4.1.6              |
| Fugaku(pre)    | compiler/2025.3.2 | mpi/2021.17             |
| Fugaku(calc)   | gcc@12.2.0        | fujitsu-mpi@head-gcc12  |

富岳のプリポストノードではモジュールをロードするためにスクリプトを実行する。計算ノードではSpackのパッケージをロードする。富岳におけるコンパイラおよびMPIのロード方法の詳細は、理研が提供しているマニュアルに記載している。

### 実行方法
以下のコマンドで実行する。サーバ・フィルタプログラムの使い方は[こちら](Tutorial_JP)。KVSMLコンバータの使い方は[こちら](KVSMLConverter_JP)。サンプルデータは[こちら](https://github.com/CCSEPBVR/CS-IS-PBVR/releases/tag/SampleData)。
```
pbvr_server     # サーバプログラム
pbvr_filter     # フィルタプログラム
kvsml-converter # KVSMLコンバータ
```
