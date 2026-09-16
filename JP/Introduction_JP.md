# はじめに
CS-IS-PBVRは粒子ベースボリュームレンダリング(Particle-Based Volume Rendering, PBVR)に基づき設計された科学可視化用アプリケーションである。 このアプリケーションはシミュレーションや計測器から得られた３次元のボリュームデータを対象にして、ボリュームレンダリングや等値面などの標準的な可視化機能に加えて、多変量可視化や３次元点群可視化が可能である。 そして、最適化されたPBVRを分散処理するフレームワークにより、遠隔地にある大規模時系列ボリュームデータを高速に遠隔可視化できる特徴がある。 遠隔可視化の方式として、遠隔地のストレージに保存されたボリュームデータを可視化するクライアント・サーバ(Client Server, CS)可視化と、シミュレーションを同時かつ同環境で可視化するIn-Situ (IS)可視化を選択できる。 このアプリケーションは日本原子力研究開発機構 システム科学計算センターで開発されている。

PBVRはボリュームデータを圧縮された可視化用粒子に変換し画面に投影してボリュームレンダリング画像を生成する。 CS-IS-PBVRのフレームワークの構成を下図に示す。CS-PBVRは粒子生成処理と粒子投影処理を遠隔地のサーバと手元のユーザPCに分割し、可視化用粒子を通信することで遠隔可視化を実現している。 また、ユーザが指定した色や不透明度等の可視化パラメータを通信して対話的にデータ探索が可能である。 IS-PBVRでは、シミュレーションに結合された粒子生成処理がストレージ上に粒子ファイルを出力し、ログインノードで動作するIn-Situ制御プログラムがそれをユーザPCに送信することで、シミュレーションを阻害することなく対話的な可視化が可能である。 またユーザが指定した可視化パラメータをIn-Situ制御プログラムがストレージにファイル出力し、粒子生成処理がシミュレーションの時間ステップ更新のタイミングでそれをチェックすることで対話的なデータ探索が可能である。 CS-IS-PBVRにおいてユーザPC上のGUIは共通のプログラムで構築されている。
<p align="center">
    <img src="img/Introduction/01.png" width="80%">
</p>

# CS-PBVRのサポートするデータ形式
CS-PBVRはボリュームデータを可視化用粒子に変換するサーバプログラムと画像表示用のクライアントプログラムから構成されている。サーバプログラムは以下に示すデータ形式を処理できる。
- VTKレガシー（ASCII、バイナリ）
- VTK XML（ASCII、バイナリ）
- EnSight Gold（ASCII、バイナリ）
- CGNS（バイナリのみ存在）
- Plot3D（ASCII、バイナリ）
- AVS（ASCII、バイナリ）
- STL（ASCII、バイナリ）
- NetCDF（バイナリのみ存在）
<p align="center">
    <img src="img/Introduction/02.png" width="80%">
</p>

サーバプログラムはXMLによる独自の可視化用データ形式であるKVSML形式を処理できる。PBVRとは独立のプログラムであるKVSMLコンバータを利用することで、上記のデータ形式をKVSML形式に変換できる。KVSMLコンバータはMPIによる並列読み込みが可能であるため、大型計算機等で大規模データを処理する場合は、KVSMLコンバータを利用することで読み込みを効率化できる。 また、ストレージ上の大規模データを並列処理するために、ボリュームデータを空間分割してKVSML形式として出力するためのフィルタプログラムがある。

# IS-PBVRのサポートするシミュレーション
IS-PBVRはOpenFOAMをサポートしており、シミュレーションのソースコードに可視化用関数を挿入することで計算と同時に同環境での可視化処理が可能になる。 またそれ以外でも、C/C++/Fortranで記述されたシミュレーションをサポートしている。 シミュレーションのメッシュに関して、構造格子、非構造格子、Block Structured AMR格子を処理可能である。

# テクスチャ付きポリゴンデータのサポート
CS-IS-PBVRのクライアントプログラムはテクスチャ付きポリゴンを表示可能である。 サポートしている形式はFBX形式と3DS形式である。

