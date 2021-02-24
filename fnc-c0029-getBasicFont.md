[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

# getBasicFont
### 概要
- 引数に渡された文字列をクリップボードへコピーする関数。

### 引数（括弧内はデフォルト値）

|引数|型|必須|指定内容|
|----|----|----|----|
|_priorityFont|string||優先フォント名|

### 返却値
- フォント名の優先順位リスト (Font-Familyの書式)

### 使用例
```javascript
console.log(getBasicFont(`"Century"`)); // "Century", "Meiryo UI", sans-serif
console.log(getBasicFont(`"メイリオ", "游ゴシック"`)); // "メイリオ", "游ゴシック", "Meiryo UI", sans-serif
```
