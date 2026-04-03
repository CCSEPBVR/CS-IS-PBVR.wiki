# クライアント
クライアントは遠隔地PCとユーザPCで通信して可視化を分散処理するクライアント サーバモード(以降、クラサバモードと表記)と生成済みの粒子データを表示するスタンドアロンモードで動作する。  
クラサバモードでは、サーバの可視化結果として送信される粒子データを受信し、OpenGLを用いて描画する。  
また、サーバがボリュームレンダリングを行う際の可視化パラメータを入力しサーバへ送信する。  
クライアントとサーバ間のデータの送受信は任意のポート番号によるソケット通信で行う、スタンドアロンモードではサーバがバッチモードで出力した粒子データファイルを読み込んで表示する。
サーバ起動方法は[サーバ](Server_JP)、遠隔地PCとユーザPCの通信方法は[チュートリアル](Tutorial_JP)に記載する。

## クライアントのGUI
起動後のクライアント可視化結果を表示するだけでなく、可視化パラメータを対話的に制御できるGUIを提供する。  
各UIについては以下を参照すること。
- [MainWindow](MainWindow_JP)
- [Preference](Preference_JP)
- [Communication](Communication_JP)
- [AnimationControl](AnimationControl_JP)
- [GlyphEditor](GlyphEditor_JP)
- [ObjectEditor](ObjectEditor_JP)
- [PlotOverLineEditor](PlotOverLineEditor_JP)
- [PlotOverTimeEditor](PlotOverTimeEditor_JP)
- [PointSizeControl](PointSizeControl_JP)
- [RepetitionLevelControl](RepetitionLevelControl_JP)
- [ShadingControl](ShadingControl_JP)
- [TransferFunctionEditor](TransferFunctionEditor_JP)
- [VolumeTransform](VolumeTransform_JP)