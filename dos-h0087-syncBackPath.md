[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [カスタムデータの取込](dos_header#-カスタムデータの取込)

| [<- baseBright](dos-h0081-baseBright) | **syncBackPath** || [customTitleUse ->](dos-h0025-customTitleUse) |

## syncBackPath

### 使い方
```
|syncBackPath=true|
```

### 説明
背景・マスクモーションで指定する画像パスを、customjsやskinTypeで指定しているようなカレントディレクトリ指定を有効化するかどうかを指定します。  
指定すると、カレントディレクトリの基準が常に /danoniplus/js/ になるため、フォルダを移動してもdanoni_main.jsのパスを正しく設定しておけば背景・マスクモーションで指定する画像パスを見直す必要が無くなります。  
自身の作品のパスを指定したい場合、カレント指定`(..)`が使えます。

|値|既定|内容|
|----|----|----|
|false|*|カレントディレクトリ指定を使用しない（基準フォルダは作品ページがあるフォルダ）|
|true||カレントディレクトリ指定を使用する（基準フォルダを /danoniplus/js/ にする）|

### 関連項目
- [共通設定ファイル仕様](dos_setting)
- [**customjs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) カスタムjsファイルの指定
- [**skinType**](dos-h0054-skinType) [:pencil:](dos-h0054-skinType/_edit) スキン設定

### 更新履歴

|Version|変更内容|
|----|----|
|[v25.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.0.0)|・初回実装|

| [<- baseBright](dos-h0081-baseBright) | **syncBackPath** || [customTitleUse ->](dos-h0025-customTitleUse) |