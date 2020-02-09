[← 譜面ヘッダー仕様に戻る](dos_header)
## defaultColorgrd

### 使い方
```
|defaultColorgrd=true|
```
### 説明
譜面ヘッダー：setColor, frzColor, titlegrd, titlearrowgrd 及び  
color_data, acolor_dataで指定するカラーコードについて、  
単独のカラーコードを指定した場合に自動で線形グラデーションにするかどうかを設定します。

#### 変更イメージ
```
|titlegrd=#ffff99| // 単独のカラーコード
|titlegrd=to right:#ffff99:#ffffff:#ffff99@linear-gradient| // trueにするとこの効果と同じになる
```

|値|既定|内容|
|----|----|----|
|false|*|指定なし|
|true||単独カラーコード指定を線形グラデーションに自動変更する|

### 関連項目
- [**setColor**](dos-h0003-setColor) (*, ★) [:pencil:](dos-h0003-setColor/_edit) 矢印色
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色
- [titlegrd / titlearrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) タイトルグラデーション
- [色変化 (acolor_data, color_data)](dos-e0002-colorData)(★) [:pencil:](dos-e0002-colorData/_edit) 
- [グラデーション仕様](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### 更新履歴

|Version|変更内容|
|----|----|
|[v12.0.0](../releases/tag/v12.0.0)|初回実装|