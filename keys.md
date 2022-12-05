**[English](https://github.com/cwtickle/danoniplus-docs/wiki/keys) | Japanese** 

# キー数仕様 / Key type's Specification
<img src="./wiki/keys1.png" width="400">

Dancing☆Onigiri (CW Edition)における各キーは、キーとパターンの組み合わせから成っています。  
以下であれば、11keyの1番目（0番目）のパターンであることを示します。
<pre>
pos<b>11</b>_<b>0</b>
</pre>

同じキーに属するパターンの設定は似ていますが、  
全く別のキーの扱いです。設定も個別に変更できます。  
配列の記載順は、必ず**左から右、上から下**になるよう記載が必要です。  

|要素|意味|詳細|
|----|----|----|
|keyNameX|キー数の名前|キー数の名前。未指定時はXになる。|
|minWidthX|最小横幅|該当キーが確保する最小の横幅をピクセル単位で指定。デフォルトは600px。|
|charaX_Y|読込変数の接頭辞|left_data, down_dataなどの _dataより前の文字列を表す。|
|colorX_Y|矢印色の割り当て|譜面データ内「setColor」で記載のカラーコードを割り振る。<br>通常0～4が利用可能で、それぞれ「setColor」を配列にした場合の番号に対応した色が初期色として割り当てられる。|
|stepRtnX_Y|角度/AAの種類|左向き矢印を基準に、何度回転した矢印を配置するかを表す。<br>もしくは、対象のアスキーアート(AA)を指定する。<br>指定できるAAは、「onigiri」「giko」「iyo」「c」「morara」「monar」の6種類。<br>[共通設定ファイル#追加指定する画像のリスト](dos_setting#%E8%BF%BD%E5%8A%A0%E6%8C%87%E5%AE%9A%E3%81%99%E3%82%8B%E7%94%BB%E5%83%8F%E3%81%AE%E3%83%AA%E3%82%B9%E3%83%88-g_presetcustomimagelist)に追加していれば、その名前も使用できる。|
|posX_Y|ステップゾーン位置|ステップゾーンを等間隔で置いた場合に、どこに置くかを示した数字。上記画像参照。<br>等間隔にしたくない場合は、上の例のように番号をスキップすることでステップゾーンを置かないことができる。|
|divX_Y|上段折り返し位置|ステップゾーンの上段を折り返す位置を指定する。<br>指定対象は、posX_Yの値を使用。初めて下段となる数字を指定する。<br>上段/下段の括りがない場合は、最後の数字+1を指定する。|
|divMaxX_Y|下段折り返し位置|ステップゾーンの下段の最終位置を指定する。<br>divX_Y同様、posX_Yの値に準拠。<br>未指定の場合は最後の数字+1を指定する。|
|blankX_Y|ステップゾーン間隔(X座標)|ステップゾーンの間隔を指定。指定がない場合は、通常55pxとなる。|
|scaleX_Y|矢印の描画エリアの拡大・縮小|矢印の描画エリアの拡大率を指定。指定がない場合は、1(1倍)となる。|
|keyCtrlX_Y|キーコンフィグ|各ステップに対応するキーコードを指定。多次元配列で表現する。同じステップに対して複数のキーを割り当てることも可能。|
|shuffleX_Y|シャッフルグループ|Mirror, Random, S-Random使用時、同じグループ同士で入れ替える。同じ数字が同じグループになる。|
|transKeyX_Y|別キーモードの設定|指定されたキーパターンが別キーのものである場合にそのキーの名前を指定。<u>同一キーの場合は指定しない。</u><br>指定した場合、結果画面にてここで指定したキーが補足情報として表示される。<br>また、別キーモードでプレイ中はハイスコアやキーコンフィグ等の保存対象外となる。|
|keyRetryX_Y|リトライキー|プレイ中ショートカットで、リトライが行えるキーのキーコードを指定。<br>デフォルトは8(BackSpace)。|
|keyTitleBackX_Y|タイトルバックキー|プレイ中ショートカットで、タイトルバックが行えるキーのキーコードを指定。<br>デフォルトは46(Delete)。|
|scrollNameX|スクロール拡張名|スクロール拡張で使用する名前。デフォルトは`---`。<br>※ver24.3.0以降は`scrollDirX_Y`に統合、この項目は廃止|
|scrollDirX_Y|スクロール拡張の方向設定|矢印毎の方向設定。「1」は下から上へ、「-1」は上から下へ流れる。|
|assistNameX|キーアシスト名|一部のキーのアシストで使用する名前。これにALL(全て)やOFFは含まれない。デフォルトはなし。<br>※ver24.3.0以降は`assistPosX_Y`に統合、この項目は廃止|
|assistPosX_Y|アシストするキーの設定|矢印毎のアシスト設定。「1」はオートプレイ対象、「0」はオートプレイ対象外。|

## 少しだけ具体例 (11keyの場合)  

文字で書いてもピンと来ないかもしれないので、  
具体的に11keyのパターン0(1番目)の例を見ていきましょう。  
設定値はこんな感じになっています。並び順は左から右、上から下の順です。  
  
|要素|実際の値|
|----|----|
|chara11_0|["sleft", "sdown", "sup", "sright", "left", "leftdia", "down", "space", "up", "rightdia", "right"]|

この場合、下記のような譜面形式で読み込みができます。(数字は省略)  
<pre>
|sleft_data=...|sdown_data=...|...|right_data=...|
</pre>

|要素|実際の値|
|----|----|
|color11_0|[3, 3, 3, 3, 0, 1, 0, 2, 0, 1, 0]|
|setColor|0xcc99ff, 0xffccff, 0xffffff, 0xffff99, 0xff9966|

一番上の画像において、上段は3(=#ffff99, 黄色)、  
下段の奇数番目は0(=#cc99ff, 紫色)、偶数番目は1(=#ffccff, ピンク)、  
おにぎりは2(=#ffffff, 白色)となっています。  


|要素|実際の値|
|----|----|
|stepRtn11_0|[0, -90, 90, 180, 0, -45, -90, "onigiri", 90, 135, 180]|

一番上の画像において、左矢印を基準にすると  
-90°は下矢印、90°は上矢印、180°は右矢印となります。  
"onigiri"の箇所はおにぎりになっていますね。  

|要素|実際の値|
|----|----|
|pos11_0|[2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]|
|div11_0|6|

一番上の画像の黄色文字で数字を入れました。  
数字が6と書いてあるところから下段に折り返しています。  
0と1は指定が無いので、矢印が表示されていません。  

|要素|実際の値|
|----|----|
|keyCtrl11_0|[ [37], [40], [38, 0], [39], [83], [68], [70], [32], [74], [75], [76] ]|

キーコードが書かれています。  
これだけだとピンときませんが、3番目だけ要素が2つあるのが確認できると思います。  
この部分は代替キーがあることを表します。 
 
### 補足 (キーコンフィグ)
この画像の例では3番目だけ代替キーがありますが、  
現在のバージョンでは全てのキーに代替キーを最低１つ割り当てています。  
ここで指定する番号は [KeyboardEvent.keyCode](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/keycode) の値です。0は未割り当てを表します。  
なおKeyCodeは非推奨のため、内部的には [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) に変換しています。
```javascript
keyCtrl11_0: [[37, 0], [40, 0], [38, 0], [39, 0], [83, 0], [68, 0], [70, 0], [32, 0], [74, 0], [75, 0], [76, 0]],
```

## カスタムキーの場合  

自分で作ったキーを公開する場合、譜面データに記述が必要です。  
基本的な考え方は上述と全く同じですが、記述方法が少し異なります。  
必要に応じて、[カスタムキーテンプレート](tips-0004-extrakeys)も参考にしてください。

### keyExtraList
追加するキーのリストです。カンマ区切りでいくつでも追加できます。  
※ver26.2.0以降は、作品別の設定に限り任意項目になりました。
<pre>
|keyExtraList=6|
</pre>

### keyNameX, minWidthX
区切り文字無し。具体的な値をそのまま指定します。

### appendX
既存キーに対して、キーパターンを追記する記法を使用する場合、`true`を指定します。  
カスタムキーの場合には通常使用しません。  
下記の「既存キーのパターン追加設定について」もご覧ください。

### colorX, charaX, stepRtnX, keyCtrlX, blankX, shuffleX
それぞれ、colorX_Y, charaX_Y, stepRtnX_Y, keyCtrlX_Y, blankX_Y, shuffleX_Yに相当します。
キーパターンが複数ある場合は"$"で区切ります。  
keyCtrlの場合、代替キー指定はスラッシュ(/)で区切ります。    

#### colorX, shuffleX の複数パターン指定
ver28.2.0以降は、スラッシュ(/)区切りで同一キーパターンで複数のパターンを作成できます。
```
|shuffle8i=1,1,1,2,0,0,0,0/1,1,1,1,0,0,0,0|  <- スラッシュで複数化
|shuffle8i=1,1,1,2,0,0,0,0/1,1,1,1,0,0,0,0$1,1,1,2,0,0,0,0/1,1,1,1,0,0,0,0| <- 複数化＆キーパターン毎に指定($区切り)
|shuffle8i=1,1,1,2,0,0,0,0/1,1,1,1,0,0,0,0$8i_0| <- 複数化＆キーパターン毎に指定($区切り、略記指定)
```

### divX
divX_Y, divMaxX_Yを1セットで指定する形式です。  
カンマ区切りでdivX_Y, divMaxX_Yの順に指定します。  
省略した場合はposXの最大値が適用されます。  
キーパターンが複数ある場合は"$"で区切ります。

### scrollX, assistX
コロンを2つ繋げてコロンの前が名称、後が矢印ごとの設定になるよう記述します。 
設定を増やす場合はスラッシュ(/)で区切ります。  
キーパターンが複数ある場合は"$"で区切ります。 

これらのみ、通常キーの変数の定義方法とは異なります。   
※ver24.3.0以降はscrollNameX, assistNameXが廃止となりました。

|追加キーでの指定名|通常キーでの変数名|
|----|----|
|scrollX|scrollNameX<br>scrollDirX_Y|
|assistX|assistNameX<br>assistPosX_Y|

### 使用例

|要素|指定の仕方|
|----|----|
|keyNameX|keyName6=6j|
|minWidthX|minWidth6=500|
|colorX|color6=0,1,0,1,0,2$0,1,0,1,0,2|
|charaX|chara6=arrowA,arrowB,arrowC,arrowD,arrowE,arrowF$arrowA,arrowB,arrowC,arrowD,arrowE,arrowF|
|divX|div6=6$3|
|stepRtnX|stepRtn6=0,45,-90,135,180,onigiri$0,45,-90,135,180,onigiri|
|keyCtrlX|keyCtrl6=75,79,76,80,187,32/0$75,79,76,80,187,32/0|
|blankX|blank6=60$60|
|scaleX|scale6=1$0.8|
|shuffleX|shuffle6=0,0,0,0,0,1$0,0,0,0,0,1|
|transKeyX|transKey6=$6i|
|keyRetryX|keyRetry6=9|
|keyTitleBackX|keyTitleBack6=46|
|scrollX|scroll6=Cross::1,1,-1,-1,1,1/Split::1,1,1,-1,-1,-1/Alternate::1,-1,1,-1,1,-1$Cross::1,1,-1,-1,1,1/Split::1,1,1,-1,-1,-1/Alternate::1,-1,1,-1,1,-1|
|assistX|assist6=Onigiri::0,0,0,0,0,1/AA::0,0,0,1,1,1$...|

### カスタムキーにおける略記指定について
ver24.3.0以降より、設定が全く同じである場合に限り、別パターンの指定を丸ごと持ってこれる設定を追加しました。  
`(対象キー数)_(パターン番号 - 1)`の形式で指定します。  
ただし、**blank**, **transKey** については略記に対応していません。従来通りの指定が必要です。

下記の例では、`6_0`が6keyのパターン1と同じ設定を持ってくることを表します。
```
|color6=0,1,0,1,0,2$6_0|
|chara6=arrowA,arrowB,arrowC,arrowD,arrowE,arrowF$6_0|
|div6=6$3|
|stepRtn6=0,45,-90,135,180,onigiri$6_0|
|keyCtrl6=75,79,76,80,187,32/0$6_0|
```
略さずに書いた場合は下記と同等となります。
```
|color6=0,1,0,1,0,2$0,1,0,1,0,2|
|chara6=arrowA,arrowB,arrowC,arrowD,arrowE,arrowF$arrowA,arrowB,arrowC,arrowD,arrowE,arrowF|
|div6=6$3|
|stepRtn6=0,45,-90,135,180,onigiri$0,45,-90,135,180,onigiri|
|keyCtrl6=75,79,76,80,187,32/0$75,79,76,80,187,32/0|
```

### 既存キーのパターン追加設定について
ver27.6.0以降より、既存キーの設定を維持したまま、キーパターンを追加する記法ができるようになりました。  
|appendX=true| (Xは既存キー)を指定することで、既存キーのキーパターン記述を省略できます。

略記指定については、既存パターンの番号を考慮する必要があります。  
下記の場合、すでに12_0～12_3の4パターンが存在するので、1番目の独自指定をコピーする場合は`12_4`と指定が必要です。
```
|keyExtraList=12|
|minWidth12=675|
|append12=true|
|chara12=oni,left,leftdia,down,sleft,sdown,sup,sright,space,up,rightdia,right$12_4|
|color12=1,0,1,0,3,3,3,3,0,1,0,1$12_4|
|pos12=0,1,2,3,4,5,6,7,8,9,10,11$12_4|
|div12=12$12|
|stepRtn12=45,0,-45,-90,giko,onigiri,iyo,c,90,135,180,225$12_4|
|keyCtrl12=112/0,113/0,114/0,115/0,116/0,117/0,118/0,119/0,120/0,121/0,122/0,123/0$81/0,87/0,69/0,82/0,84/0,89/0,85/0,73/0,79/0,80/0,192/0,219/0|
|shuffle12=0,0,0,0,1,1,1,1,2,2,2,2$12_4|
|blank12=50$50|
|scroll12=Cross::1,1,1,1,-1,-1,-1,-1,1,1,1,1/Split::1,1,1,1,1,1,-1,-1,-1,-1,-1,-1$12_4|
|transKey12=12i$12i|
```

## 関連項目
- [カスタムキーテンプレート](tips-0004-extrakeys)
- [既存キーのキーパターン上書き](tips-0006-keypattern-update)

## 更新履歴

|Version|変更内容|
|----|----|
|[v28.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.2.0)|・カスタムキー定義(colorX,shuffleX)について同一キーパターンの複数化に対応|
|[v27.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.6.0)|・キーパターンの追記設定(appendX)を追加|
|[v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0)|・カスタムキー定義の一部(colorX, charaX, stepRtnX, keyCtrlX, posX, shuffleX, scrollX, assistX)について$区切りの代替として改行区切りに対応|
|[v27.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0)|・キー別の最小横幅(minWidthX)を追加|
|[v26.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.2.0)|・作品別のカスタムキー定義に限り、keyExtraList項目を任意化|
|[v24.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v24.3.0)|・スクロール拡張、キーアシストの名称設定(scrollNameX, assistNameX)を廃止<br>・カスタムキー設定において別パターンの略記指定を追加|
|[v23.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.0)|・キー数の名前設定(keyNameX)を追加|
|[v15.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.0.0)|・キーアシスト設定(assistNameX, assistPosX_Y)を追加|
|[v12.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.1.0)|・矢印描画エリアを縮小する設定(scaleX_Y)を追加|
|[v10.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.2.1)|・スクロール拡張設定(scrollNameX, scrollDirX_Y)を追加|
|[v5.11.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.11.0)|・タイトルバック、リトライ用ショートカットキー設定(keyRetryX_Y, keyTtitleBackX_Y)を追加|
|[v4.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.8.0)|・別キーとしてプレイできるモードの設定(transKeyX_Y)を追加|
|[v3.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.0)|・ミラー／ランダムの設定(shuffleX_Y)を追加|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|・初期実装|