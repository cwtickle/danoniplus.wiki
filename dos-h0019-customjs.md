[← 譜面ヘッダー仕様に戻る](dos_header)
## customjs

### 使い方
```
|customjs=danoni_custom.js,danoni_custom-0190.js|
|customjs=danoni_custom.js,(..)special.js|  // 2つ目は作品ページと同じフォルダを参照
```
### 説明
作品別の割り込み処理が行えるcustomのjsファイルを指定します。  
デフォルトは「danoni_custom.js」を読み込みます。  
最大2ファイルをカンマ区切りで指定できます。  


|Version|変更内容|
|----|----|
|[v10.0.0](../releases/tag/v10.0.0)|`(..)`を先頭に指定することで作品ページと同じフォルダを参照するように変更|
|[v1.0.0<br>(v0.40.0)](../releases/tag/v1.0.1)|初回実装|