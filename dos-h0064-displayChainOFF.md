**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0064-displayChainOFF) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [設定時の初期設定](dos_header#-設定時の初期設定)

| [<- displayWindowUse / exSettingWindowUse](dos-h0106-displayWindowUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |

## displayChainOFF<br>(stepZone, judgment, lifeGauge, score, musicInfo, filterLine, velocity, color, background, arrowEffect, special)
- Display項目の連動OFF設定

### 使い方
```
|stepZoneChainOFF=|
|judgmentChainOFF=|
|lifeGaugeChainOFF=|
|scoreChainOFF=|
|musicInfoChainOFF=|
|filterLineChainOFF=|
|velocityChainOFF=|
|colorChainOFF=|
|backgroundChainOFF=judgment|
|arrowEffectChainOFF=|
|specialChainOFF=judgment|
```

### 説明
Displayオプションの設定をONにしたときに、  
連動して設定をOFFにする他のDisplayオプションを指定します。  
上記の場合、「Background」をONにすると「Judgment」がOFFになります。  
逆にOFFにした場合、上記の例では「Background」「Special」の両方がOFFになれば  
「Judgment」がONになります。  

ボタンの無効化設定は行いません。  
また、下記のようにお互いを打ち消したり、同一のものを指定する設定は行えません。
```
|stepZoneChainOFF=judgment|
|judgmentChainOFF=stepZone| <- お互いを打ち消す設定は行えない
|colorChainOFF=color| <- 同一値の指定もNG
```

### 関連項目
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Display項目の利用有無, 初期値設定
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc

### 更新履歴

|Version|変更内容|
|----|----|
|[v48.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.0)|・FastSlow, Lyricsの機能統合により、fastSlowChainOFF, lyricsChainOFFを削除|
|[v45.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v45.0.0)|・名称変更により、speedChainOFFをvelocityChainOFFに変更|
|[v14.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v14.0.2)|・初回実装|

| [<- displayWindowUse / exSettingWindowUse](dos-h0106-displayWindowUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |