[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## createDivCss2Label
### 概要
  - 座標、サイズ、フォントなどを設定したラベル用div要素を作成する。
  - 従来の関数`createDivCssLabel`で使用できる属性値に加え、CSSに対応した属性名に対応する設定が行える。

### 引数（括弧内はデフォルト値）

|引数|型|必須|指定内容|
|----|----|----|----|
|_id|string|*|ラベルのID名|
|_text|string|*|表示する文字列|
|_obj|object||`x`:  X座標(0), `y`:  Y座標(0), `w`: 幅(210), `h`: 高さ(23),<br>`siz`: フォントサイズ(17), `align`: 文字位置(中央寄せ), <br>`(属性名)`: (属性に対する設定)|
|_classes|...any||CSSクラス名　※複数指定可|

### 返却値
- この関数で作成したラベルdiv要素

### 使用例
```javascript
createDivCss2Label(`lblComment`, tmpComment, {
    x: 0, y: 70, w: g_sWidth, h: g_sHeight - 180, siz: C_SIZ_DIFSELECTOR, align: C_ALIGN_LEFT,
    overflow: `auto`, background: `#222222`, color: `#cccccc`, display: C_DIS_NONE,
});
```
上記記述と同じ定義を旧関数で行った場合：
```javascript
const lblComment = createDivCssLabel(`lblComment`, 0, 70, g_sWidth, g_sHeight - 180, C_SIZ_DIFSELECTOR, tmpComment);
lblComment.style.textAlign = C_ALIGN_LEFT;
lblComment.style.overflow = `auto`;
lblComment.style.background = `#222222`;
lblComment.style.color = `#cccccc`;
lblComment.style.display = C_DIS_NONE;
```