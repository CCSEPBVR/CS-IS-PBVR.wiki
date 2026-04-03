# RepetitionLevelControl
RepetitionLevelControlは確率的レンダリングにおけるRepetition Levelを変更するためのパネル  
Repetition Levelを変更することで描画品質と描画速度のバランスを調整できる  

<p align="center">
    <img src="img/RepetitionLevelControl/01.png" width="30%">
</p>

---

## 設定項目
### Current Repetition Level
- **Current Repetition Level**
  - 現在適用されているRepetition Levelを表示する
---

### New Repetition Level
- **Repetition Level**
  - 新しく適用するRepetition Levelを設定する  
  - 値を大きくするとノイズが減少し画質が向上する  
  - その分、描画時間は増加する  
---

## 操作ボタン
- **Apply**
  - 設定したRepetition Levelを適用する  
  - レンダラーを更新し、画面を再描画する  
  - 適用後、Current Repetition Levelが更新される  