[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

# importCssFile
### 概要
- 外部CSSファイルを読み込む関数。
- これを使うと、htmlファイル内に読み込む外部CSSファイルが指定されていなくても  
引数に渡した外部CSSファイルが読み込まれるようになる。
- ただし、この関数を指定した以後で読込を開始するため、基本的に遅延読み込みになる。

### 引数（括弧内はデフォルト値）

|引数|型|必須|指定内容|
|----|----|----|----|
|_href|string|*|外部CSSファイルのURL|
|_func|function||読込完了後に実行する処理|

### 返却値
- なし

### 使用例
```javascript
const randTime = new Date().getTime();
importCssFile(`danoni_skin_special.css?${randTime}`);
```
