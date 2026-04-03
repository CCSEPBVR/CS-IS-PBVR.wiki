# ShadingControl
ShadingControlはスクリーンに表示されているオブジェクトのシェーディング設定を変更するためのパネル  
<p align="center">
    <img src="img/ShadingControl/01.png" width="30%">
</p>

---

## 設定項目
### シェーディングタイプ
- **None**
  - シェーディングを適用しない  
  - 表示は簡易な見た目になる
- **Phong**
  - Phongシェーディングを適用する  
  - Ambient Diffuse Specular Shininess の各値が反映される
- **Lambert**
  - Lambertシェーディングを適用する  
  - Ambient Diffuse の各値が反映される
- **Blinn-Phong**
  - Blinn-Phongシェーディングを適用する  
  - Ambient Diffuse Specular Shininess の各値が反映される
---

### パラメータ
- **Ambient**
  - 環境光成分を設定する
- **Diffuse**
  - 拡散反射成分を設定する
- **Specular**
  - 鏡面反射成分を設定する
- **Shininess**
  - 鏡面反射の鋭さを設定する  
  - 値が大きいほどハイライトが鋭くなる