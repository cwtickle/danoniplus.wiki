**[English](https://github.com/cwtickle/danoniplus-docs/wiki/QueryParameter) | Japanese** 

| [< 基準ディレクトリ仕様](./AboutBaseDirectory) | **作品URLのクエリパラメーター仕様** | [譜面データ中の特殊文字の取り扱い >](./SpecialCharacters) |

# 作品URLのクエリパラメーター仕様
- URLの後ろに付与するクエリパラメーターの仕様です。
`http://localhost/danoniplus/danoni/dTemplate.html?dos=0001_ThrustUp` のように指定します。

## dos
- 譜面ファイル名を指定します。  
これを指定した場合、作品フォルダの下の「dos」フォルダ配下に  
「譜面ファイル名.txt」という名前の譜面ファイルを準備する必要があります。

## dosDivide
- 譜面データを外部ファイルに設定している場合に、  
譜面毎にファイルを分割するかどうかを設定します。  
分割する場合、譜面ファイル名に「musicscore」が指定されていた場合は、  
1譜面目は「musicscore.txt」、2譜面目は「musicscore2.txt」、  
3譜面目は「musicscore3.txt」、のようにファイルを作成します。

|値|既定|内容|
|----|----|----|
|false|*|譜面ファイルを譜面毎に分割しない|
|true||譜面ファイルを譜面毎に分割する|

## dosLock
- 通常の場合、譜面番号は2譜面目なら「2」、3譜面目なら「3」となりますが、 
ファイル分割しても譜面番号を変えたくない場合にこの設定を有効にすると譜面番号を同一にできます。

|値|既定|内容|
|----|----|----|
|false|*|譜面番号を譜面によって変更する|
|true||譜面番号を常時1で固定する|

## scoreId
- 初回アクセス時、初期表示する譜面の番号（0以上）を指定します。  
1譜面目：0、2譜面目：1, 3譜面目：2, ... のように指定します。  
`dif` と同時に指定した場合は、`scoreId` が優先されます。

## dif
- 初回アクセス時、初期表示する譜面を譜面名で指定します。  
譜面が追加されても指定が変わらないため、難易度表などからのリンクに向いています。  
下記の形式から選択できます。複数の譜面に一致する場合は、表示順で最初に一致した譜面が選択されます。

|形式|例|内容|
|----|----|----|
|キー名|`?dif=11`|キー名が一致する譜面|
|キー名-難易度名|`?dif=11-Normal`|キー名、難易度名が一致する譜面|
|キー名-難易度名-製作者名|`?dif=11-Normal-製作者名`|キー名、難易度名、製作者名が一致する譜面|

- 指定は上記の下の行（より具体的な形式）から優先して照合します。
- キー名はキー数の単位（`k`）を付けずに指定します。カスタムキーの場合は、`11i`、`9A` のようにキー名のみを指定します。
- 難易度名、製作者名にハイフン（`-`）が含まれていても使用できます。
- 一致する譜面が無い場合は、指定が無かった場合と同じ扱いです。
- 選曲モードでは、`musicId` で指定した楽曲に属する譜面のみが対象です。  
`?dif=11-Normal&musicId=2` のように指定します。
- `dif` を指定した場合も、`scoreId` と同様に、選曲モードでは指定した楽曲のみを表示する選曲単品モードになります。
- 譜面名に日本語や記号を含む場合は、ブラウザによってURLエンコードされることがあります。
- リザルト画面の投稿用URLや、譜面明細のハイスコアコピーで出力されるURLは、原則この `dif` 形式で出力されます。  
同じ曲内で一意に特定できる最短の形式（キー名 → キー名-難易度名 → キー名-難易度名-製作者名）が使用され、どの形式でも一意にならない場合のみ `scoreId` で出力されます。

## h
- 初回アクセス時、画面ウィンドウの高さを変更します。  
px単位で、400px～1000pxの間で指定が可能です。  
※譜面ヘッダー「[heightVariable](./dos-h0100-heightVariable)」もしくは共通設定ファイル内の「[g_presetObj.heightVariable](./dos-s0001-makerInfo)」が有効になっている必要があります。

## musicId
- 選曲モード専用。初期表示する楽曲の番号（0以上）を指定します。  
1曲目：0、2曲目：1, 3曲目：2, ... のように指定します。

## debug
- デバッグで使用できる画面を追加します。「true」と指定すると表示されます。

### 関連項目
- [scoreIdOrder](./dos-h0105-scoreIdOrder) 譜面の表示順の設定
- [譜面の作成概要 - その他の設定](HowtoMake#参考その他の設定)

### 更新履歴

|Version|変更内容|
|----|----|
|[v53.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v53.3.1)|・difを追加<br>・リザルト画面の投稿用URL等を、原則difで出力するよう変更|
|[v41.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.0.0)|・musicIdを追加|
|[v40.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.0.0)|・debugを追加|
|[v35.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.0.0)|・h (高さ)を追加|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|・dos, dosDivide, dosLockを追加|
|[v7.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.3.0)|・初回実装 (scoreId)|

| [< 基準ディレクトリ仕様](./AboutBaseDirectory) | **作品URLのクエリパラメーター仕様** | [譜面データ中の特殊文字の取り扱い >](./SpecialCharacters) |
