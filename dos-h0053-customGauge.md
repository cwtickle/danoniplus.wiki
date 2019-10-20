[← 譜面ヘッダー仕様に戻る](dos_header)
## customGauge
### 使い方
```
|customGauge=Original::F,Normal::V,Escape::V|

|gaugeOriginal=x,4,60,25$x,3,20,25|
|gaugeNormal=50,70,1,25$x,3,25,25|
|gaugeEscape=0,1,50,100$x,5,30,25|
```

### 説明
- [gaugeX](dos-h0022-gaugeX)と合わせて使用します。
- カンマ区切りで、ゲージ設定毎の設定を行います。  
「ゲージ名::回復/ダメージ量設定」の組み合わせで設定します。  
回復/ダメージ量設定は、「F」なら矢印数によらず固定、  
「V」なら矢印数により変動します。  
- ライフ制/ノルマ制の区別は各個別のゲージ設定([gaugeX](dos-h0022-gaugeX))にて行います。  
このため、ノルマ制ながら回復/ダメージ量は固定にするといった設定が可能になります。  

### 補足
- `danoni_setting.js`の`g_presetGaugeCustom`に追加するゲージ設定を記載することで  
どの作品に対してもカスタムゲージを適用できるようになります。

```javascript
// ゲージ設定（デフォルト以外）
const g_presetGaugeCustom = {
	// (省略)
	Escape: {
		Border: 70,
		Recovery: 1,
		Damage: 50,
		Init: 70,
	},
};
```

### バージョン履歴

|Version|変更内容|
|----|----|
|[v9.4.0](../releases/tag/v9.4.0)|初回実装|