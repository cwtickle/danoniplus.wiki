# 更新情報 (UpdateInfo-v10)
- 変更点の大きい `v10` について、変更点を随時まとめていきます。
- 現時点開発版のため、今後も構成の見直しが発生する可能性があります。

## 変更ファイル一式
- 多くのファイルで変更があります。ただし、必要なファイルまで上書きしないよう注意してください。

|フォルダ名|状態|変更ファイル名|備考|
|----|----|----|----|
|js|変更|danoni_main.js|本体jsファイル|
|css|変更|danoni_main.css|本体cssファイル|
|img|名称変更|aaShadow.png|アスキーアートの影部分画像|
|img|名称変更|arrow.png|矢印画像|
|img|名称変更|arrowShadow.png|矢印の影部分画像|
|img|名称変更|c.png|しぃ画像|
|img|名称変更|giko.png|ギコ画像|
|img|名称変更|iyo.png|ぃょぅ画像|
|img|名称変更|monar.png|モナー画像|
|img|名称変更|morara.png|モララー画像|
|img|名称変更|onigiri.png|おにぎり画像|
|skin|追加|danoni_skin_default.css|デフォルトスキン|
|skin|追加|danoni_skin_default.js|デフォルトスキン拡張|
|skin|追加|danoni_skin_light.css|白背景スキン|

## ファイル構成
- スキンが実装され、スキン用のフォルダができました。
- danoni_skin_XXX.css (.js) の形で使用します。 XXX の部分はスキン名で、譜面ヘッダーより指定が可能です。

|フォルダ名|ファイル名|必須|役割|
|----|----|----|----|
|skin|danoni_skin_default.css|*|スキン指定が無い場合のデフォルトスキン。<br>v9までのデザインはこのファイルに移行されています。|
|skin|danoni_skin_default.js||デフォルトスキンのjs拡張。フォーマットのみ。<br>無くても動作します。|
|skin|danoni_skin_light.css||白背景スキン。|
|skin|danoni_skin_light.js||白背景スキンのjs拡張。<br>無くても動作するため、同梱していません。|

## スキンの使い方
- スキンをデフォルト以外に設定する場合、作品ページの**Canvasタグを取る**必要があります。  
canvasに対して画像を貼っている場合、注意してください。
```HTML
<div id="canvas-frame" style="width:600px;">
  <!-- Canvasタグは不要
    <canvas id="layer0" width="600" height="500"></canvas>
    <canvas id="layer1" width="600" height="500"></canvas>
   -->
</div>
```

- スキンは譜面ヘッダーの「skinType」より設定を行います。  
「light」と指定した場合は、「skin」フォルダに `danoni_skin_light.css` （、`danoni_skin_light.js`）が必要です。  
jsファイルは拡張のため、任意です。

```
|skinType=light|
```

- そのスキンが特定の作品専用の場合、  
作品ページと同一フォルダにスキンファイル(css, js)を配置させることができます。  
指定するスキン名の前に`(..)`を入れることで、作品ページと同一フォルダにあるスキンファイルを参照します。  
この場合は、作品ページと同じフォルダに `danoni_skin_original.css` があれば良いことになります。
```
|skinType=(..)original|
```

## スキンのカスタマイズ
- スキンは複製して名前を変えれば、カスタマイズすることができます。  
`danoni_skin_default.css`が暗背景、`danoni_skin_light.css`が明背景用です。
- 今後のバージョンアップにより、若干の項目追加が発生する可能性があります。

