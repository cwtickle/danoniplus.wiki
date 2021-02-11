[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## createColorObject2
### 概要
  - 座標、サイズ、色情報などを設定した色付きオブジェクト（矢印・フリーズアロー他）を作成する。
  - 従来の関数`createColorObject`で使用できる属性値に加え、CSSに対応した属性名に対応する設定が行える。

### 引数（括弧内はデフォルト値）

|引数|型|必須|指定内容|
|----|----|----|----|
|_id|string|*|色付きオブジェクトのID名|
|_obj|object||`x`:  X座標(0), `y`:  Y座標(0), `w`: 幅(50), `h`: 高さ(50),<br>`background`: オブジェクト色(`''`), `rotate`: オブジェクトの回転量(`''`), <br>`styleName`:オブジェクト名(`''`), `(属性名)`: (属性に対する設定)|
|_classes|...any||CSSクラス名　※複数指定可|

### 使用例
_obj内の要素については未指定の場合、デフォルトの値が適用される。
```javascript

const step = createColorObject2(`step${j}`, {
  rotate: g_workObj.stepRtn[j], styleName: `Step`,
}, g_cssObj.main_stepDefault);
stepRoot.appendChild(step);

frzHit.appendChild(
  createColorObject2(`frzHitTop${j}`, {
    x: -8, y: -8, w: C_ARW_WIDTH + 16, h: C_ARW_WIDTH + 16,
    rotate: g_workObj.arrowRtn[j], styleName: `Shadow`,
  }, g_cssObj.main_frzHitTop)
);
```