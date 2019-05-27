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
