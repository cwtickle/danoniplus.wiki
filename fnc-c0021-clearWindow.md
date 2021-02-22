[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

# clearWindow
### 概要
- 現在表示されている画面をクリアする関数。
- 厳密には、id:`divRoot`配下のオブジェクトを全て削除し、  
`document.onkeyup`, `document.onKeyDown`が指定されていた場合、初期化する。
- 基本、画面系の処理の先頭に記載しているため独自画面を生成するとき以外は個別に指定する必要はない。
- 背景を整備する`drawDefaultBackImage()`とセットで使うことが多い。

### 引数（括弧内はデフォルト値）
- なし

### 返却値
- なし

### 使用例
```javascript
function optionInit() {
    clearWindow();
    drawDefaultBackImage(``);
    // 省略
}
```
