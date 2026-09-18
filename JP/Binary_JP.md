# バイナリ
CS-IS-PBVRを構成するクライアント側のバイナリはWindows、Mac、Linuxで動作する。サーバ側のバイナリ(サーバ、フィルタ、KVSMLコンバータ、粒子サンプラ)はWindows、Mac、Linux、SGI8600(スパコン)、Wisteria(東大スパコン)、Miyabi(東大スパコン)、富岳で動作する。クライアント側のバイナリはQThreadにより並列化されている。サーバ側のバイナリはWindows、Mac、LinuxではOpenMPにより並列化されており、SGI8600(スパコン)、Wisteria(東大スパコン)、Miyabi(東大スパコン)、富岳ではMPI+OpenMPにより超並列化されている。プログラムはC++で実装されている。

## ダウンロード方法
以下のURLからダウンロードする。
```
https://github.com/CCSEPBVR/CS-IS-PBVR/releases
```
一覧からダウンロードしたいバージョンを探し、Assetsからダウンロードする。**(※最新のバージョンを推奨)**
### Assetsの構成
| ファイル                         |説明                 |
|---------------------------------|---------------------|
| v3.x.x_Windows.zip              |Windows用            |
| v3.x.x_Windows_OPENXR.zip       |Windows(OpenXR)用    |
| v3.x.x_Mac.tar.gz               |Mac用                |
| v3.x.x_Linux.tar.gz             |Linux用              |
| v3.x.x_SGI8600.tar.gz           |SGI8600用            |
| v3.x.x_Wisteria_Odyssey.tar.gz  |Odyssey(Wisteria)用  |
| v3.x.x_Wisteria_Aquarius.tar.gz |Aquarius(Wisteria)用 |
| v3.x.x_Miyabi-C.tar.gz          |Miyabi-C用           |
| v3.x.x_Miyabi-G.tar.gz          |Miyabi-G用           |
| v3.x.x_FugakuPrePost.tar.gz     |富岳プリポストノード用 |
| v3.x.x_FugakuCalc.tar.gz        |富岳計算ノード用      |

## クライアント
各環境のロードモジュールをPATHの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通り。
| 機種          | ディレクトリ名/ロードモジュール名       |
|---------------|--------------------------------------|
| Windows 64bit | v3.x.x_Windows_DESKTOP\pbvr_client  |
| Mac 64bit     | v3.x.x_Mac/pbvr_client              |
| Linux 64bit   | v3.x.x_Linux/pbvr_client.app/AppRun |

### Mac環境でクライアントを実行する際の注意点
Mac環境で".appは壊れているため開けません。ゴミ箱に入れる必要があります"と表示された場合、以下のコマンドを展開したディレクトリ直下で行う。
```
cd v3.x.x_Mac
sudo xattr -rc
```
それでも開くことができない場合は、以下のコマンドで実行する。
```
cd v3.x.x_Mac
open pbvr_client.app
./pbvr_client.app/Contents/MacOS/pbvr_client
```

### Linux環境でクライアントを実行する際の注意点

Linux環境でクライアントを実行する際に画面が真っ黒になる場合は以下の環境変数を設定する。

```
export QT_QPA_PLATFORM=xcb
export QSG_RHI_BACKEND=opengl
export QT_XCB_GL_INTEGRATION=xcb_egl
```

## サーバ
各環境のロードモジュールをPATHの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通り。(**※v3.6.0以降からデーモンはサーバに統合されました。**)
| 機種               | 並列化      | ディレクトリ名/ロードモジュール名        |
|--------------------|------------|---------------------------------------|
| Windows 64bit      | OpenMP     | v3.x.x_Windows_DESKTOP\pbvr_server   |
| Mac 64bit          | OpenMP     | v3.x.x_Mac/pbvr_server               |
| Linux 64bit        | OpenMP     | v3.x.x_Linux/pbvr_server             |
| SGI8600            | MPI+OpenMP | v3.x.x_SGI8600/pbvr_server           |
| Wisteria(Odyssey)  | MPI+OpenMP | v3.x.x_Wisteria_Odyssey/pbvr_server  |
| Wisteria(Aquarius) | MPI+OpenMP | v3.x.x_Wisteria_Aquarius/pbvr_server |
| Miyabi-C           | MPI+OpenMP | v3.x.x_Miyabi-C/pbvr_server          |
| Miyabi-G           | MPI+OpenMP | v3.x.x_Miyabi-G/pbvr_server          |
| 富岳プリポストノード | MPI+OpenMP | v3.x.x_FugakuPrePost/pbvr_server     |
| 富岳計算ノード      | MPI+OpenMP | v3.x.x_FugakuPrePost/pbvr_server     |

