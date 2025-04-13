**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0007-endFrame) | Japanese** 


[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [プレイ時間制御・譜面位置調整](dos_header#-プレイ時間制御譜面位置調整)

| [<- blankFrame](dos-h0006-blankFrame) | **endFrame** | [fadeFrame ->](dos-h0008-fadeFrame) |

## endFrame
- プレイ終了フレーム数（譜面別）の設定

### 使い方
```
|endFrame=6000$7800|
|endFrame=2:40$3:10.20| <- 疑似タイマー表記 (ver13.6.0以降対応)
```
### 説明
楽曲終了時のフレーム数です。  
通常は楽曲データから取得するため設定不要ですが、尺余りするときに使います。  
譜面ごとに設定が可能で、"$"で区切って使います。  
endFrameを使った場合、結果画面終了後も曲が尺余りしていると曲が流れ続けます。  

単一の値を指定した場合、全ての譜面に対してそのフレーム数で終了するようになります。 

ver13.6.0以降は疑似タイマー表記(`分:秒.差分フレーム数`)に対応しています。 

### fadeFrameとendFrame、リザルト画面突入時間の関係
![dos-h0008-01.png](./wiki/dos-h0008-01.png)

### 関連項目
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) 譜面情報 
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) プレイ開始フレーム数
- [**fadeFrame**](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) フェードアウト開始フレーム数

### 更新履歴

|Version|変更内容|
|----|----|
|[v41.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.0.0)|・"$"区切りの代わりに改行区切りに対応|
|[v13.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.6.0)|・疑似タイマー表記に対応|
|[v1.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.10.0)|・"$"区切りで譜面別に指定できるように変更（従来の使い方も可能）|
|[v1.0.0<br>(v0.42.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|・初回実装|

| [<- blankFrame](dos-h0006-blankFrame) | **endFrame** | [fadeFrame ->](dos-h0008-fadeFrame) |