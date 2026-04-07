**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0002-difData) | Japanese** 


[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [楽曲・譜面情報](dos_header#-楽曲譜面情報)

| [<- musicTitle](./dos-h0001-musicTitle) | **difData** | [packageName ->](./dos-h0101-packageName) |

## difData
- 譜面情報の設定
- 共通設定 ⇒ [g_presetObj.gauge](dos-s0003-initialGauge#デフォルトのゲージ設定-g_presetobjgauge)

### 使い方
```
|difData=11W,Normal,3.5,x,10,5$11W,Hard::tickle,3.5,70,2,7$11W,Extra::ティックル,3.5,70,2,7|
|difData=
11W,Normal,3.5,x,10,5
11W,Hard::tickle,3.5,70,2,7
11W,Extra::ティックル,3.5,70,2,7
|
|difData=
14,Normal::ティックル::9,3.5,70,2,10$14,Hard::tickle::17,3.5,70,2,14
9A,Hard::::7,3.5,70,2,10
|
```
### 説明
譜面情報を記述します。まず、"$"区切り(ver27.5.0以降は改行区切りも可能)で譜面ごとの設定です。  
さらにカンマ区切りでキー数、譜面名などを指定します。  
カンマ区切りの内容は次の通りです。  
（指定なしでも問題はありませんが、最低限キー数項目は指定した方が無難です。）  

|番号|設定例|内容|既定値|
|----|----|----|----|
|1|11W|対象譜面のキー数を指定します。|7|
|2|Normal|対象譜面の名前を指定します。<br>また、コロンを2つ繋いでその後に制作者名を入れると、<br>リザルトコピー他でその制作者名が表示されるようになります（制作者名の指定は任意）。<br>また選曲画面の場合はさらにコロンを2つ繋いでその後に難易度を指定すると画面に反映されます。|Normal|
|3|3.5|対象譜面の初期速度を指定します。|3.5|
|4|70|対象譜面が達成すべきノルマ率を0～100で指定します。<br>0を指定した場合、ライフが0になるとゲームオーバーです。<br>また、"x"を指定するとライフ制となり、<br>ライフの増減量が矢印数に関係なく同じとなります。|x|
|5|2|対象譜面のライフ増加割合を0～100で指定します。|6|
|6|7|対象譜面のライフ減少割合を0～100で指定します。|40|
|7|40|対象譜面の初期ライフ割合を0～100で指定します。|25|

### 使用例
```
|difData=11,Moving::izkdic＆ティックル,2.5,70,1,5|
```
![dos-h0002-01.png](./wiki/dos-h0002-01.png)

### 関連項目
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) 楽曲／楽曲クレジット
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) 楽曲ファイル名
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) 楽曲ファイルと譜面の対応付け
- [dummyId](dos-h0042-dummyId) [:pencil:](dos-h0042-dummyId/_edit) ダミー譜面の指定
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) プレイ開始フレーム数
- [**endFrame**](dos-h0007-endFrame) [:pencil:](dos-h0007-endFrame/_edit) プレイ終了フレーム数
- [**fadeFrame**](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) フェードアウト開始フレーム数
- [**adjustment**](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) 譜面位置の初期調整
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) カスタムゲージ設定
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) ゲージ設定の詳細
- [**makerView**](dos-h0050-makerView) [:pencil:](dos-h0050-makerView/_edit) 譜面別の制作者名表示設定


### 更新履歴

|Version|変更内容|
|----|----|
|[v46.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.6.0)|・譜面名の仕様を拡張、選曲画面用に難易度を指定できるように変更|
|[v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0)|・$区切りの代替として改行区切りに対応|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|・譜面別の制作者表示に対応|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|・初回実装|

| [<- musicTitle](./dos-h0001-musicTitle) | **difData** | [packageName ->](./dos-h0101-packageName) |