# PlotOverLineEditor
PlotOverLineEditorはスクリーン上で始点と終点を指定し、その直線上の値をサンプリングしてプロット表示するためのパネル  
始点終点はポイントオブジェクトとして表示され、2点間はラインとして表示される  
受信したプロット結果はグラフ表示エリアに描画される  
<p align="center">
    <img src="img/PlotOverLineEditor/01.png" width="40%">
</p>

---
## グラフ表示
- 受信した `XAxis` と `ValueOnLine` を用いてグラフを描画する  
- `Mask` により無効なサンプル点は欠損値として扱われる  
- グラフはドラッグとズーム操作に対応する  
---

## 設定項目
### Plot View
- **Reset Plot View**
  - グラフの表示範囲を初期表示範囲に戻す
---

### Plot Over Line
- **Enable**
  - Plot Over Line機能の有効 / 無効を切り替える  
  - 有効時、始点終点のポイントとラインを表示する
---

### Resolution
- **Resolution**
  - 直線上でサンプリングする分割数を設定する  
  - 値を大きくするとサンプリング点が増え、より細かいプロットになる
---

### Target
- **Target**
  - 直線上で取得してプロットする対象変数を選択する  
  - `q1 ~ qN` から選択する
---

### Start Point
- **Start Translation (X / Y / Z)**
  - 始点ポイントのTranslation値を設定する
- **Start Coords (X / Y / Z)**
  - 始点ポイントの座標を設定する  
  - TranslationとCoordsは連動し、どちらを変更してもポイント位置が更新される
---

### End Point
- **End Translation (X / Y / Z)**
  - 終点ポイントのTranslation値を設定する
- **End Coords (X / Y / Z)**
  - 終点ポイントの座標を設定する  
  - TranslationとCoordsは連動し、どちらを変更してもポイント位置が更新される
---

## 操作ボタン
- **Create Line**
  - 現在の始点終点からラインを生成 / 更新する
- **Apply**
  - Enable, Resolution, Target, Start Coords, End Coordsの設定をサーバへ送信し反映する  
  - 反映後、プロット結果が受信されるとグラフ表示が更新される
---