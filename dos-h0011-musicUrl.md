**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0011-musicUrl) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [楽曲・譜面情報](dos_header#-楽曲譜面情報)

| [<- dosNo](dos-h0098-dosNo) | **musicUrl** | [musicNo ->](dos-h0012-musicNo) |

## musicUrl
- 楽曲ファイル名の設定

### 使い方
```
|musicUrl=PetitMagie.mp3|
|musicUrl=PetitMagie.js|
|musicUrl=rainbow.mp3$rainbow2.js|
|musicUrl=(..)PetitMagie.mp3|  // 作品ページと同じフォルダを参照

|musicUrl=
0001_rainbow.mp3,0:50-1:00
0002_destiny.ogg,1:12-1:40
0003_J219.js
|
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
- [ダンおに曲データjs化ツール](https://suzme.github.io/danoni-base64/)  ( [GitHub](https://github.com/suzme/danoni-base64) )  
  - 音楽データを上記の指定フォーマットに変換し、そのまま使うことができます。
- https://tool-taro.com/base64_encode_binary/  
- https://www.vector.co.jp/soft/win95/util/se128122.html  

### 補足
ver4.0.0以降、"$"区切り(ver27.5.0以降は改行区切りも可能)で複数曲指定できるようになりました。  
musicTitleの"$"区切り、musicNoの番号と連動します。

選曲モード（packageNameを設定している）時はカンマで繋いでBGMを流す区間指定ができます。
`x:xx-x:xx`の形式で指定。デフォルトは`0:00-0:20`で、開始時間だけ指定した場合は自動的に開始時間から20秒間に設定されます。

### 関連項目
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) 楽曲／楽曲クレジット
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) 譜面情報 
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) 楽曲ファイルと譜面の対応付け
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) 楽曲ファイルの格納先
- [**playbackRate**](dos-h0010-playbackRate) [:pencil:](dos-h0010-playbackRate/_edit) 楽曲再生速度（主にテストプレイ用）

### 更新履歴

|Version|変更内容|
|----|----|
|[v42.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v42.1.1)|・音楽データのカレントパス指定時の基準ディレクトリを、他のJS/CSSファイル同様に厳密に取得するよう変更|
|[v41.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.2.0)|・選曲モードのBGMの区間指定に対応（カンマ区切りの2要素目）|
|[v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0)|・$区切りの代替として改行区切りに対応|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|・`(..)`を先頭に指定することで作品ページと同じフォルダを参照するように変更|
|[v4.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.0.0)|・"$"区切りで複数曲指定できるように変更|
|[v1.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.7.0)|・base64変換したmp3データ(jsファイル)を指定できるように変更|
|[v1.0.0<br>(v0.40.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|・初回実装|

| [<- dosNo](dos-h0098-dosNo) | **musicUrl** | [musicNo ->](dos-h0012-musicNo) |