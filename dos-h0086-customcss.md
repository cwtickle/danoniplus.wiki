[← 譜面ヘッダー仕様に戻る](dos_header)
## customcss

### 使い方
```
|customcss=danoni_custom.css,(..)special.css| // 2つ目は作品ページと同じフォルダを参照
```
### 説明
既存のcssファイルとは別に読み込むcssファイルを指定します。  
指定の仕方は「customjs」と同じです。  
デフォルトは「css」フォルダの中のcssファイルを参照します。  
他の譜面ヘッダーと同様、相対パスや同一パス指定(..)に対応しています。

### 関連項目
- [**customjs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) カスタムjsファイルの指定

### 更新履歴

|Version|変更内容|
|----|----|
|[v25.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.3.0)|・初回実装|