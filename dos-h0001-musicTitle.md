**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0001-musicTitle) | Japanese** 


[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [楽曲・譜面情報](dos_header#-楽曲譜面情報)

| [<- releaseDate](dos-h0036-releaseDate) || **musicTitle** | [difData ->](dos-h0002-difData) |

## musicTitle
- 楽曲／楽曲クレジットの設定

### 使い方
```
|musicTitle=プチ・マギエ,Napi,http://mart.kitunebi.com/|
|musicTitle=にじいろクレヨン,四葉かげろう,http://www.kagerow.net/$にじいろクレヨン -DR style mix-,AOiRO_Manbow,http://manbow.org/|
|musicTitle=曲名がとても長い曲<br>テストテストテスト,アーティスト名,http://...|

|musicTitleJa=クレマ,木下たまき,https://...|
|musicTitleEn=Cllema,Kinoshita Tamaki,https://...|

|musicTitle=
Destiny,Silvia,https://cw7.sakura.ne.jp/rdart/?artistId=11,,120-145
Destiny -Precious memories-,,,,145
JEWELS -more brightness mix-<br>(radio edit),Y.W,https://cw7.sakura.ne.jp/rdart/?artistId=2,,190
R176,Cranky,https://cw7.sakura.ne.jp/rdart/?artistId=1,,190
Careless Prince Came Back<br>from the Adventure - Web Style -,ASK,https://cw7.sakura.ne.jp/rdart/?artistId=20,,180
|
```

### 説明
楽曲情報を記述します。  
カンマ区切りで、「曲名」「アーティスト名」「アーティストのサイトURL」を指定します。  
また、ver4.0.0以降は"$"区切り(ver27.5.0以降は改行区切りも可能)で2曲目以降を指定できます。

曲名やアーティスト名にカンマなどの特殊文字があるときは、[譜面データにおける特殊文字の取り扱い](./SpecialCharacters)に従って文字の置き換えが必要です。  
ver34.1.0以降は、カンマ+半角スペースがセットになっている場合に限り、通常のカンマとして扱うようになりました。
下記の例のように曲名だけもしくはアーティスト名だけカンマがある場合は「カンマ+半角スペース」でも問題ないですが、両方ともカンマを含む場合は紛らわしいので、特殊文字(この場合は`*comma*`)を当てることをお勧めします。
```
|musicTitle=Hello*comma* world,artistA| // 特殊文字を使う例
|musicTitle=Hello, world,artistA| // カンマ+半角スペースで特殊文字を使わない例
-> 曲名: Hello, world / アーティスト名: artistA
```

#### 言語別設定 (ver29.1.0以降)

|通常設定|言語別設定(Ja)|言語別設定(En)|
|----|----|----|
|musicTitle|musicTitle**Ja**|musicTitle**En**|

|番号|設定例|内容|既定値|
|----|----|----|----|
|1|にじいろクレヨン|曲名を指定。タイトルの曲名もここで指定します。<br>※ver3.5.0以降、途中に&lt;br&gt;などをつけることで2行に分けることができます。|MusicName|
|2|四葉かげろう|アーティスト名|ArtistName|
|3|https://github.com/|アーティストのサイトURL||
|4||曲名を指定します。<br>[musicNo](dos-h0012-musicNo)に`0`(1曲目)が指定されたときのみ使用可能な項目です。<br>タイトル表示で表示する曲名と1曲目の曲名の表示を分けたい場合に指定します。<br>ここで指定した曲名は、タイトル画面の表示以外で優先的に使用します。||
|5|180|楽曲のBPM|----|

項目1, 4の曲名の改行タグについては、1行で表示した場合によってタグが異なります。

#### 半角スペースで置換するケース（従来の方法。&lt;br&gt;で折り返す）
```
|musicTitle=曲名が長い曲<br>半角スペース入り,アーティスト,http://|
```
- 1行にすると「曲名が長い曲_半角スペース入り」("_" は半角スペース)と表記。

#### 半角スペースで置換しないケース（&lt;nbr&gt;で折り返す）
```
|musicTitle=曲名が長い曲<nbr>半角スペース抜き,アーティスト,http://|
```
- 1行にすると「曲名が長い曲半角スペース抜き」と表記。

#### 全角スペースで置換するケース (&lt;dbr&gt;で折り返す)
```
|musicTitle=曲名が長い曲<dbr>全角スペース入り,アーティスト,http://|
```
- 1行にすると「曲名が長い曲＿全角スペース入り」("＿" は全角スペース)と表記。

### 使用例
```
|musicTitle=Careless Prince Came Back<br>from the Adventure - Web Style -,ASK,https://cw7.sakura.ne.jp/rdart/?artistId=20|
```
![dos-h0001-01.png](./wiki/dos-h0001-01.png)

### 関連項目
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) 譜面情報 
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) 楽曲ファイル名
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) 楽曲ファイルと譜面の対応付け
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) 楽曲ファイルの格納先
- [**customTitleUse**](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) タイトルの曲名文字
- [**titleSize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) 文字サイズ
- [**titleFont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) フォント
- [譜面データにおける特殊文字の取り扱い](./SpecialCharacters)

### 更新履歴

|Version|変更内容|
|----|----|
|[v41.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.0.0)|・5番目の項目としてBPM項目を追加|
|[v34.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v34.1.0)|・カンマ＋半角スペースの組合せで曲名・アーティスト名のみ区切り文字としてではなく通常のカンマが使えるよう変更|
|[v29.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.1.0)|・言語別の設定に対応|
|[v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0)|・$区切りの代替として改行区切りに対応|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|・曲名（複数行）を1行で表示する場合に<br>　間を空白で埋めない（全角で埋める）設定を追加|
|[v4.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.0.0)|・"$"区切りで2曲目以降を指定できるように変更<br>・4番目の項目を追加|
|[v3.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.5.0)|・曲名指定部分に&lt;br&gt;を入れることで<br>　タイトル・結果画面の曲名表示を2行にできるように変更|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|・初回実装|

| [<- releaseDate](dos-h0036-releaseDate) || **musicTitle** | [difData ->](dos-h0002-difData) |
