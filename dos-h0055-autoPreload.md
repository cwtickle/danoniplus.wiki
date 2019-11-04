[← 譜面ヘッダー仕様に戻る](dos_header)
## autoPreload
### 使い方
```
|autoPreload=true|
```
### 説明
背景・マスクモーション※に bmp/gif/png/jpg の拡張子が含まれていれば、  
自動でその画像をプリロードするかどうかを設定します。  
有効にした場合、自動プリロード対象の画像は、[preloadImages](dos-h0021-preloadImages)への指定が不要です。

※ back/mask_data, back/masktitle_data, back/maskresult_data     

|値|既定|内容|
|----|----|----|
|false|*|画像をプリロードしない|
|true||画像をプリロードする|

### バージョン履歴

|Version|変更内容|
|----|----|
|[v10.0.0](../releases/tag/v10.0.0)|初回実装|