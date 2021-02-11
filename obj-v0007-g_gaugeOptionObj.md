[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_gaugeOptionObj

### 概要
- ゲージ設定の初期値を管理するオブジェクト。   
譜面ヘッダーで指定するゲージの値に合わせて、`headerConvert ()`にて設定する。  
なおここで設定する値は基準値であり、danoni_setting.js や 譜面ヘッダーの値とマージされて決定される。
```javascript
g_gaugeOptionObj = {
	survival: [`Original`, `Light`, `NoRecovery`, `SuddenDeath`, `Practice`],
	border: [`Normal`, `Easy`, `Hard`, `SuddenDeath`],
	custom: [],

	initSurvival: [25, 25, 100, 100, 50],
	rcvSurvival: [6, 6, 0, 0, 0],
	dmgSurvival: [40, 20, 50, obj.maxLifeVal, 0],
	typeSurvival: [C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL],
	varSurvival: [C_FLG_OFF, C_FLG_OFF, C_FLG_OFF, C_FLG_OFF, C_FLG_OFF],
	clearSurvival: [0, 0, 0, 0, 0],

	initBorder: [25, 25, 100, 100],
	rcvBorder: [2, 2, 1, 0],
	dmgBorder: [7, 4, 50, obj.maxLifeVal],
	typeBorder: [C_LFE_BORDER, C_LFE_BORDER, C_LFE_BORDER, C_LFE_SURVIVAL],
	varBorder: [C_FLG_ON, C_FLG_ON, C_FLG_ON, C_FLG_OFF],
	clearBorder: [70, 70, 0, 0],

	varCustom: [],
};
```

### 生成タイミング
- `headerConvert ()`呼び出し時

### プロパティ
#### ライフ制/ノルマ制/カスタムのゲージ設定種別
- survival (array)
- border (array)
- custom (array)

#### 初期ライフ値、回復量、ダメージ量
- initSurvival (array)
- initBorder (array)
- rcvSurvival (array)
- rcvBorder (array)
- dmgSurvival (array)
- dmgBorder (array)

#### ライフ制/ノルマ制の設定別の区分
- typeSurvival (array)
- typeBorder (array)

#### 回復・ダメージ量を矢印数依存とするかどうかの設定
- varSurvival (array)
- varBorder (array)
- varCustom (array)

#### クリアするためのボーダーライン
- clearSurvival (array)
- clearBorder (array)