# How to make charts overview
[<- Menu Title](Sidebar-En)

## Preparation
- DancingOnigiri(CW Edition) Source  
([Releases](https://github.com/cwtickle/danoniplus/releases) in Github, or download from `git clone`)
  - When downloading from "Releases", press "Source code (zip)" to download a complete set.
- DancingOnigiri Editor　* Download either
  - [Cross Walker](http://cw7.sakura.ne.jp/)   
-> [Tools]   
　-> Dancing Onigiri Editor (Ver3.6.0 or later)
  - [Kibuntenkan ni RPG](http://www.kt-rpg.sakura.ne.jp/)  
-> [Tools]   
　-> editor200.lzh (5, 7, 7i, 9, 11keys) or nkeyeditor.lzh (Others keys)  
    - If you want to use "Kibuntenkan ni RPG" editor, please download and replace the template file [here](https://cw7.sakura.ne.jp/gift/editorFuji_templateHTML5.zip).  
- Text editor (You can use an easy-to-use one. The following is recommended.)  
  - [Sakura Editor](https://sakura-editor.github.io/) : for HTML, CSS  
  - [Visual Studio Code](https://code.visualstudio.com/) : from HTML, CSS, JavaScript  

## Overview of creating charts

1. Save the source set to any folder.  
2. Use [danoni/danoni0.html] as a reference to create a html base.  
At a minimum, the following description is required. (Copy and paste available)    
Place the save destination in the [danoni] folder or any folder in the same hierarchy.  
Detailed settings are possible in the charts header.  
See [Score Header Specification](dos_header-En) for details.  
```html
<!DOCTYPE html>
<html>
  <head>
    <!--// Character code specification (specify html character code such as Shift_jis, UTF-8) //-->
    <meta http-equiv="Content-Type" content="text/html;charset=shift_jis">

    <!--// Usage definition of Javascript and CSS //-->
    <meta http-equiv="Content-Script-Type" content="text/javascript">
    <meta http-equiv="Content-Style-Type" content="text/css">

    <!--// Javascript and CSS files used by DanOni. You can also specify another CSS file for this page. The following are required. //-->
    <script src="../js/danoni_main.js" charset="UTF-8"></script>
    <link rel="stylesheet" type="text/css" href="../css/danoni_main.css">

  </head>
  <body>
    <!--//
      The chart data itself. At a minimum, the following description is required.  
      The bracketed part and http://~ must be changed to the actual address.  
        musicTitle: Music information
        difData: Chart information (Specify in order of number of keys, chart name, initial speed.
                 You can specify multiple charts with $ separator.)
        musicUrl: Specify the music file name to be stored in the [music] folder.
        tuning: Maker information
    //-->
    <input type="hidden" name="dos" id="dos" value='

|musicTitle=(Music name),(Artist name),http://www.google.co.jp/|
|difData=5,Normal,3.5$5,Hard,3.5|
|setColor=#99ffff,#ffff33,#ffffff,#ff0066,#ff9966|
|frzColor=#66ffff,#6666ff,#ffff66,#ffff66|
|startFrame=0|
|musicUrl=nosound.mp3|

|left_data=200|down_data=|up_data=|right_data=|space_data=300|

|tuning=(Maker name),http://www.google.co.jp/|

    '>
    <!--// Dancing☆Onigiri(CW Edition) itself。The width value can be changed. 500px or more recommended. //-->
    <div id="canvas-frame" style="width:500px;margin:auto;">
      <canvas id="layer0" width="500" height="500"></canvas>
      <canvas id="layer1" width="500" height="500"></canvas>
    </div>
  </body>
</html>
```

3. Place the music file in the [music] folder.  
Replace the description of |musicUrl=nosound.mp3| in the html file described in 2.   
with the name of the saved music file.  

4. Open the created html file and check that the screen is displayed.  
Also, go to [Click Here!]-> [Play] and check that the specified music file is loaded.  

5. 準備物の[Dancing☆Onigiriエディター]を開いて、譜面を作成します。  
   - 作り方はエディター内のヘルプを参照してください。[こことか。](http://cw7.sakura.ne.jp/gift/editor/editorhelp.html)  
   - Flash版を作ったことがある方は、この手順は全く同じです。  
   - 手順にある「dos.txt」は、上記の譜面データ本体に相当します。  
swfファイルはFlash版のみの話なので、上記のhtmlファイルがあればOKです。  

6. 作成した譜面データを、2. で作成したhtmlファイル内の下記の部分と置き換えます。  
```
|left_data=300|down_data=|up_data=|right_data=|space_data=200|
```

7. htmlファイルを保存して、楽曲・譜面が流れるか確認してください。  
タイミングはエディターを使って適宜調整してみてください。  

## 譜面データを外部ファイルで記述する場合 (ver2.5.0以降)
記述方法が異なるだけで、変数等は同じです。  
上の方法との組み合わせも可能です。

```html
<!DOCTYPE html>
<html>
  <head>
    <!--// 文字コードの指定(Shift_jis, UTF-8など、htmlの文字コードを指定) //-->
    <meta http-equiv="Content-Type" content="text/html;charset=shift_jis">

    <!--// Javascript, CSSの利用定義 //-->
    <meta http-equiv="Content-Script-Type" content="text/javascript">
    <meta http-equiv="Content-Style-Type" content="text/css">

    <!--// Dan☆Oniで使用するJavascript, CSSファイル。このページ用の別CSSファイル等も指定できる。下記は必須。 //-->
    <script src="../js/danoni_main.js" charset="UTF-8"></script>
    <link rel="stylesheet" type="text/css" href="../css/danoni_main.css">

  </head>
  <body>
    <!--// 譜面データ本体を別ファイルに記載する場合の記述 //-->
    <input type="hidden" name="externalDos" id="externalDos" value="dos1.txt">
    <!--// 譜面ファイルの文字コード設定。ページと譜面ファイル双方が同じ文字コードなら不要 //-->
    <input type="hidden" name="externalDosCharset" id="externalDosCharset" value="Shift_JIS">
    <!--// Dancing☆Onigiri(CW Edition)本体。widthの値は変更可能。500px以上推奨。 //-->
    <div id="canvas-frame" style="width:500px;margin:auto;">
      <canvas id="layer0" width="500" height="500"></canvas>
      <canvas id="layer1" width="500" height="500"></canvas>
    </div>
  </body>
</html>
```

外部ファイル(この場合はdos1.txt)の中身  
（上下2行ずつの文字は必須）
```javascript
function externalDosInit() {   /* 必須行 */
  g_externalDos = `            /* 必須行 */

|musicTitle=(曲名),(アーティスト名),http://www.google.co.jp/|
|difData=5,Normal,3.5$5,Hard,3.5|
|setColor=#99ffff,#ffff33,#ffffff,#ff0066,#ff9966|
|frzColor=#66ffff,#6666ff,#ffff66,#ffff66|
|startFrame=0|
|musicUrl=nosound.mp3|

|left_data=200|down_data=|up_data=|right_data=|space_data=300|

|tuning=(製作者名),http://www.google.co.jp/|

  `;                           /* 必須行 */
}                              /* 必須行 */
```

### (補足)FUJIさんエディターを使って外部譜面ファイルを作成する場合
- 以下のように設定しておくことで、テキストファイルへ直接譜面データを出力できます。

#### ヘッダ部
```javascript
function externalDosInit() {
  g_externalDos = `

|musicTitle=(曲名),(アーティスト名),http://www.google.co.jp/|
|difData=5,Normal,3.5$5,Hard,3.5|
|setColor=#99ffff,#ffff33,#ffffff,#ff0066,#ff9966|
|frzColor=#66ffff,#6666ff,#ffff66,#ffff66|
|startFrame=0|
|musicUrl=nosound.mp3|
```
#### フッタ部
- 後ろに `&tuning=NAME`が入るため、jsエラーを防ぐために最後に `//`を入れます。
```javascript
|
`;
}//
```