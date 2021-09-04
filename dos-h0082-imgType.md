[← 譜面ヘッダー仕様に戻る](dos_header)
## imgType

### 使い方
```
|imgType=classic,png|
|imgType=classic,png$classic-thin,png|
```
### 説明
[共通設定ファイル設定](dos_setting)の[デフォルト画像セットの設定](dos_setting#デフォルト画像セットの設定-g_presetimageset)の作品別設定版です。  
デフォルトで指定する矢印・フリーズアロー等の基本画像を変更できます。  
[img]フォルダ内にサブフォルダを作成し、そこに画像一式を格納してから使用します。  

ver23.0.0より $区切りによる複数指定に対応しました。

|番号|設定例|内容|
|----|----|----|
|1|classic|使用する画像セットのサブフォルダ名。<br>デフォルトは`空白`(imgフォルダ直下の画像を使用)|
|2|png|使用する画像セットの拡張子。デフォルトはsvg形式。| 

### 関連項目
- [共通設定ファイル設定](dos_setting)
- [色付きオブジェクト仕様](AboutColorObject)

### 更新履歴

|Version|変更内容|
|----|----|
|[v23.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.0.0)|・$区切りによる複数指定に対応|
|[v22.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v22.5.1)|・初回実装|