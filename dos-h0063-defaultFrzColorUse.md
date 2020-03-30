[← 譜面ヘッダー仕様に戻る](dos_header)
## defaultFrzColorUse

### 使い方
```
|defaultFrzColorUse=false|
```
### 説明
フリーズアロー色(frzColor)が指定されない場合、データ補完が行われます。  
その補完方法について、デフォルトのフリーズアロー色セットから取得するか、  
矢印色の設定(setColor)から取得するかを選択できるようにします。  
デフォルトは`true`です。

|値|既定|内容|
|----|----|----|
|false||矢印色の設定(setColor)から取得する|
|true|*|デフォルトのフリーズアロー色セットから取得する|

### 補足
この設定については、全体の設定として`danoni_setting.js`からも設定できます。  
どちらも設定があった場合は、譜面ヘッダーの値(defaultFrzColorUse)が優先されます。
```javascript
// フリーズアローのデフォルト色セットの利用有無 (true: 使用, false: 矢印色を優先してセット)
const g_presetFrzColors = true;
```

### 関連項目
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色

### 更新履歴

|Version|変更内容|
|----|----|
|[v13.1.0](../releases/tag/v13.1.0)|初回実装|