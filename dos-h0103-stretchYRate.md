**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0103-stretchYRate) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [プレイ時の初期設定](dos_header#-プレイ時の初期設定) &gt; [プレイ画面位置の設定](dos_header#プレイ画面位置の設定)

| [<- wordAutoReverse](dos-h0069-wordAutoReverse) | **stretchYRate** || [maxLifeVal ->](dos-h0045-maxLifeVal) |

## stretchYRate
- 矢印描画時間の引き伸ばし設定

### 使い方
```
|stretchYRate=1.5$1|  // 1譜面目の描画時間を1.5倍にする
```
### 説明
通常、画面が表示される位置からステップゾーンまでの描画時間の倍率を指定します。デフォルトは1です。  
`$`区切りで譜面毎に指定できます。  

変更するのは描画時間なので、画面の見た目は変わりません。  
Motion設定の「Fountain」のように、通常の速度で必要な描画時間より長くかかるようなモーションを追加したい場合に使用します。  
（内部的にはMotion設定でもstretchYRateのような設定が含まれています）

### 更新履歴

|Version|変更内容|
|----|----|
|[v44.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.0.0)|・初回実装|

| [<- wordAutoReverse](dos-h0069-wordAutoReverse) | **stretchYRate** || [maxLifeVal ->](dos-h0045-maxLifeVal) |