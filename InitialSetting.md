# 初期設定ファイルについて
- 作品の共通設定については`danoni_setting.js`で設定することができます。
- グループごとに共通設定を分けることが可能です。詳細は譜面ヘッダー：[settingType](dos-h0056-settingType)をご覧ください。

## 設定可能項目
### 譜面製作者名 (g_presetTuning)
- デフォルトの制作者名に指定する値を設定します。  
下記の譜面製作者URLと合わせて設定しておくと、譜面ヘッダー：[tuning](dos-h0017-tuning)を省略できます。
```javascript
const g_presetTuning = `name`;
```

### 譜面製作者URL (g_presetTuningUrl)
- デフォルトの制作者名URLを設定します。 
```javascript
const g_presetTuningUrl = `https://www.google.co.jp/`;
```

### デフォルトのゲージ設定 (g_presetGauge)
- 未指定時のデフォルトのゲージ設定を指定します。  
譜面ヘッダー：[difData](dos-h0002-difData)や[gaugeX](dos-h0022-gaugeX)が設定されている場合は  
ヘッダー側の設定が優先されます。
- 初期状態では未指定で、この場合はソース本体の初期値が適用されます。
```javascript
const g_presetGauge = {
	//	Border: 70,  // ノルマ制でのボーダーライン、ライフ制にしたい場合は `x` を指定
	//	Recovery: 2, // 回復量
	//	Damage: 7,   // ダメージ量
	//	Init: 25,    // 初期値
};
```

### フリーズアローのデフォルト色セットの利用有無 (g_presetFrzColors)
- フリーズアローの矢印色が未指定の場合、色セットをどこから指定するかを設定します。
- `true`: デフォルト色セットから使用 / `false`: 矢印色(setColor)に合わせて変更 となっており、  
未指定の場合は`true`となります。
- 譜面ヘッダー：[defaultFrzColorUse](dos-h0063-defaultFrzColorUse)にて個別に指定することも可能で、  
ヘッダーが指定された場合はヘッダーの値が優先されます。
```javascript
const g_presetFrzColors = true;
```

### デフォルト以外のゲージ値の初期設定 (g_presetGaugeCustom)
- ゲージ設定の各ゲージ値の初期値を設定別に設定できます。  
`SuddenDeath`は変更すると1ミスFailedにならなくなるため、変更非推奨です。
```javascript
const g_presetGaugeCustom = {
	Easy: {
		Border: 70,
		Recovery: 4,
		Damage: 7,
		Init: 25,
	},
	Hard: {
		Border: `x`,
		Recovery: 1,
		Damage: 50,
		Init: 100,
	},
	NoRecovery: {
		Border: `x`,
		Recovery: 0,
		Damage: 50,
		Init: 100,
	},
	SuddenDeath: {
		Border: `x`,
		Recovery: 0,
		Damage: setVal(g_rootObj.maxLifeVal, C_VAL_MAXLIFE, C_TYP_FLOAT),
		Init: 100,
	},
	Practice: {
		Border: `x`,
		Recovery: 0,
		Damage: 0,
		Init: 50,
	}
};
```