# ソースコード構成
<!-- FIXME:ソースコード構成が正しいか確認してください以下、元文章 -->
<!-- 
ユーザPC上で動作するCS/IS-PBVRのGUIアプリケーションのソースコードはQTPBVRディレクトリに、CS-PBVRのサーバプログラムはCS_serverディレクトリに、KVSMLコンバータはkvsml_converterディレクトリに、そしてIS-PBVRの粒子生成プログラムとIn-Situ制御プログラムはIS_DaemonAndSamplerディレクトリに格納されている。 以降、In-Situ制御プログラムのことを単にデーモンと記載する。
-->
ユーザPC上で動作するCS-IS-PBVRのGUIアプリケーションのソースコードはClient/ディレクトリに、CS-IS-PBVRのサーバプログラムはServer/ディレクトリに、KVSMLコンバータはKVSMLConverter/ディレクトリに格納されている。

# Wikiの構成
## バイナリのインストール
- [配布バイナリのインストール方法](Binary_JP)

## ソースコードからのビルド
各OSごとの環境構築およびビルド方法：
- [Windows](BuildWindows_JP)
- [Mac](BuildMac_JP)
- [Linux](BuildLinux_JP)

## 各種プログラム
- クライアントプログラムの詳細・起動方法（CS-IS-PBVR）  
  [クライアント](Client_JP)  
  ├ [MainWindow](MainWindow_JP)  
  ├ [Preference](Preference_JP)  
  ├ [Communication](Communication_JP)  
  ├ [AnimationControl](AnimationControl_JP)  
  ├ [GlyphEditor](GlyphEditor_JP)  
  ├ [ObjectEditor](ObjectEditor_JP)  
  ├ [PlotOverLineEditor](PlotOverLineEditor_JP)  
  ├ [PlotOverTimeEditor](PlotOverTimeEditor_JP)  
  ├ [PointSizeControl](PointSizeControl_JP)  
  ├ [RepetitionLevelControl](RepetitionLevelControl_JP)  
  ├ [ShadingControl](ShadingControl_JP)  
  ├ [TransferFunctionEditor](TransferFunctionEditor_JP)  
  └ [VolumeTransform](VolumeTransform_JP)

- サーバプログラムの詳細・起動方法  
  [サーバ](Server_JP)

- KVSMLコンバータの詳細・起動方法  
  [KVSMLコンバータ](KVSMLConverter_JP)

- フィルタプログラムの詳細・起動方法  
    [フィルタ](Filter_JP)

## IS-PBVR 開発者向け情報
- 粒子生成プログラムに必要な設定  
    [In-Situセットアップ](InSituSetup_JP)
- シミュレーションコードへの粒子サンプラ組み込み方法  
    [粒子サンプラ](ParticleSampler_JP)

## 使用方法
- [CS-IS-PBVR チュートリアル](Tutorial_JP)

# 動作環境
CS-IS-PBVRはC++言語をベースにして、画像描画をOpenGL、可視化処理を可視化ライブラリKVS、GUIをQtで開発されている。 Windows, Mac, Linuxのクロスプラットフォームで動作し、機構所有のスーパーコンピュータSGI8600で利用可能である。 下表に動作確認済みの環境を記載する。

| プラットフォーム | OS              | コンパイラ                     | クライアント | CSサーバ | KVSMLコンバータ | ISデーモン | IS粒子生成 |
|------------------|-----------------|--------------------------------|--------------|----------|------------------|------------|------------|
| Windows          | Windows 11      | MSVC 2022                      | O            | O        | N/A              | N/A        | N/A        |
| Mac              | OSX 14.4.1      | Apple clang 15.0.0             | O            | O        | N/A              | N/A        | N/A        |
| Linux            | Kubuntu 22.04.04| g++ 11.4.0                     | O            | O        | O                | O          | O          |
| SGI8600          | Red Hat 7.8     | Intel Parallel, OpenMPI        | N/A          | O        | O                | O          | O          |

# 動作環境(OpenXR)
本アプリケーションの VR 機能は、以下の環境において動作確認を行っている。
- OS：Windows 11
- コンパイラ：MSVC 2022
- Qt：6.11.0

上記環境において、以下の HMD での動作を確認済みである。
- Meta Quest 2
- Meta Quest 3
- VIVE Pro
- VIVE Focus 3
- PICO 4
