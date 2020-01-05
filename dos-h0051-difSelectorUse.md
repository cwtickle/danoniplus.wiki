[← 譜面ヘッダー仕様に戻る](dos_header)
## difSelectorUse

### 使い方
```
|difSelectorUse=true|
```
### 説明
設定画面の譜面選択を矢印カーソルだけでなく、一覧から選択させたい場合に使用します。  
指定しない場合は `false`(譜面リストを生成しない)。  

|値|既定|内容|
|----|----|----|
|false|*|譜面リストを生成しない（譜面選択はカーソルによる移動のみ）|
|true||譜面リストを生成する（譜面一覧から選択、ランダム選択が可能）|

### 譜面リスト例
![dos-h0051-01.png](./wiki/dos-h0051-01.png)

### 関連項目
- [**makerView**](dos-h0050-makerView) [:pencil:](dos-h0050-makerView/_edit) 譜面別の制作者名表示設定 
- [**hashTag**](dos-h0018-hashTag) [:pencil:](dos-h0018-hashTag/_edit) ハッシュタグ

### 更新履歴

|Version|変更内容|
|----|----|
|[v8.3.0](../releases/tag/v8.3.0)|初回実装|