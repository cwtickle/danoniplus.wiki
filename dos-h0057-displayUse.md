[← 譜面ヘッダー仕様に戻る](dos_header)
## displayUse<br>(stepZone, judgement, lifeGauge, musicInfo, speed, color, lyrics, background, arrowEffect, special)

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

### 関連項目
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) 設定項目の利用有無
- [transKeyUse](dos-h0024-transKeyUse) [:pencil:](dos-h0024-transKeyUse/_edit) 別キーモードの利用有無
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) ステップゾーンのY座標位置
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) ステップゾーン(下)のY座標現位置からの差分
- [arrowJdgY / frzJdgY](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) 判定キャラクタのY座標位置

### 更新履歴

|Version|変更内容|
|----|----|
|[v11.0.0](../releases/tag/v11.0.0)|初回実装|