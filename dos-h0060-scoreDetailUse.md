**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0060-scoreDetailUse) | Japanese** 
---

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [設定時の初期設定](dos_header#-設定時の初期設定)

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |

## scoreDetailUse
- 譜面明細表示の利用有無の設定

### 使い方
```
|scoreDetailUse=false|            // 全部非表示
|scoreDetailUse=Density,ToolDif|  // 譜面密度、ツール値のみ表示
```
### 説明
設定画面において譜面の速度変化の遷移グラフ、譜面密度分布といった詳細表示を行うかどうかを設定します。  
指定しない場合は全て表示します。  
「Speed」「Density」「ToolDif」から選択し、複数表示する場合はカンマで区切ります。  

|値|既定|内容|
|----|----|----|
|false||譜面明細表示を使用しない|
|Speed||速度変化グラフを表示|
|Density||譜面密度グラフを表示|
|ToolDif||譜面情報を表示|

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b2a1bd72-eee1-4ab3-9864-36e946894825" width="60%">

### 関連項目
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) プレイ開始フレーム数 

### 更新履歴

|Version|変更内容|
|----|----|
|[v32.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.2.0)|・譜面明細子画面別の表示／非表示設定を追加|
|[v11.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.3.0)|・初回実装|

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |