# クライアント
クライアントは、遠隔PCとユーザPCで通信して可視化を分散処理するクライアント・サーバモード(以降、クラサバモードと表記)と、生成済みの粒子データを表示するスタンドアロンモードで動作する。
クラサバモードでは、サーバの可視化結果として送信される粒子データを受信し、OpenGLを用いて描画する。
また、サーバがボリュームレンダリングを行う際の可視化パラメータを入力し、サーバへ送信する。
クライアントとサーバ間のデータの送受信は任意のポート番号によるソケット通信で行う。
スタンドアロンモードでは、サーバがバッチモードで出力した粒子データファイルを読み込んで表示する。
サーバの起動方法は[サーバ](./server_program)に遠隔PCとユーザPCのソケット通信方法は[チュートリアル](./tutorial)に記載する。

## クライアントプログラムのGUI
起動後のクライアントプログラムは可視化結果を表示するだけでなく、可視化パラメータを対話的に制御できるGUIを提供する。

### スクリーン
可視化結果が表示される。

<p align="center">
<img src="./Client/Client_1.svg" alt="workload" width=60%>
</p>


【操作方法】
- **回転**:マウスで左ドラッグ
- **移動**:マウスで右ドラッグ
- **拡大・縮小**:マウスでShift + 左ドラッグもしくはマウスホイール押下 + ドラッグ
- **リセット**:Homeボタン(Macでは fn + left arrow)

【表示内容】
- **ColorMapBar**:指定されている色伝達関数を表示する
- **FPS**:フレームレート(frame/sec)
- **Time Step**:現在表示中のタイムステップ
- **Orientation Axis**

### ツールバー
<p align="center">
<img src="./Client/Client_2.svg" alt="workload" width=100%>
</p>

【表示内容】
- **Current Time Step**:現在表示中のタイムステップ
- **Next Time Step**:次に表示する予定のタイムステップを指定する
- **Min**:タイムステップの区間(最小タイムステップ)を指定する
- **Max**:タイムステップの区間(最大タイムステップ)を指定する
- **(Min:,Max)**:登録されているオブジェクトの最小最大タイムステップ
- **Step Interval**:再生時の更新間隔を指定する
- **Total Particles**:表示されている粒子オブジェクトの総粒子数を表示する
- **Color Function**:スクリーンに表示する

- **最小ステップの表示**:区間内の最小ステップを表示する
- **前ステップの表示**:現在表示中のステップから一つ前のステップを表示する
- **逆再生**:現在表示中のステップから逆再生を行う
- **再生**:現在表示中のステップから再生を行う
- **次ステップの表示**:現在表示中のステップから次のステップを表示する
- **最大ステップの表示**:区間内の最小ステップを表示する(長押しで最新ステップで更新し続ける)
- **任意のステップの表示**:Next Time Stepに入力されているタイムステップを表示する
- **ループ**:ループの有効を切り替える

### プリファレンス
<p align="center">
<img src="./Client/Client_3.svg" alt="workload" width=30%>
</p>

- **ColorMapBar(チェックボックス)**:カラーマップバーの表示/非表示を指定する
- **ColorMapBar(Caption)**:カラーマップバーのキャプションを指定する
- **OrientationAxis(チェックボックス)**:オリエンテーションボックスの表示/非表示を指定する
- **OrientationAxis(AxisType)**:オリエンテーションボックスの軸タイプを指定する
- **OrientationAxis(BoxType)**:オリエンテーションボックスのボックスタイプを指定する
- **BackGroundColor**:スクリーンの背景色を指定する
- **Width**:スクリーンの解像度(横)を指定する
- **Height**:スクリーンの解像度(縦)を指定する
- **Show FPS**:FPSの表示/非表示を指定する
- **Show TimeStep**:TimeStepの表示/非表示を指定する
- **Font**:フォントの色を指定する
- **Apply**:内容を適用する
- **Cancel**:内容を破棄してパネルを閉じる
- **OK**:内容を適用してパネルを閉じる

