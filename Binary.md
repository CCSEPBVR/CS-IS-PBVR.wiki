# バイナリ
PBVRのフィルタ、サーバ、クライアントプログラムはLinux、Windows、Mac上で動作し、逐次処理およびOpenMPで並列化されたバイナリを提供する。またスーパコンピュータSGI8600および富岳向けにMPI + OpenMPにより超並列化されたバイナリが利用可能である。

## フィルタ
フィルタプログラムのロードモジュールは逐次処理版、スレッド並列処理用のOpenMP版、および、超並列処理用のMPI + OpenMP版が用意されている。各環境のロードモジュールをパスの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通りである。

| 機種          | 並列化        | ロードモジュール名            |
|---------------|---------------|------------------------------|
| Linux 64bit   | 逐次          | pbvr_filter_linux            |
|               | OpenMP        | pbvr_filter_linux_omp        |
| Mac 64bit     | 逐次          | pbvr_filter_mac              |
|               | OpenMP        | pbvr_filter_mac_omp          |
| Windows 64bit | 逐次          | pbvr_filter_win              |
|               | OpenMP        | pbvr_filter_omp_win          |
| SGI8600 ※1   | MPI+OpenMP    | pbvr_filter_s86_mpi_omp      |
| 富岳         | MPI+OpenMP    | pbvr_filter_fugaku_mpi_omp   |

※1. スーパーコンピュータ用のロードモジュールは計算ノード専用となるので、Linuxサーバによって構成されるログインノードやポスト処理ノードではLinux用ロードモジュールを用いる。

## サーバ
サーバプログラムはC++実装され、逐次処理版、スレッド並列処理用のOpenMP版、および、超並列処理用のMPI + OpenMP版のロードモジュールが利用できる。各環境のロードモジュールをパスの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通りである。

| 機種          | 並列化        | ロードモジュール名            |
|---------------|---------------|------------------------------|
| Linux 64bit   | 逐次          | pbvr_server_linux            |
|               | OpenMP        | pbvr_server_linux_omp        |
| Mac 64bit     | 逐次          | pbvr_server_mac              |
|               | OpenMP        | pbvr_server_mac_omp          |
| Windows 64bit | 逐次          | pbvr_server_win              |
|               | OpenMP        | pbvr_server_omp_win          |
| SGI8600※1    | MPI+OpenMP    | pbvr_server_s86_mpi_omp      |
| 富岳         | MPI+OpenMP    | pbvr_server_fugaku_mpi_omp   |

※1. スーパーコンピュータ用のロードモジュールは計算ノード専用となるので、Linuxサーバによって構成されるログインノードやポスト処理ノードではLinux用ロードモジュールを用いる。

## クライアント
クライアントプログラムのロードモジュールはQThreadにより並列化されている。各環境のロードモジュールをパスの通った適当なディレクトリにコピーすることにより利用することができる。ロードモジュールの構成は以下の通りである。

| 機種          | 並列化        | ロードモジュール名            |
|---------------|---------------|------------------------------|
| Linux 64bit   | pthread       | pbvr_client_linux            |
| Mac 64bit     | pthread       | pbvr_client_mac              |
| Windows 64bit | pthread       | pbvr_client_win              |
