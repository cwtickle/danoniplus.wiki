
[^ Tips Indexに戻る](./tips-index)

| < [プレイ画面外のテキスト入力を有効にする](./tips-0017-external-input) | **ゲージ名重複回避方法** ||

# ゲージ名重複回避方法

- Original, Light, Normal, Easyゲージは内部的に特殊なゲージです。
- これをカスタムゲージとして利用する場合、組合せによっては想定した動きにならないことがあります。

## 方法

- ゲージ名にOriginal, Light, Normal, Easyを使わないようにして、customGaugeの3番目の値（別名）に指定します。
```
// ゲージの頭に「My」など一意になるゲージ名をつける
|customGauge=MyOriginal::V::Original,MyNormal::F::Normal,MyLight::V::Light,MyEasy::F::Easy|
|gaugeMyOriginal=...|
|gaugeMyNormal=...|
|gaugeMyLight=...|
|gaugeMyEasy=...|
```

## ページ作成者
- ティックル

[^ Tips Indexに戻る](./tips-index)

| < [プレイ画面外のテキスト入力を有効にする](./tips-0017-external-input) | **ゲージ名重複回避方法** ||