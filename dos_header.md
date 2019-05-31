# 譜面ヘッダー仕様
ParaFla版をベースとしているため、ほとんどの項目はそのまま使えます。  
また区切り文字として"|"を使用していますが、"&"も一応使えます。  
注意点は[ParaFlaユーザ向け使い方](https://github.com/cwtickle/danoniplus/wiki/forParaFlaUser)もご覧ください。  

必須項目には(*)がついています。  

- [musicTitle](/wiki/dos-h0001-musicTitle)

## musicTitle (*)

### 使い方
```
|musicTitle=プチ・マギエ,Napi,http://mart.kitunebi.com/|
|musicTitle=にじいろクレヨン,四葉かげろう,http://www.kagerow.net/$にじいろクレヨン -DR style mix-,AOiRO_Manbow,http://manbow.org/|
|musicTitle=曲名がとても長い曲<br>テストテストテスト,アーティスト名,http://...|
```
### 説明
楽曲情報を記述します。  
カンマ区切りで、「曲名」「アーティスト名」「アーティストのサイトURL」を指定します。  
また、ver4.0.0以降は"$"区切りで2曲目以降を指定できます。

|番号|設定例|内容|既定値|
|----|----|----|----|
|1|にじいろクレヨン|曲名を指定。タイトルの曲名もここで指定します。<br>※ver3.5.0以降、途中に&lt;br&gt;をつけることで2行に分けることができます。|MusicName|
|2|四葉かげろう|アーティスト名|ArtistName|
|3|http://www.kagerow.net/|アーティストのサイトURL||
|4||複数曲搭載の際に、1曲目の曲名を指定。1と分けたいときに使用します。||


## difData (*)

### 使い方
```
|difData=11W,Normal,3.5,x,10,5$11W,Hard,3.5,70,2,7|
```
### 説明
譜面情報を記述します。まず、"$"区切りで譜面ごとの設定です。  
さらにカンマ区切りでキー数、譜面名などを指定します。  
カンマ区切りの内容は次の通りです。  
（指定なしでも問題はありませんが、最低限キー数項目は指定した方が無難です。）  

|番号|設定例|内容|既定値|
|----|----|----|----|
|1|11W|対象譜面のキー数を指定します。|7|
|2|Normal|対象譜面の名前を指定します。|Normal|
|3|3.5|対象譜面の初期速度を指定します。|3.5|
|4|70|対象譜面が達成すべきノルマ率を0～100で指定します。<br>0を指定した場合、ライフが0になるとゲームオーバーです。<br>また、"x"を指定するとライフ制となり、<br>ライフの増減量が矢印数に関係なく同じとなります。|x|
|5|2|対象譜面のライフ増加割合を0～100で指定します。|6|
|6|7|対象譜面のライフ減少割合を0～100で指定します。|40|
|7|40|対象譜面の初期ライフ割合を0～100で指定します。|25|

## setColor (*)

### 使い方
```
|setColor=#9999ff,#ccffff,#ffffff,#ffff99,#ff9966|
```
### 説明
矢印色を指定します。指定の仕方は、「#ffffff」もしくは「0xffffff」の形式です。  
カンマ区切りで5つの色を指定すると、キー数によって自動で色を振り分けてくれます。  
(ランダムではなく、キー数によって決まっています)  


## frzColor (*)

### 使い方
```
|frzColor=#00ffff,#6600ff,#ffff66,#ffff66$#ff00ff,#ff6600,#ffff66,#ffff66|
```
### 説明
フリーズアロー色を指定します。指定の仕方は、「#ffffff」もしくは「0xffffff」の形式です。  
4つ1セット(カンマ区切り)で、フリーズアローの「矢印(通常時)」「帯(通常時)」「矢印(ヒット時)」「帯(ヒット時)」を表します。  
さらに、"$"を続けて4つずつ記載することで、「setColor」に対応した矢印レーンごとに  
フリーズアロー色を変えることができます。  

ParaFlaではこういう場合、基本的には矢印色変化を行う必要がありましたが、  
「frzColor」で最初からある程度制御できるようになりました。  


## startFrame

### 使い方
```
|startFrame=0|
```
### 説明
開始時のフレーム数を指定します。通常公開する場合は「0」を指定。  
テストプレイ時に、途中から開始したい場合などに使用できます。  
単位はフレーム数なので、60秒なら 60秒×60fps＝3600フレームとなります。  

ver3.11.0以降は譜面ごとに設定することも可能で、その場合は"$"で区切って使います。  
(詳しくはfadeFrame, endFrameの項を参照）

## blankFrame

### 使い方
```
|blankFrame=200|
```
### 説明
曲が始まるまでのフレーム数を指定します。デフォルトは「200」。  
曲開始までが長い場合、この値を小さくすることで少しだけ調整が可能です。  


## endFrame

### 使い方
```
|endFrame=6000$7800|
```
### 説明
楽曲終了時のフレーム数です。  
通常は楽曲データから取得するため設定不要ですが、尺余りするときに使います。  
譜面ごとに設定が可能で、"$"で区切って使います。  
endFrameを使った場合、結果画面終了後も曲が尺余りしていると曲が流れ続けます。  

単一の値を指定した場合、全ての譜面に対してそのフレーム数で終了するようになります。  

## fadeFrame

### 使い方
```
|fadeFrame=3600$7200|
```
### 説明
フェードアウトを開始するタイミングのフレーム数です。  
譜面ごとに設定が可能で、"$"で区切って使います。  
「endFrame」との併用が可能で、  
フェードアウトに合わせて結果画面に移行させることもできます。  

## adjustment
[ver2.x以降]

### 使い方
```
|adjustment=3$0$0|
```
### 説明
この値を指定することで、譜面の流れるタイミングを指定フレーム数遅く(早く)設定できます。  
$区切りで譜面単位に設定でき、単一指定で全譜面に対して適用できます。  
デフォルトは0（タイミング調整なし）です。  

## playbackRate
[ver2.x以降]

### 使い方
```
|playbackRate=0.5|
```
### 説明
この値を指定することで、楽曲の再生速度を変更できます。  
デフォルトは1 (1倍)。楽曲の再生速度に合わせ、譜面も自動的に修正されます。    
※danoni_custom.js等でタイミングを別途調整している場合、ずれることがあります。  



## musicUrl (*)

### 使い方
```
|musicUrl=PetitMagie.mp3|
|musicUrl=PetitMagie.js|
|musicUrl=rainbow.mp3$rainbow2.js|
```
### 説明
1. 楽曲ファイル本体(mp3/wav/ogg)を指定する場合
   - 楽曲ファイル名(mp3/wav/ogg)を入れます。実際のファイルは「music」フォルダ※に入れてください。  
   - またmp3/wav/oggファイルをアップロードする場合で、  
".htaccess" が使えるサーバであれば、下記を ".htaccess" ファイルとして保存して、  
「music」フォルダに入れてください。以下のように指定します。
<pre>
SetEnvIf Request_URI "\.(mp3|wav|ogg)$" deny_ref
SetEnvIf Referer <b>"cw7\.sakura\.ne\.jp"</b> !deny_ref
Order Allow,Deny
Allow from all
Deny from env=deny_ref
</pre>
太字のところはサーバによって読み替えてください。「\.」は「\\\.」で置き換えます。  

2. 楽曲データをbase64変換したデータを利用する場合
   - 最初に、mp3データをbase64エンコードしたデータを用意します。  
musicUrlの値は、「jsファイル」もしくは「txtファイル」として指定してください。  
この場合、以下の書式で保存したものを「music」フォルダ※に入れることになります。  

```javascript
function musicInit(){
  g_musicdata='base64エンコードされた音楽データ';
}
```
※フォルダの名前は後述の「musicFolder」変数にて変更が可能です。  

（補足）base64変換ができるサイト・ソフト  
https://tool-taro.com/base64_encode_binary/  
https://www.vector.co.jp/soft/win95/util/se128122.html  

### 補足
ver4.0.0以降、"$"区切りで複数曲指定できるようになりました。  
musicTitleの"$"区切り、musicNoの番号と連動します。

## musicNo
[ver4.x以降]

### 使い方
```
|musicNo=0$0$1|
```
### 説明
譜面毎にどの曲を対象にするか指定します。"$"区切り。  
musicTitle, musicUrlと連動しており、1曲目＝0, 2曲目＝1, 3曲目＝2 のように指定します。


## musicFolder

### 使い方
```
|musicFolder=music123|
```
### 説明
楽曲を入れるフォルダ名を指定します。デフォルトは「music」フォルダ。  

## stepY

### 使い方
```
|stepY=100|
```
### 説明
ステップゾーンのY座標を指定します。単位はpx。デフォルトは70pxです。  
Reverseの場合は下からstepYを差し引いた位置に配置します。  

## minSpeed
[Ver5.x以降]

### 使い方
```
|minSpeed=0.75|
```
### 説明
設定画面で設定できる最低速度を指定します。デフォルトは1。  

## maxSpeed
[Ver5.x以降]

### 使い方
```
|maxSpeed=20|
```
### 説明
設定画面で設定できる最高速度を指定します。デフォルトは10。  


## tuning

### 使い方
```
|tuning=ティックル,http://cw7.sakura.ne.jp/|
```
### 説明
製作者名及び製作者のホームページを指定します。  
ParaFla版では読込完了用の一変数でしたが、CW Editionではヘッダー扱いです。  

### 補足
「danoni_setting.js」に以下の記述を行うことでデフォルト値を指定できます。  
```javascript
// 譜面製作者名
const g_presetTuning = `name`;

// 譜面製作者URL
const g_presetTuningUrl = `https://www.google.co.jp/`;
```

ver2以前の場合は、「danoni_custom.js」（ユーザカスタムファイル）の
customTitleInit() に以下を追加することで、
製作者ホームページのデフォルト値を指定することができます。  
```javascript
if (g_headerObj.creatorUrl === location.href) {
	g_headerObj.creatorUrl = "http://(製作者ホームページのデフォルト値)";
}
```
この記述を入れた場合、製作者ホームページの省略が可能となります。
```
|tuning=ティックル|
```

## hashTag

### 使い方
```
|hashTag=#festa7_18|
```
### 説明
イベント開催時にハッシュタグを付加したい場合に指定します。  
指定すると、Tweet用のリザルトコピーに付与されます。通常は不要です。  


## customjs

### 使い方
```
|customjs=danoni_custom.js,danoni_custom-0190.js|
```
### 説明
作品別の割り込み処理が行えるcustomのjsファイルを指定します。  
デフォルトは「danoni_custom.js」を読み込みます。  
最大2ファイルをカンマ区切りで指定できます。  


## customFont

### 使い方
```
|customFont=Fauna One|
```
### 説明
タイトル文字を除く、基本文字のフォントを指定します。  
表示できない文字は「Meiryo UI」「Sans-Serif」にて補完されます。    
[Google Fonts](https://fonts.google.com/)などのWebフォントを指定することをおススメします。  

## preloadImages

### 使い方
```
|preloadImages=myimage.png,myImage2.png,../img/otherfile.jpg|
```
### 説明
プリロードしたい画像をカンマ区切りで指定します。相対パスも可。   

## gaugeNormal / gaugeEasy / gaugeHard

### 使い方
```
|gaugeEasy=70,2,5,40$70,5,7,30|
```
### 説明
ゲージパラメータの設定を記述します。 
 
gaugeNormal, gaugeEasy, gaugeHardがそれぞれNormal, Easy, Hardゲージの設定です。  
"$"区切りで譜面ごとの設定で、  
さらにカンマ区切りでノルマ割合、ライフ増加・減少割合、初期ライフ割合を指定します。  
カンマ区切りの内容は次の通りです。  

|番号|設定例|内容|既定値|
|----|----|----|----|
|1|70|対象譜面が達成すべきノルマ率を0～100で指定します。<br>0を指定した場合、ライフが0になるとゲームオーバーです。|70|
|2|2|対象譜面のライフ増加割合を0～100で指定します。|2|
|3|5|対象譜面のライフ減少割合を0～100で指定します。|7|
|4|40|対象譜面の初期ライフ割合を0～100で指定します。|25|

1譜面目の設定をgauge***で行っているが2譜面目の設定はない場合、一律以下の設定になります。  
→ノルマ70%、ライフ増加2、ライフ減少7、初期ライフ


## finishView

### 使い方
```
|finishView=none|
```
### 説明
フルコンボ演出の有無を設定します。  
"none"を指定することでフルコンボ演出を表示せず、通常のコンボ表示を行います。  
コンボ表示も消す場合は、danoni_custom.js等で設定してください。   

## transKeyUse
[ver4.8以降]

### 使い方
```
|transKeyUse=false|
```
### 説明
11keyの譜面を11Lkeyとしてプレイするような、別キーモードを許可するかどうかを指定します。  
指定しない場合は true。  
true: 別キー利用を許可する, false: 別キー利用を許可しない  

## customTitleUse (^1)
[ver2.x以降]

### 使い方
```
|customTitleUse=false|
```
### 説明
タイトル画面の曲名文字の形式を個別に設定するか、デフォルトのものを使用するかを指定します。  
指定しない場合は true。  
true: 個別設定(特に指定しない), false: デフォルトの形式を採用  


## customTitleArrowUse (^1)
[ver2.x以降]

### 使い方
```
|customTitleArrowUse=false|
```
### 説明
タイトル画面の背景矢印を個別に設定するか、デフォルトのものを使用するかを指定します。  
指定しない場合は true。  
true: 個別設定(特に指定しない), false: デフォルトの形式を採用  


## customBackUse (^1)
[ver2.x以降]

### 使い方
```
|customBackUse=false|
```
### 説明
タイトル画面の背景を個別に設定するか、デフォルトのものを使用するかを指定します。  
指定しない場合は true。  
true: 個別設定(特に指定しない), false: デフォルトの形式を採用  


## customBackMainUse (^1)
[ver2.x以降]

### 使い方
```
|customBackMainUse=false|
```
### 説明
タイトル画面の背景を個別に設定するか、デフォルトのものを使用するかを指定します。  
指定しない場合は true。  
customBackUseとは異なり、メイン画面のみに適用されます。  
true: 個別設定(特に指定しない), false: デフォルトの形式を採用  

## customReadyUse (^1)
[ver2.x以降]

### 使い方
```
|customReadyUse=false|
```
### 説明
メイン画面のReady?を個別に設定(もしくは非表示)するか、デフォルトのものを使用するかを指定します。  
指定しない場合は true。  
true: 個別設定(特に指定しない), false: デフォルトの形式を採用  

## titlesize
[ver2.x以降]

### 使い方
```
|titlesize=40|
|titlesize=40,20|
```
### 説明
デフォルトの曲名表示を使用した場合に、曲名のフォントサイズを指定します。  
指定しない場合は、曲名の文字数に合わせて自動でサイズが決定されます。  
ver3.5.0より曲名表示が最大2行となり、カンマ区切りで2行目が指定できるようになりました。  


## titlefont
[ver2.x以降]

### 使い方
```
|titlefont=Century,Meiryo UI|
```
### 説明
デフォルトの曲名表示を使用した場合に、曲名のフォントを指定します。  
カンマ区切りで複数のフォントを指定できます。前に設定したものが優先です。  
指定しない場合は、"メイリオ", sans-serifが自動指定されます。  
なおWebフォントを指定した場合、読込のラグで初回表示のみ、  
Webフォント以外のフォントが表示されます。  
（→ Ver3.2.0以降より、この事象は解消されました。）  


## titlegrd
[ver3.x以降]

### 使い方
※4, 5番目の指定は ver5.1以降
```
|titlegrd=#ff0000,#ff4500,#ffff00,#008000,#00ffff,#0000ff,#800080|
|titlegrd=to top right,#DDDD99,#ffff00|
|titlegrd=45deg,#DDDD99,#ffff00|
|titlegrd=0xffff99,0xffffff|
|titlegrd=180deg,#9999ff,#ffffff$180deg,#ffff66,#888888,#ff9999|
```
### 説明
デフォルトの曲名表示を使用した場合に、  
タイトル文字のグラデーションを設定できます。カンマ区切りでいくつでも指定可能です。  
ver5.1以降は、$区切りで2行目のグラデーションを指定できます。  

指定がない場合は、これまで通りsetColorの1番目・3番目の値が適用されます。  
1つだけ色指定した場合、2つ目の色として#ffffffが自動補完されます。  

グラデーションの方向を変えたい場合は、先頭に「45deg」「to top right」などをつけることで  
変更することができます。  
カラーコード指定が原則です。色名指定も可能ですが、意図しない動きになることがありますのでご注意ください。  
(参考：Pull Request [#223](https://github.com/cwtickle/danoniplus/pull/223) )  

customTitleUseがfalseに設定されているとき、この値は無視されます。  

## titlepos
[ver3.x以降]

### 使い方
```
|titlepos=-5,10|
```
### 説明
デフォルトの曲名表示を使用した場合に、  
タイトル文字の位置をX座標, Y座標の順で調整できます。  
単位はpxです。  
customTitleUseがfalseに設定されているとき、この値は無視されます。  

## titlelineheight
[ver3.x以降]

### 使い方
```
|titlelineheight=50|
```
### 説明
デフォルトの曲名表示を使用した場合で曲名が2行になる場合、行間を指定します。  
デフォルトはタイトル1行目のフォントサイズ+10pxです。  
customTitleUseがfalseに設定されているとき、この値は無視されます。  


## motionUse / shuffleUse / autoPlayUse / gaugeUse
[ver3.x以降]

### 使い方
```
|motionUse=false|
|shuffleUse=false|
|autoPlayUse=false|
|gaugeUse=false|
```
### 説明
設定画面の項目「Motion」「Shuffle」「AutoPlay」「Gauge」を作品の都合上使用させない場合に使用します。  
true: 使用(デフォルト), false: 未使用  

## releaseDate
[ver2.x以降]

### 使い方
```
|releaseDate=2019-01-24|
```
### 説明
指定すると、バージョン名の右に表示。ページ更新日などの用途に利用できます。    


## 補足

(^1) これらの変数を使用する場合、danoni_custom.js (カスタムファイル1つ目)の以下の記述をコメント化する必要があります。  
```javascript
	g_headerObj.customTitleUse = `false`;
	g_headerObj.customTitleArrowUse = `false`;
	g_headerObj.customBackUse = `false`;
	g_headerObj.customBackMainUse = `false`;
	g_headerObj.customReadyUse = `false`;
```