### コネクト
<p align="center">
<img src="./Client/Client_4.svg" alt="workload" width=60%>
</p>

- **Mode**:CS/ISの通信を指定する
- **Sampling Type**:サンプリングタイプを指定する
- **Port**:ポート番号を指定する
- **Volume Data Dile Path**:ボリュームデータを指定する
- **Transfer Function File Path**:伝達関数ファイルを指定する
- **Cancel**:通信せずパネルを閉じる
- **Connect**:設定した内容で通信を開始する

### 伝達関数エディタ
伝達関数エディタでは、物理値に割り当てられる色および不透明度を定義する伝達関数が作成できる。
通常のボリュームレンダリングでは伝達関数は1つの物理量のみによって定義されるがPBVRでは

1. 色と不透明度に独立な変量を割り当てる。
1. 各変量を座標X、Y、Z、変量q1、q2、q3...の任意の関数式で定義
1. 1次元伝達関数の色関数をC1、C2、...、不透明度関数をO1、O2、...で定義し、さらにそれら任意の関数式で合成して多次元伝達関数を定義

という、新たな伝達関数設計を可能にしたことで、極めて自由度の高い可視化処理を実現した。
<p align="center">
<img src="./Client/Client_5.svg" alt="workload" width=100%>
</p>

- **Number of Transfer Functions**:作成可能な伝達関数の制限数を指定する。
- **Exportボタン**:作成した伝達関数をファイルに保存する
- **Importボタン**:作成した伝達関数ファイルを読み込む
- **Applyボタン**:作成した伝達関数ファイルを適用する

#### Color Functionカテゴリ
- **Synthesizer**:色関数C1~C[N]による合成式を指定する※1
- **Function**:編集する色関数C1~C[N]を選択する
- **...ボタン**:Color Function Editorを表示して選択中の色関数C1~C[N]の引数となる合成変量を作成する

#### Color Mapカテゴリ
- **C[N] Min:Max**: 合成変量に対して、色関数を割り当てる最小最大値を指定する
- **C[N] Server side Range Min:Max**: 合成変量の最小最大値を表示する
- **同期ボタン**:有効時、強制的にC[N]Server side Range Min:Maxの値が採用される。
- **Edit Color Map**:選択中の色関数に対するカラーマップを作成するためのColor Map Editorを開く
- **ヒストグラム**:C[N]Min:Maxで指定した最小最大値の範囲のヒストグラムが表示される

#### Opacity Functionカテゴリ
- **Synthesizer**:不透明度関数O1~O[N]による合成式を指定する※1
- **Function**:編集する不透明度関数O1~O[N]を選択する
- **...ボタン**:Opacity Function Editorを表示して選択中の不透明度関数O1~O[N]の引数となる合成変量を作成する

#### Opacity Mapカテゴリ
- **O[N] Min:Max**: 合成変量に対して、不透明度関数を割り当てる最小最大値を指定する
- **O[N] Server side Range Min:Max**: 合成変量の最小最大値を表示する
- **同期ボタン**:有効時、強制的にO[N]Server side Range Min:Maxの値が採用される。
- **Edit Opacity Map**:選択中の不透明度関数に対するオパシティマップを作成するためのOpacity Map Editorを開く
- **ヒストグラム**:O[N]Min:Maxで指定した最小最大値の範囲のヒストグラムが表示される

【代数式で使用可能な演算子】  
+, -, , /, ^, sqrt(), cbrt(), log(), log10(), exp(), abs(), floor(), ceil(), sin(), cos(), tan(), asin(), sinh(), cosh(), tanh(), asinh(), acosh(), atanh(), heavi(), rectfunc() Binary functions: sigmoid(,), gauss(,), min(,), max(,)

※1:[N]はNumber of Transfer Functionsで指定した伝達関数の制限数の値である。

