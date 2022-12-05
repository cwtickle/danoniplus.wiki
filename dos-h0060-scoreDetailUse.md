**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0060-scoreDetailUse) | Japanese** 
---

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [設定時の初期設定](dos_header#-設定時の初期設定)

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |

## scoreDetailUse
- 譜面明細表示の利用有無の設定

### 使い方
```
|scoreDetailUse=false|
```
### 説明
設定画面において譜面の速度変化の遷移グラフ、譜面密度分布といった詳細表示を行うかどうかを設定します。  
指定しない場合は `true`(譜面明細表示を行う)。  

|値|既定|内容|
|----|----|----|
|false||譜面明細表示を使用しない|
|true|*|譜面明細表示を使用する<br>（速度変化グラフ、譜面密度グラフなどを表示するボタンが追加される）|

### 関連項目
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) プレイ開始フレーム数 

### 更新履歴

|Version|変更内容|
|----|----|
|[v11.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.3.0)|・初回実装|

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |