[← 譜面ヘッダー仕様に戻る](dos_header)
## frzShadowColor
### 使い方
```
|frzShadowColor=Default$Default$Default$Default$Default|
|frzShadowColor=#ffcccc:#ffffff@radial-gradient,#9999ff$...|
```
### 説明
フリーズアローの矢印内側の塗りつぶし色に関する設定です。  
未指定の場合は強制的に「黒色」になります。  
2つ1セット(カンマ区切り)で、フリーズアローの「通常時」「ヒット時」を表します。  
さらに、"$"を続けて4つずつ記載することで、「setColor(setShadowColor)」に対応した矢印レーンごとに  
フリーズアローの塗りつぶし色を変えることができます。  

## 補足：省略時の色補完について
基本的には`frzColor`の色補完方法と同じです。
- 未指定の場合：  
`setShadowColor`で指定されている色を「通常時」「ヒット時」に割り当てます。

### 関連項目
- [**setColor**](dos-h0003-setColor) (*, ★) [:pencil:](dos-h0003-setColor/_edit) 矢印色
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) 矢印の内側を塗りつぶす設定および色の設定
- [グラデーション仕様](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### 更新履歴

|Version|変更内容|
|----|----|
|[v13.0.0](../releases/tag/v13.0.0)|初回実装|