[← 譜面ヘッダー仕様に戻る](dos_header)
## frzScopeFromAC

### 使い方
```
|frzScopeFromAC=Normal|
|frzScopeFromAC=Normal,Hit|
```
### 説明
- `g_presetFrzColors`もしくは[defaultFrzColorUse](dos-h0063-defaultFrzColorUse)がfalse(矢印色優先) のときに使用できる設定です。
- 矢印色変化に対応してフリーズアロー色を追随する範囲を、「Normal（通常時）」「Hit（ヒット時）」で指定できます。  
未指定の場合はいずれにも追随しません。
- 両方指定する場合、カンマで区切って指定します。

|指定可能値|内容|
|----|----|
|Normal|フリーズアロー（通常時）の矢印・帯に対して適用する|
|Hit|フリーズアロー（ヒット時）の矢印・帯に対して適用する|

### 補足
- この設定は `danoni_setting.js`にも全体の設定として対応する項目があります。  
どちらも設定があった場合は、譜面ヘッダーの値(frzScopeFromAC)が優先されます。
```javascript
const g_presetFrzScopeFromAC = [`Normal`]; // 通常時のみ追随
```

### 関連項目
- [**frzColor**](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) フリーズアロー色
- [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) [:pencil:](dos-h0063-defaultFrzColorUse/_edit) フリーズアロー初期色(frzColor)が未指定時の適用方法
- [共通設定ファイル仕様](dos_setting)

### 更新履歴

|Version|変更内容|
|----|----|
|[v25.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.5.0)|・初回実装|