[← 譜面ヘッダー仕様に戻る](dos_header)
## setShadowColor
### 使い方
```
|setShadowColor=#000000|
|setShadowColor=Default|
```
### 説明
矢印の内側を塗りつぶすかどうかを設定します。  
指定する場合はそのカラーコードを指定するか、`Default`を指定します。  
デフォルト（未指定）は矢印の内側を塗りつぶしません。

`Default`が指定された場合は、ベースの矢印色と同色にすることができます。  
(透明度は0.5で自動調整されます)

### 関連項目
- [**setColor**](dos-h0003-setColor) (*, ★) [:pencil:](dos-h0003-setColor/_edit) 矢印色
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色

### 更新履歴

|Version|変更内容|
|----|----|
|[v5.12.0](../releases/tag/v5.12.0)|初回実装|