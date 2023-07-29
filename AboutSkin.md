**[English](https://github.com/cwtickle/danoniplus-docs/wiki/AboutSkin) | Japanese** 

# スキンファイル仕様
- 「skin」フォルダ内にある「danoni_skin_XXX.css」(XXXはスキン名)で設定できる項目の一覧です。
- 設定したスキンは[共通設定ファイル仕様](./dos_setting)や譜面ヘッダー:[skinType](./dos-h0054-skinType)にて設定が可能です。

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b2e01d41-9bca-4766-a7b4-f8bb078318ce" width="50%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/78b896f9-2108-4652-8dd9-e3c3d7b74391" width="50%">

## 設定可能項目一覧
- ver33からはカスタムプロパティ名を直接指定することで変更が可能です。
- 設定属性が「background」の場合は、色指定にグラデーションや画像ファイルが利用できます。

### 背景、タイトル画面
```
|--background=45deg:#333399:#000000:#993333|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/27e41b6c-9df8-40dc-a0de-51d7ec513469" width="50%">

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--background|#divBack|background||
|--title-base|.title_base|color||
|--title-dancing|.settings_Title::first-letter|**background**|v32以前はcolor|
|--title-onigiri|.settings_Title2::first-letter|**background**|v32以前はcolor|
|--title-star|.settings_TitleStar::first-letter|**background**|v32以前はcolor|
|--title-display|.settings_Display::first-letter|**background**|v32以前はcolor|
|--title-siz-x|.settings_Title::first-letter<br>.settings_Title2::first-letter<br>.settings_TitleStar::first-letter<br>.settings_Display::first-letter|font-size||

### 設定画面
```
|--settings-lifeVal-x=#ff6666|
|--settings-fadeinBar-x=#9999ff|
|--settings-bc-gaugeTable=#ffff99:#ff9999 #ffff99:#ff9999|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/64cd7cfc-e7f3-42bf-9468-0abb4f801106" width="70%">

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--settings-difficulty-x|.settings_Difficulty::first-letter|color||
|--settings-speed-x|.settings_Speed::first-letter|color||
|--settings-motion-x|.settings_Motion::first-letter|color||
|--settings-scroll-x|.settings_Reverse::first-letter<br>.settings_Scroll::first-letter|color||
|--settings-shuffle-x|.settings_Shuffle::first-letter|color||
|--settings-autoPlay-x|.settings_AutoPlay::first-letter|color||
|--settings-gauge-x|.settings_Gauge::first-letter|color||
|--settings-adjustment-x|.settings_Adjustment::first-letter|color||
|--settings-fadein-x|.settings_Fadein::first-letter|color||
|--settings-volume-x|.settings_Volume::first-letter|color||
|--settings-appearance-x|.settings_Appearance::first-letter|color||
|--settings-opacity-x|.settings_Opacity::first-letter|color||
|--settings-hitPosition-x|.settings_HitPosition::first-letter|color||
|--settings-difSelector|.settings_DifSelector|background||
|--settings-disabled-x|.settings_Disabled|color||
|--settings-fadeinBar-x|.settings_FadeinBar|color|フェードインの設定文字|
|--settings-lifeVal-x|.settings_lifeVal|color|ゲージ詳細の可変部分|
|--settings-bc-gaugeTable|.settings_gaugeDivCover|border-image|ゲージ詳細の枠色(グラデーション可)|
|--settings-slice-gaugeTable|.settings_gaugeDivCover|border-image|ゲージ詳細の枠の使用範囲(border-image-slice)|
|--settings-border-gaugeTable-x|.settings_gaugeDivCover|border-image|ゲージ詳細の枠色、slice以外の設定|

### キーコンフィグ画面
```
|--keyconfig-defaultkey-x=#ff99cc|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/8edc546a-3fc2-42c7-8e33-689e0a0e1297" width="50%">

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--keyconfig-warning-x|.keyconfig_warning|color||
|--keyconfig-imgType-x|.keyconfig_ConfigType::first-letter|color||
|--keyconfig-colorType-x|.keyconfig_ColorType::first-letter|color||
|--keyconfig-changekey-x|.keyconfig_Changekey|color||
|--keyconfig-defaultkey-x|.keyconfig_Defaultkey|color||

### ステップゾーン
```
|--main-stepKeyDown=#ff9999:#ffff99:#99ffff|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/0549c266-e0e5-4832-a4b0-a36e4fe88bcf" width="50%">

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--main-stepKeyDown|.main_stepKeyDown|background||
|--main-stepDefault|.main_stepDefault|background||
|--main-stepDummy|.main_stepDummy|background||
|--main-stepIi|.main_stepIi|background||
|--main-stepShakin|.main_stepShakin|background||
|--main-stepMatari|.main_stepMatari|background||
|--main-stepShobon|.main_stepShobon|background||
|--main-stepExcessive|.main_stepExcessive|background||
|--main-objStepShadow|.main_objStepShadow|background||
|--main-objFrzShadow|.main_objShadow|background||
|--main-frzHitTop|.main_frzHitTop|background||

### ライフゲージ
```
|--life-failed=#333333:#ff9999|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/aff58f0b-cfb5-4991-9a0c-3008e3dbcb4b" width="50%">

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--life-max|.life_Max|background||
|--life-cleared|.life_Cleared|background||
|--life-failed|.life_Failed|background||
|--life-background|.life_Background|background||
|--life-bg-border|.life_BorderColor|background||
|--life-color-border-x|.life_BorderColor|color||

### 結果画面

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--result-lbl-x|.result_lbl|color||
|--result-style-x|.result_style|color||
|--common-ii|.common_ii|**background**|結果画面の判定表示<br>v32以前はcolor|
|--common-shakin|.common_shakin|**background**|v32以前はcolor|
|--common-matari|.common_matari|**background**|v32以前はcolor|
|--common-shobon|.common_shobon|**background**|v32以前はcolor|
|--common-uwan|.common_uwan|**background**|v32以前はcolor|
|--common-kita|.common_kita|**background**|v32以前はcolor|
|--common-iknai|.common_iknai|**background**|v32以前はcolor|
|--common-combo|.common_combo|**background**|v32以前はcolor|
|--common-score-x|.common_score|color||
|--result-bc-playwindow|.result_PlayDataWindow|border-image|結果画面のプレイ設定表示枠色(グラデーション可)|
|--result-slice-playwindow-x|.result_PlayDataWindow|border-image|結果画面のプレイ設定表示枠の使用範囲(border-image-slice)|
|--result-border-playwindow-x|.result_PlayDataWindow|border-image|結果画面のプレイ設定表示枠色、slice以外の設定|
|--result-score-x|.result_score|color||
|--result-scoreHiBracket-x|.result_scoreHiBlanket|color|ハイスコア差分(括弧)|
|--result-scoreHi-x|.result_scoreHi|color|ハイスコア差分|
|--result-scoreHiPlus-x|.result_scoreHiPlus|color|ハイスコア差分(更新時)|
|--result-allPerfect|.result_AllPerfect|**background**|v32以前はcolor|
|--result-perfect|.result_Perfect|**background**|v32以前はcolor|
|--result-fullCombo|.result_FullCombo|**background**|v32以前はcolor|
|--result-cleared|.result_Cleared|**background**|v32以前はcolor|
|--result-failed|.result_Failed|**background**|v32以前はcolor|
|--result-siz-window-x|.result_Window::first-letter|color||

### ボタン (Click Here用)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-start-x|.button_Start|color||
|--button-bg-start|.button_Start|background||
|--button-colorHover-start-x|.button_Start:hover|color|オンマウス用|
|--button-bgHover-start|.button_Start:hover|background|オンマウス用|

### ボタン (汎用)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-default-x|.button_Default|color||
|--button-bg-default|.button_Default|background||
|--button-colorHover-default-x|.button_Default:hover|color|オンマウス用|
|--button-bgHover-default|.button_Default:hover|background|オンマウス用|

### ボタン (汎用：色指定なし)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-bg-defaultNo|.button_Default_NoColor|background||
|--button-bgHover-defaultNo|.button_Default_NoColor:hover|background|オンマウス用|

### ボタン (設定用ミニボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-mini-x|.button_Mini|color||
|--button-bg-mini|.button_Mini|background||
|--button-colorHover-mini-x|.button_Mini:hover|color|オンマウス用|
|--button-bgHover-mini|.button_Mini:hover|background|オンマウス用|

### ボタン (戻るボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-back-x|.button_Back|color||
|--button-bg-back|.button_Back|background||
|--button-colorHover-back-x|.button_Back:hover|color|オンマウス用|
|--button-bgHover-back|.button_Back:hover|background|オンマウス用|

### ボタン (設定ボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-setting-x|.button_Setting|color||
|--button-bg-setting|.button_Setting|background||
|--button-colorHover-setting-x|.button_Setting:hover|color|オンマウス用|
|--button-bgHover-setting|.button_Setting:hover|background|オンマウス用|

### ボタン (進むボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-next-x|.button_Next|color||
|--button-bg-next|.button_Next|background||
|--button-colorHover-next-x|.button_Next:hover|color|オンマウス用|
|--button-bgHover-next|.button_Next:hover|background|オンマウス用|

### ボタン (リセットボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-reset-x|.button_Reset|color||
|--button-bg-reset|.button_Reset|background||
|--button-colorHover-reset-x|.button_Reset:hover|color|オンマウス用|
|--button-bgHover-reset|.button_Reset:hover|background|オンマウス用|

### ボタン (SNSボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-tweet-x|.button_Tweet|color||
|--button-bg-tweet|.button_Tweet|background||
|--button-colorHover-tweet-x|.button_Tweet:hover|color|オンマウス用|
|--button-bgHover-tweet|.button_Tweet:hover|background|オンマウス用|

### ボタン (ON/OFFボタン)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-off-x|.button_OFF|color||
|--button-border-off-x|.button_OFF|border-color||
|--button-color-on-x|.button_ON|color||
|--button-border-on-x|.button_ON|border-color||

### ボタン (ON/OFFボタン リバース用)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-offRev-x|.button_RevOFF|color||
|--button-border-offRev-x|.button_RevOFF|border-color||
|--button-color-onRev-x|.button_RevON|color||
|--button-border-onRev-x|.button_RevON|border-color||

### ボタン (ON/OFFボタン 無効化ボタン用)

|カスタムプロパティ名|スタイル適用先|設定属性|備考|
|----|----|----|----|
|--button-color-offDisabled-x|.button_DisabledOFF|color||
|--button-border-offDisabled-x|.button_DisabledOFF|border-color||
|--button-color-onDisabled-x|.button_DisabledON|color||
|--button-border-onDisabled-x|.button_DisabledON|border-color||
