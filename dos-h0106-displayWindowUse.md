**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0106-displayWindowUse) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [設定時の初期設定](dos_header#-設定時の初期設定)

| [<- displayUse](dos-h0057-displayUse) | **displayWindowUse / exSettingWindowUse** | [displayChainOFF ->](dos-h0064-displayChainOFF) |

## displayWindowUse / exSettingWindowUse
- Display画面及びEx-Settings画面そのものの非表示設定

### 使い方
```
|displayWindowUse=false|     // Display画面を非表示
|exSettingWindowUse=false|   // Ex-Settings画面を非表示
```
### 説明
Display画面もしくはEx-Settings画面そのものを非表示にする機能です。
値を「false」にすることで非表示にできます。既定は「true」（表示する）です。

### 関連項目
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) 設定項目の利用有無
   - motionUse, scrollUse, shuffleUse, ... etc
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Display項目の利用有無, 初期値設定
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc

### 更新履歴

|Version|変更内容|
|----|----|
|[v51.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v51.4.0)|・初回実装|

| [<- displayUse](dos-h0057-displayUse) | **displayWindowUse / exSettingWindowUse** | [displayChainOFF ->](dos-h0064-displayChainOFF) |