### Color Function Editor
Color Function Editorではユーザが指定した代数式を使用して物理量を合成できる。
合成した物理量は色関数C1~C[N]の引数となる。
代数式で使用できる変量の名称は以下に示される。

- **物理量**:q1、q2、q3、...q[N]
- **座標値**:X、Y、Z

<p align="center">
<img src="./Client/Client_6.svg" alt="workload" width=50%>
</p>

- **Color Function List**:作成されている伝達関数を表示する
- **f(algebraic formula)**:伝達関数C[N]に対応するf(変数)を入力する
- **Cancel**:設定を反映せず本パネルを閉じる
- **OK**:設定を反映して本パネルを閉じる

### Opacity Function Editor
Opacity Function Editorではユーザが指定した代数式を使用して物理量を合成できる。
合成した物理量は色関数O1~O[N]の引数となる。
代数式で使用できる変量の名称は以下に示される。

- **物理量**:q1、q2、q3、...q[N]
- **座標値**:X、Y、Z

<p align="center">
<img src="./Client/Client_7.svg" alt="workload" width=50%>
</p>

- **Opacity Function List**:作成されている伝達関数を表示する
- **f(algebraic formula)**:伝達関数O[N]に対応するf(変数)を入力する
- **Cancel**:設定を反映せず本パネルを閉じる
- **OK**:設定を反映して本パネルを閉じる

### Color Map Editor
#### Presets
PresetsではC1~C[N]に対応するカラーマップをあらかじめ用意されているカラーマップから選択できる
<p align="center">
<img src="./Client/Client_8.svg" alt="workload" width=70%>
</p>

#### Freeform Curve
Freeform CurveではC1~C[N]に対応するカラーマップをマウスによる自由曲線入力で作成できる。
<p align="center">
<img src="./Client/Client_9.svg" alt="workload" width=70%>
</p>

- **Selected Drawing Color**:上塗りする色を選択できる
- **Resetボタン**:編集前のカラーマップバーに戻す
- **Undoボタン**:マウスの操作を一つ取り消す
- **Redoボタン**:取り消したマウス操作を再実行する

#### Expression
ExpressionではC1~C[N]に対応するカラーマップを数式記述で作成できる
<p align="center">
<img src="./Client/Client_10.svg" alt="workload" width=70%>
</p>

- **R**:色のR成分の色関数式を代数式で記述する
- **G**:色のG成分の色関数式を代数式で記述する
- **B**:色のB成分の色関数式を代数式で記述する

色関数の変数はxであり色関数の定義域は0から1の範囲である。

#### Control Points
Control PointsではC1~C[N]に対応するカラーマップバーを制御点指定で作成できる
<p align="center">
<img src="./Client/Client_11.svg" alt="workload" width=70%>
</p>

- **Number of Control Points**:制御点の個数を指定する
- **Point**:制御点の値を指定する
- **Red**:制御点の値に対応する色のR成分を指定する
- **Green**:制御点の値に対応する色のG成分を指定する
- **Blue**:制御点の値に対応する色のB成分を指定する

各制御点は区分線形関数で補間される、また定義域は0から1の範囲である。

### Opacity Map Editor
#### Freeform Curve
Freeform CurveタブではO1~O[N]に対応するオパシティマップをマウスによる自由曲線入力で作成できる。
<p align="center">
<img src="./Client/Client_12.svg" alt="workload" width=70%>
</p>

#### Expression
ExpressionではO1~O[N]に対応するオパシティマップを数式記述で作成できる
<p align="center">
<img src="./Client/Client_13.svg" alt="workload" width=70%>
</p>

#### Control Points
Control PointsではO1~O[N]に対応するオパシティマップバーを制御点指定で作成できる
<p align="center">
<img src="./Client/Client_14.svg" alt="workload" width=70%>
</p>

### 関数エディタ
伝達関数エディタにおける伝達関数合成、変量合成、カラーマップ曲線、不透明度曲線の入力に使用される関数エディタで使用できる組み込み関数は以下の通り。

