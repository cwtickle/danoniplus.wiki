# 色付きオブジェクト仕様
- 色付きオブジェクトとは、Dancing☆Onigiri (CW Edition)の表示で使用している  
基本的な画像群のことです。通常、これに色を付けて表示します。  
<img src="./wiki/colorobject1.png" width="40%">

- 色付きオブジェクトの生成仕様については[`createColorObject2`関数](fnc-c0003-createColorObject2)の項目を参照ください。

## 色付きオブジェクト追加方法
- 色付きオブジェクトが追加できるのは、  
現状矢印・おにぎりなどステップゾーンで利用している画像のみです。

### 1.サーバ上の場合
- danoni_setting.js の g_presetCustomImageListへ登録が必要です。  
ここでは、`ball`という名前の色付きオブジェクトを追加する例を示します。
```javascript
const g_presetCustomImageList = [`ball`];
```
- ここに例えば「ball」という名前の画像を追加する場合、  
次の名前の画像データを用意する必要があります。  
「img」フォルダ直下に置いてください。
[imgType](dos-h0082-imgType)を指定している場合は、imgTypeで指定したサブフォルダ配下にも置くようにしてください。

|画像名|用途|
|----|----|
|ball.svg(png)|ステップゾーン、単発ノート|
|ball**Shadow**.svg(png)|ステップゾーン、単発ノートの影部分|
|ball**StepHit**.svg(png)|ステップゾーンヒット時のオブジェクト|

- なお、拡張子については danoni_setting.js の `g_presetOverrideExtension`の値に従います。  
未指定の場合は、`svg`形式の画像を用意する必要があります。

### 2. ローカル・ファイル直接起動の場合
- ローカル（ファイル直接起動）の場合、1の方法では画像が表示されません。
どうしてもファイル直接起動時でも画像を表示させたい場合は、
`danoni_localbinary.js`内の「loadBinary()」関数の追記が必要です。

#### svgファイルの挿入例（上記で`ball`を追加した場合）
```javascript
function loadBinary() {
    if (location.href.match(`^file`)) {
        // 省略
        C_IMG_LIFEBORDER = `data:image/svg+xml,${encodeURIComponent('<svg id="borderline" data-name="borderline" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 160"><path d="M400,160H80L0,80,80.8,0H400Z"/></svg>')}`;
        // ここに追加
        g_imgObj.ball = `data:image/svg+xml,${encodeURIComponent('/*ここにsvg本体コード（単発ノート用）を入れる*/')}`;
        g_imgObj.ballShadow = `data:image/svg+xml,${encodeURIComponent('/*ここにsvg本体コード（単発ノート影用）を入れる*/')}`;
        g_imgObj.ballStep = `data:image/svg+xml,${encodeURIComponent('/*ここにsvg本体コード（ステップゾーン用）を入れる*/')}`;
        g_imgObj.ballStepHit = `data:image/svg+xml,${encodeURIComponent('/*ここにsvg本体コード（ステップヒット時オブジェクト）を入れる*/')}`;
    }
}
```

## 更新履歴

|Version|変更内容|
|----|----|
|[v22.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v22.5.1)|・初期実装|
