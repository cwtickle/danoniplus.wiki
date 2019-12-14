[← 譜面ヘッダー仕様に戻る](dos_header)
## stepZoneUse / judgementUse / lifeGaugeUse / musicInfoUse / speedUse / colorUse / lyricsUse / backgroundUse / arrowEffectUse / specialUse

### 使い方
```
|stepZoneUse=false|
|judgementUse=false|
|lifeGaugeUse=false|
|musicInfoUse=false|
|speedUse=false|
|colorUse=false|
|lyricsUse=false|
|backgroundUse=false|
|arrowEffectUse=false|
|specialUse=false|
```
### 説明
設定画面のDisplayオプションの項目を作品の都合上使用させない場合に使用します。  
`false`にすると、OFFにするだけでなくON/OFF設定自体が無効化されます。

|値|既定|内容|
|----|----|----|
|false||設定変更不可、デフォルトOFF|
|true|*|設定変更可|

### バージョン履歴

|Version|変更内容|
|----|----|
|[v11.0.0](../releases/tag/v11.0.0)|初回実装|