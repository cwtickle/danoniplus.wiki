# 疑似フレーム処理について
- Dancing☆Onigiri (CW Edition)では旧Flashでのフレーム処理を再現するため、  
[setTimeout](https://developer.mozilla.org/ja/docs/Web/API/setTimeout) を使って制御しています。そのイメージを下記に示します。  

## フレーム処理の考え方
- fps=60のとき、1/60秒を1フレームとして描画や計算処理を行います。余った時間は待ち時間になります。  
描画や計算処理が追い付かないときは、後続のフレームで遅れのリカバリーを試みます。  
setTimeoutの仕様で、処理が遅れていても4msはウェイトが入ります。
<img src="./wiki/frameprocess1.png" width="90%">

- playbackRate=1以外（例えば低速）の場合、フレーム数を再計算した結果、情報誤差が発生しやすくなることがあります。  
これを防ぐため、playbackRate=1以外に限り、計算元のフレーム数の小数を許容することで、情報誤差を最小化します。  
（計算後のフレーム数は整数部に丸められます）

## 音楽再生位置の調整によるAdjustmentの小数許容
- 音楽の再生位置を調整することで、Adjustmentの幅のみ0.1フレーム単位で小数フレームを実現しています。  
音楽再生位置はフレーム数ではなく、ミリ秒で表現できるためです。

<img src="./wiki/dos-h0008-02.png" width="90%">

### 関連項目
- [**adjustment**](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) 譜面位置の初期調整