## KVSMLコンバータ
各環境のロードモジュールをPATHの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通り。
| 機種               | 並列化 | ディレクトリ名/ロードモジュール名            |
|--------------------|-------|-------------------------------------------|
| Windows 64bit      | 逐次  | v3.x.x_Windows_DESKTOP\kvsml-converter   |
| Mac 64bit          | 逐次  | v3.x.x_Mac/kvsml-converter               |
| Linux 64bit        | 逐次  | v3.x.x_Linux/kvsml-converter             |
| SGI8600            | 逐次  | v3.x.x_SGI8600/kvsml-converter           |
| Wisteria(Odyssey)  | 逐次  | v3.x.x_Wisteria_Odyssey/kvsml-converter  |
| Wisteria(Aquarius) | 逐次  | v3.x.x_Wisteria_Aquarius/kvsml-converter |
| Miyabi-C           | 逐次  | v3.x.x_Miyabi-C/kvsml-converter          |
| Miyabi-G           | 逐次  | v3.x.x_Miyabi-G/kvsml-converter          |
| 富岳プリポストノード | 逐次  | v3.x.x_FugakuPrePost/kvsml-converter     |
| 富岳計算ノード      | 逐次  | v3.x.x_FugakuPrePost/kvsml-converter     |

## フィルタ
各環境のロードモジュールをPATHの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通り。
| 機種               | 並列化      | ディレクトリ名/ロードモジュール名        |
|--------------------|------------|---------------------------------------|
| Windows 64bit      | OpenMP     | v3.x.x_Windows_DESKTOP\pbvr_filter   |
| Mac 64bit          | OpenMP     | v3.x.x_Mac/pbvr_filter               |
| Linux 64bit        | OpenMP     | v3.x.x_Linux/pbvr_filter             |
| SGI8600            | MPI+OpenMP | v3.x.x_SGI8600/pbvr_filter           |
| Wisteria(Odyssey)  | MPI+OpenMP | v3.x.x_Wisteria_Odyssey/pbvr_filter  |
| Wisteria(Aquarius) | MPI+OpenMP | v3.x.x_Wisteria_Aquarius/pbvr_filter |
| Miyabi-C           | MPI+OpenMP | v3.x.x_Miyabi-C/pbvr_filter          |
| Miyabi-G           | MPI+OpenMP | v3.x.x_Miyabi-G/pbvr_filter          |
| 富岳プリポストノード | MPI+OpenMP | v3.x.x_FugakuPrePost/pbvr_filter     |
| 富岳計算ノード      | MPI+OpenMP | v3.x.x_FugakuPrePost/pbvr_filter     |

## 粒子サンプラ
各環境のロードモジュールをPATHの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通り。
| 機種               | 並列化      | ディレクトリ名/ロードモジュール名                                           |
|--------------------|------------|--------------------------------------------------------------------------|
| SGI8600            | MPI+OpenMP | v3.x.x_SGI8600/InSituLib/[struct or unstruct]/libInSituPBVR.a           |
| Wisteria(Odyssey)  | MPI+OpenMP | v3.x.x_Wisteria_Odyssey/InSituLib/[struct or unstruct]/libInSituPBVR.a  |
| Wisteria(Aquarius) | MPI+OpenMP | v3.x.x_Wisteria_Aquarius/InSituLib/[struct or unstruct]/libInSituPBVR.a |
| Miyabi-C           | MPI+OpenMP | v3.x.x_Miyabi-C/InSituLib/[struct or unstruct]/libInSituPBVR.a          |
| Miyabi-G           | MPI+OpenMP | v3.x.x_Miyabi-G/InSituLib/[struct or unstruct]/libInSituPBVR.a          |
| 富岳プリポストノード | MPI+OpenMP | v3.x.x_FugakuPrePost/InSituLib/[struct or unstruct]/libInSituPBVR.a     |
| 富岳計算ノード      | MPI+OpenMP | v3.x.x_FugakuPrePost/InSituLib/[struct or unstruct]/libInSituPBVR.a     |

### スパコンでサーバ・KVSMLコンバータ・フィルタ・粒子サンプラを使用する際の注意点

バイナリを実行する際には、ビルド時に使用したコンパイラおよびMPIをロードする必要がある。<br>
各スパコンでビルド時に使用したコンパイラおよびMPIは以下の通り。

| System         | Compiler          | MPI                     |
|----------------|-------------------|-------------------------|
| SGI8600        | intel/2024.2.0    | mpt/2.29                |
| Odyssey        | gcc-toolset/10    | fjmpi/1.2.42            |
| Aquarius       | intel/2024.0.0    | impi/2021.11.0          |
| Miyabi-C       | intel/2023.2.0    | impi/2021.10.0          |
| Miyabi-G       | gcc/11.4.1        | ompi/4.1.6              |
| Fugaku(pre)    | compiler/2025.3.2 | mpi/2021.17             |
| Fugaku(calc)   | gcc@12.2.0        | fujitsu-mpi@head-gcc12  |