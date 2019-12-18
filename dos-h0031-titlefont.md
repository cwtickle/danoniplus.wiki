[← 譜面ヘッダー仕様に戻る](dos_header)
## titlefont
[ver2.x以降]

### 使い方
```
|titlefont=Century,Meiryo UI|
```
### 説明
デフォルトの曲名表示を使用した場合に、曲名のフォントを指定します。  
カンマ区切りで複数のフォントを指定できます。前に設定したものが優先です。  
指定しない場合は、"メイリオ", sans-serifが自動指定されます。  
なおWebフォントを指定した場合、読込のラグで初回表示のみ、  
Webフォント以外のフォントが表示されます。  
（→ Ver3.2.0以降より、この事象は解消されました。）  

### 関連項目
- [**musicTitle**](dos-h0001-musicTitle) (*, ★) [:pencil:](dos-h0001-musicTitle/_edit) 楽曲／楽曲クレジット
- [**customFont**](dos-h0020-customFont) [:pencil:](dos-h0020-customFont/_edit) 画面全般のフォント
- [**titlesize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) 文字サイズ
- [titlegrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) グラデーション
- [titlepos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) X, Y座標位置
- [**titlelineheight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) 複数行の際の行間

### 更新履歴

|Version|変更内容|
|----|----|
|[v2.1.0](../releases/tag/v2.1.0)|初回実装|