|演算|書式|
|:--|:--|
|+|+|
|×|*|
|/|/|
|Sin|sin(x)|
|Cos|cos(x)|
|Tan|tan(x)|
|Log|log(x)|
|Exp|exp(x)|
|平方根|sqrt(x)|
|冪乗|x^y|

### マージパネル
PBVRはボリュームレンダリングと他オブジェクトとの合成表示機能をサポートしている。
サポートされているフォーマットは以下の通りである。

| フォーマット             | 説明                    |
|--------------------------|-------------------------|
| PointObjectKVSML         | 粒子データ              |
| LAS                      | 粒子データ              |
| PTS                      | 粒子データ              |
| PolygonObjectKVSML       | テクスチャ無しポリゴンデータ |
| stl                      | テクスチャ無しポリゴンデータ |
| 3ds ※1                  | テクスチャ付きポリゴンデータ |
| fbx ※1                  | テクスチャ付きポリゴンデータ |

※1 3ds、fbxフォーマットの読み込みに関してはassimpライブラリ,FBXSDKをインストールした状態でクライアントプログラムをビルドすることにより利用可能になる。  
本機能は以下の命名規則に従う1タイムステップにつき1ファイルに分割されたローカルファイルを処理する機能である。

```
prefix_XXXXX.format ※1
```
※1 XXXXXは5桁表示のタイムステップ数


<p align="center">
<img src="./Client/Client_15.svg" alt="workload" width=90%>
</p>


* **Files**:登録されているサーバオブジェクト・ローカルオブジェクトを表示する。
* **Display**:オブジェクトの表示/非表示を切り替える
* **Keep Initial**:開始タイムステップが異なるデータを統合表示する際に時系列の開始前に先頭タイムステップのデータを表示する
* **Keep Final**:終了タイムステップが異なるデータを統合表示する際に時系列の終了後に最終タイムステップのデータを表示する
* **Format**:登録されているオブジェクトのフォーマットを表示する
* **Color**:テクスチャ無しポリゴンの色を指定する
* **Opacity**:テクスチャ無しポリゴンの不透明度を指定する
* **Remove**:Apply時にオブジェクトを削除する
* **...ボタン**:ローカルファイルをファイルブラウザから指定する
* **Export**:サーバ粒子をローカルに保存する
* **Centering**:スクリーンに表示されているオブジェクトが画面内に収まるように表示する
* **Apply**:Filesの情報を適用する

#### 複数タイムステップ統合時の動作例
タイムステップが異なるデータを統合した場合の動作を下図(サーバ側:1\~4タイムステップ、クライアント側:0\~3タイムステップの粒子データがある場合)で説明する。

<p align="center">
<img src="./Client/Client_16.svg" alt="workload" width=90%>
</p>

サーバ、クライアントのディスプレイがチェックされている場合、全てのステップが表示対象となる。

|             | ステップ０ | ステップ１ | ステップ２ | ステップ３ | ステップ４ |
|-------------|------------|------------|------------|------------|------------|
| サーバ      | なし       | １         | ２         | ３         | ４         |
| クライアント| ０         | １         | ２         | ３         | なし       |

クライアントのKeep Initial Stepがチェックされている場合、はじめのタイムステップが表示され続ける。

|             | ステップ０ | ステップ１ | ステップ２ | ステップ３ | ステップ４ |
|-------------|------------|------------|------------|------------|------------|
| サーバ      | 1          | １         | ２         | ３         | ４         |
| クライアント| ０         | １         | ２         | ３         | なし       |

クライアントのKeep Final Stepがチェックされている場合、最後のタイムステップが表示され続ける。

|             | ステップ０ | ステップ１ | ステップ２ | ステップ３ | ステップ４ |
|-------------|------------|------------|------------|------------|------------|
| サーバ      | なし       | １         | ２         | ３         | ４         |
| クライアント| ０         | １         | ２         | 3          | 3          |






