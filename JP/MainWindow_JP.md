# MainWindow
可視化結果の表示と、各種メニューバー、ツールバーや編集UIからの対話操作を提供する
<p align="center">
    <img src="img/MainWindow/01.png" width="70%">
</p>

## スクリーン
スクリーンは可視化結果を表示するエリア  
クラサバモードではサーバから送信される粒子データを受信して描画する  
スタンドアロンモードでは粒子データファイルを読み込んで描画する
<p align="center">
    <img src="img/MainWindow/02.png" width="70%">
</p>

### 操作方法
- **回転**
  - 左クリック + マウス操作
- **移動**
  - 右クリック + マウス操作
- **拡大 縮小**
  - Shift + 左クリック + マウスの上下操作
- **リセット**
  - Home を押す (Mac: fn + ←)
---

## メニューバー
対話操作用の各種ウィジェットを表示するための機能を提供する
<p align="center">
    <img src="img/MainWindow/06.png" width="70%">
</p>

<p align="center">
    <img src="img/MainWindow/07.png" width="70%">
</p>

## ツールバー
### Play Back Control ToolBar
タイムステップの移動・再生を行うための操作ボタン群  
各ボタンは TimeStepControlToolBar の設定値（Min, Max, Next, Step Interval など）を参照して動作する
#### 操作方法
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 5px;">
  <div style="text-align: center;">
    <img src="img/MainWindow/first.svg" width="60">
    <br><em>first</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/previous.svg" width="60">
    <br><em>previous</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/reverse.svg" width="60">
    <br><em>reverse</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/play.svg" width="60">
    <br><em>play</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/next.svg" width="60">
    <br><em>next</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/last.svg" width="60">
    <br><em>last</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/keepLast.svg" width="60">
    <br><em>keepLast</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/jump.svg" width="60">
    <br><em>jump</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/loop.svg" width="60">
    <br><em>loop</em>
  </div>
</div>

#### 各ボタンの説明
- **最小タイムステップの表示（first）**
  - Min に設定されたタイムステップを表示する
- **前のタイムステップの表示（previous）**
  - 現在のタイムステップから 1 ステップ前へ移動する
- **逆再生（reverse）**
  - Step Interval に従ってタイムステップを減少させながら連続表示する
- **再生（play）**
  - Step Interval に従ってタイムステップを増加させながら連続表示する
- **次のタイムステップの表示（next）**
  - 現在のタイムステップから 1 ステップ先へ移動する
- **最大タイムステップの表示（last）**
  - Max に設定されたタイムステップを表示する
- **最新タイムステップ更新（keepLast）**
  - データ更新時に常に最新（最大）のタイムステップを表示する
- **指定した時系列の表示（jump）**
  - Next Time Step に入力された値へ移動する
- **ループ（loop）**
  - 再生時に Max 到達後 Min に戻る
  - 逆再生時は Min 到達後 Max に戻る
---

### Time Step Control Tool Bar
タイムステップの表示状態や再生範囲を設定するためのパラメータ表示・入力エリア
<p align="center">
<img src="img/MainWindow/03.png" width="90%">
</p>

#### 表示・設定項目
- **Current Time Step**
  - 現在表示中のタイムステップ
- **Next Time Step**
  - 次に表示したいタイムステップ
  - Jump 操作時にこの値へ移動する
- **Min**
  - 再生・移動の下限タイムステップ
  - First ボタンの基準になる
- **Max**
  - 再生・移動の上限タイムステップ
  - Last ボタンの基準になる
- **（Min:X, Max:X）**
  - 登録されているオブジェクトが持つタイムステップ範囲
- **Step Interval**
  - 再生・逆再生時の更新間隔（タイムステップの更新周期）
---

### Total Particles Tool Bar
画面に表示されているポイントオブジェクトの粒子数を表示するエリア
<p align="center">
<img src="img/MainWindow/04.png" width="20%">
</p>

#### 表示項目
- **Total Particles**
  - 現在表示中のポイントオブジェクトの総粒子数を表示する
---

### Color Map Selector Tool Bar
スクリーンに表示する凡例バー（カラーマップ）を設定するためのエリア
<p align="center">
<img src="img/MainWindow/05.png" width="20%">
</p>

#### 設定項目
- **Color Function**
  - スクリーンに表示する色伝達関数（C1 ～ C[N]）を選択するコンボボックス