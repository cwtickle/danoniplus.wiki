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
// ランク描画
resultWindow.appendChild(
	createDivCss2Label(`lblRank`, rankMark, {
		x: 340, y: 160, w: 70, h: 20, siz: 50, align: C_ALIGN_CENTER,
		color: rankColor, fontFamily: getBasicFont(`"Bookman Old Style"`),
	})
);
```
