[← 譜面ヘッダー仕様に戻る](dos_header)
## titlepos
[ver3.x以降]

### 使い方
```
|titlepos=-5,10|
```
### 説明
デフォルトの曲名表示を使用した場合に、  
タイトル文字の位置をX座標, Y座標の順で調整できます。  
単位はpxです。  
customTitleUseがfalseに設定されているとき、この値は無視されます。  

### タイトル曲名文字(デフォルトデザイン)の設定箇所について
![dos-h0030-01.png](./wiki/dos-h0030-01.png)

### 関連項目
- [**titlesize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) 文字サイズ
- [**titlefont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) フォント
- [**titlelineheight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) 複数行の際の行間

### 更新履歴

|Version|変更内容|
|----|----|
|[v3.2.0](../releases/tag/v3.2.0)|初回実装|