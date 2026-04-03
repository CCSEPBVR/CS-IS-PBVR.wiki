# Glyph Editor
Glyph Editorはグリフ表示の設定を行うダイアログ  
グリフ形状、スケール、方向ベクトル、サイズ設定、分布設定、カラーマップ、色データ設定を変更できる
<p align="center">
    <img src="img/GlyphEditor/01.png" width="20%">
</p>

---

## 設定項目
### Type
- **Type**
  - グリフ形状を選択する  
  - Arrow, Diamond, Sphere から選択する
---

### Scale Factor
- **Scale Factor**
  - グリフ全体のスケール係数を設定する  
  - 値を大きくするとグリフが大きく表示される
---

### Direction
- **Direction 1**
  - 方向ベクトル成分に使用する変数を選択する
- **Direction 2**
  - 方向ベクトル成分に使用する変数を選択する
- **Direction 3**
  - 方向ベクトル成分に使用する変数を選択する
---

### Size
- **Constant**
  - サイズを一定値として扱う
- **Variable Array**
  - 変数配列を用いてサイズを決定する
- **Number of Variables**
  - サイズ計算に使用する変数数を設定する  
  - Variable Array選択時に有効になる
- **Variable 1 ~...~ Variable[N]**
  - サイズ計算に使用する変数を選択する  
  - Number of Variablesで指定した数だけ表示される
---

### Distribution
- **Uniform**
  - サンプル点を一様分布で選択する
- **All Points**
  - 全点を対象として描画する
- **Every Nth Point**
  - N点おきにサンプル点を選択する
- **Number of Sample Points**
  - サンプル点数を設定する  
  - 分布設定に応じて使用される
- **Seed**
  - 乱数シードを設定する
- **Stride**
  - 間引き間隔を設定する  
  - Every Nth Point選択時に使用する
---

### Color Map
- **Color Map**
  - グリフ表示に使用するカラーマップを設定する
- **Edit Color Map**
  - カラーマップ編集ダイアログを開く
---

### Color Data
- **Constant**
  - 色を一定値として扱う
- **Variable Array**
  - 変数配列を用いて色を決定する
- **Number of Variables**
  - 色計算に使用する変数数を設定する  
  - Variable Array選択時に有効になる
- **Variable 1 ~ Variable [N]**
  - 色計算に使用する変数を選択する  
  - Number of Variablesで指定した数だけ表示される
---

## 操作ボタン
- **Apply**
  - 設定を適用する