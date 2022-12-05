**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0037-frzStartjdgUse) | Japanese** 
---

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [プレイ時の初期設定](dos_header#-プレイ時の初期設定) &gt; [ライフゲージ・判定関連の設定](dos_header#ライフゲージ判定関連の設定)

| [<- maxLifeVal](dos-h0045-maxLifeVal) | **frzStartjdgUse** | [frzAttempt ->](dos-h0038-frzAttempt) |

## frzStartjdgUse
- フリーズアロー開始判定の有無設定
- 共通設定 ⇒ [g_presetObj.frzStartjdgUse](dos-s0004-frzArrow#フリーズアローの始点判定設定-g_presetobjfrzstartjdguse)

### 使い方
```
|frzStartjdgUse=true|
```
### 説明
フリーズアローが最初に押されたタイミングで判定を取るかどうかを指定します。  
指定しない場合は false。  

フリーズアロー開始判定を使用した場合、それに合わせてスコアも修正されます。  
(矢印総数が変わるため)  

|値|既定|内容|
|----|----|----|
|false|*|フリーズアロー開始判定を使用しない|
|true||フリーズアロー開始判定を使用する|

### 関連項目
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) カスタムゲージ設定
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) ゲージ設定の詳細
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) フリーズアローヒット時の許容フレーム数
- [共通設定ファイル仕様](dos_setting) &gt; [フリーズアロー設定](dos-s0004-frzArrow)

### 更新履歴

|Version|変更内容|
|----|----|
|[v5.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.7.0)|・初回実装|

| [<- maxLifeVal](dos-h0045-maxLifeVal) | **frzStartjdgUse** | [frzAttempt ->](dos-h0038-frzAttempt) |