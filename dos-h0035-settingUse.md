**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0035-settingUse) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [設定時の初期設定](dos_header#-設定時の初期設定)

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |

## motionUse / scrollUse / reverseUse / shuffleUse / autoPlayUse / gaugeUse / excessiveUse / appearanceUse
- オプション有効化設定
- 共通設定 ⇒ [g_presetObj.settingUse](dos-s0006-settingUse#オプション有効化設定-g_presetobjsettinguse)

### 使い方
```
|motionUse=false|
|scrollUse=false|
|reverseUse=false|
|shuffleUse=false|
|autoPlayUse=false|
|gaugeUse=false|
|excessiveUse=false|
|appearanceUse=false|
```
### 説明
- 設定画面の項目「Motion」「Scroll」「Reverse」「Shuffle」「AutoPlay」「Gauge」「Excessive」「Appearance」を作品の都合上使用させない場合に使用します。  
「scrollUse」については、falseにした場合でもReverseは設定可能です。  
「reverseUse」をfalseにすることで、Reverseも設定不可とすることができます。（ver37.5.0以降）  
- 「shuffleUse」限定で、`|shuffleUse=group|`と指定することで「Random+」「S-Random+」「Scatter+」を除外した設定に変更することができます。  
この設定は譜面ヘッダー限定の設定で、danoni_setting.jsでは使用できません。

|値|既定|内容|
|----|----|----|
|false||設定変更不可|
|true|*|設定変更可|

### 使用例
- 上記の「使い方」に記載のオプションを全て適用（使用禁止）した場合

![dos-h0035-01.png](./wiki/dos-h0035-01.png)

### 補足
- danoni_setting.jsの`g_presetObj.settingUse`で作品共通に指定できます。  
両方指定があった場合、譜面ヘッダー側 (settingUse) が優先されます。  

```javascript
g_presetObj.settingUse = {
	motion: `true`,
	scroll: `true`,
	reverse: `true`,
	shuffle: `true`,
	autoPlay: `true`,
	gauge: `true`,
	excessive: `true`,
	appearance: `true`,
};
```

### 関連項目
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0035-displayUse/_edit) Display項目の利用有無, 初期値設定
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc
- [transKeyUse](dos-h0024-transKeyUse) [:pencil:](dos-h0024-transKeyUse/_edit) 別キーモードの利用有無
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) カスタムゲージ設定
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) ゲージ設定の詳細
- [excessiveJdgUse](dos-h0093-excessiveJdgUse) [:pencil:](dos-h0093-excessiveJdgUse/_edit) 空押し判定のデフォルト設定
- [共通設定ファイル仕様](dos_setting) &gt; [オプション有効化](dos-s0006-settingUse)

### 更新履歴

|Version|変更内容|
|----|----|
|[v37.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.5.0)|・Reverseの利用有無設定を追加|
|[v32.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.5.0)|・空判定設定実装に伴い、Excessiveの利用有無設定を追加|
|[v22.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v22.1.0)|・Shuffle設定について、部分適用するオプションを追加|
|[v10.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.2.1)|・スクロール拡張実装に伴い、Scrollの利用有無設定を追加|
|[v9.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.0.0)|・Appearance実装に伴い、Appearanceの利用有無設定を追加|
|[v3.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.0)|・初回実装|

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |