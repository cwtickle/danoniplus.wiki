[← 譜面ヘッダー仕様に戻る](dos_header)
## setColor (*)

### 使い方
```
|setColor=#9999ff,#ccffff,#ffffff,#ffff99,#ff9966|
```
### 説明
矢印色を指定します。指定の仕方は、「#ffffff」もしくは「0xffffff」の形式です。  
カンマ区切りで5つの色を指定すると、キー数によって自動で色を振り分けてくれます。  
(ランダムではなく、キー数によって決まっています)  

### 参考：setColorで割り当てられた色について
- 割り当て色は、キーコンフィグ画面で確認できます。

![dos-h0003-01.png](./wiki/dos-h0003-01.png)

### 関連項目
- [colorCdPaddingUse](dos-h0047-colorCdPaddingUse) [:pencil:](dos-h0047-colorCdPaddingUse/_edit) 初期矢印色/フリーズアロー色のゼロパディング有無設定
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) 矢印の内側を塗りつぶす設定および色の設定
- [titlegrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) タイトルグラデーション
- [色変化 (acolor_data, color_data)](dos-e0002-colorData)(★) [:pencil:](dos-e0002-colorData/_edit) 


### 更新履歴

|Version|変更内容|
|----|----|
|[v1.0.0](../releases/tag/v1.0.1)|初回実装|