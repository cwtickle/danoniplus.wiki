[← 譜面ヘッダー仕様に戻る](dos_header)
## settingType
### 使い方
```
|settingType=original|
|settingType=(..)special|
|settingType=(..)setting/extra| -> settingフォルダ内の danoni_setting_extra.js を参照
```
### 説明
適用する共通設定名を指定します。  
未指定の場合、jsフォルダ内の`danoni_setting.js`が適用されます。  
上記1番目の場合、`danoni_setting_original.js`となり、2番目の場合は作品ページと同じ場所にある`danoni_setting_special.js`が読み込まれます。

### 関連項目
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) 設定項目の利用有無
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0035-displayUse/_edit) Display項目の利用有無
- [**skinType**](dos-h0054-skinType) [:pencil:](dos-h0054-skinType/_edit) スキン設定

### 更新履歴

|Version|変更内容|
|----|----|
|[v19.3.0](../releases/tag/v19.3.0)|・カレント＋サブディレクトリ指定に対応|
|[v10.0.0](../releases/tag/v10.0.0)|・初回実装|