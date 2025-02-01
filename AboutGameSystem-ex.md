

# ゲーム画面の説明（拡張設定）

- 主要機能については [ゲーム画面の説明](./AboutGameSystem) をご覧ください。
- このページでは、v39から使用できる「Ex-Settings」について説明します。

## Ex-Settings (拡張設定)

<img src="https://github.com/user-attachments/assets/e400e4e7-9208-4bd0-84f4-27d22be2d54d" width="70%">


### PlayWindow
- ステップゾーン及び矢印の位置を全体的に回転する設定です。
- 無効化する場合の設定：`playWindowUse=false` （もしくは `g_presetObj.settingUse.playWindow`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|Default|デフォルト。回転等の設定は行いません。|
|Stairs /<br>R-Stairs|ステップゾーン・矢印が階段状になるように表示します。|
|Slope /<br>R-Slope|ステップゾーン・矢印がStairs / R-Stairsより急になるように表示します。<br>※heightVariable（高さ可変設定）が有効の場合のみ指定できます。|
|Distorted /<br>R-Distorted|ステップゾーン・矢印が歪んだ状態で表示します。|
|SideScroll /<br>R-SideScroll|矢印が横スクロールで流れてきます。<br>※heightVariable（高さ可変設定）が有効の場合のみ指定できます。|

<img src="https://github.com/user-attachments/assets/48fd0ede-b0ca-493a-9c4c-9ce6e4d511e5" width="45%"><img src="https://github.com/user-attachments/assets/af340c0b-aa2b-4aee-adce-4e6ff8b62419" width="45%">

### StepArea
- ステップゾーンの位置を変更します。
- 無効化する場合の設定：`stepAreaUse=false` （もしくは `g_presetObj.settingUse.stepArea`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|Default|デフォルト。何もしません。|
|Halfway|ステップゾーンが中央に並び、表示範囲が半分になります。<br>※上下スクロールがあるキーの場合は、<br>　強制的にステップゾーンがFlatに変わります。|
|Mismatched /<br>R-Mismatched|スクロールの向きが上下で異なる方向に流れます。<br>※Appearanceの「Hidden+」「Sudden+」の<br>　フィルター線がずれるようになります。|

<img src="https://github.com/user-attachments/assets/6dd10f0d-d797-4549-89ad-7230e5b3cb3e" width="45%"><img src="https://github.com/user-attachments/assets/2acbb2a6-c22d-40fd-863c-78ef4ffc7d06" width="45%">

### FrzReturn
- フリーズアロー到達時もしくは矢印の回復判定が100の倍数に達するごとに、
X/Y/Z軸のいずれかに360度回転します。
- 無効化する場合の設定：`frzReturnUse=false` （もしくは `g_presetObj.settingUse.frzReturn`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|X-Axis|条件合致時にX軸回転します。|
|Y-Axis|条件合致時にY軸回転します。|
|Z-Axis|条件合致時にZ軸回転します。|
|Random|条件合致時にX軸/Y軸/Z軸のいずれかにランダムに回転します。|
|XY-Axis|条件合致時にX-Y軸回転します。|
|XZ-Axis|条件合致時にX-Z軸回転します。|
|XY-Axis|条件合致時にY-Z軸回転します。|
|Random+|条件合致時にX軸/Y軸/Z軸/X-Y軸/X-Z軸/Y-Z軸のいずれかにランダムに回転します。|

<img src="https://github.com/user-attachments/assets/5651a637-c88f-40af-a4a4-b6c43b579b86" width="45%"><img src="https://github.com/user-attachments/assets/53a6dc09-b643-48e8-aa69-b735ce417b10" width="45%">

### Shaking
- ステップゾーン及び矢印、画面全体を揺らす設定です。
- 無効化する場合の設定：`shakingUse=false` （もしくは `g_presetObj.settingUse.shaking`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|Horizontal|ステップゾーン及び矢印を左右に揺らします。|
|Vertical|ステップゾーン及び矢印を上下に揺らします。|
|Drunk|画面全体を上下左右にランダムに揺らします。|

<img src="https://github.com/user-attachments/assets/356b4eb6-41ba-43e9-a176-8c729c2c67cc" width="45%">

### Effect
- 矢印・フリーズアローにエフェクトをかけます。
※矢印・フリーズアローモーションが設定されている場合は、設定してもOFFに戻されます。
※この設定を有効にした場合、DisplayのArrowEffect設定が強制的にONに変わります。
- 無効化する場合の設定：`effectUse=false` （もしくは `g_presetObj.settingUse.effect`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|Dizzy|矢印とフリーズアローの矢印部分がZ軸回転します。|
|Spin|矢印とフリーズアローの矢印部分がY軸回転します。|
|Wave|矢印とフリーズアローが左右に揺れながら移動します。|
|Storm|矢印とフリーズアローが左右に激しく揺れ、回転しながら移動します。|
|Blinking|矢印とフリーズアローが点滅します。|
|Squids|矢印とフリーズアローが伸縮しながら移動します。|

<img src="https://github.com/user-attachments/assets/c19ea05b-8dd6-49fe-afd6-d1ec6302aeec" width="45%"><img src="https://github.com/user-attachments/assets/07773aa6-0938-4bcd-9adc-12956a88c5f0" width="45%">

### Camoufrage
- 矢印・フリーズアローの見た目が他の矢印・フリーズアローの色／形状に擬態します。
- 無効化する場合の設定：`camoufrageUse=false` （もしくは `g_presetObj.settingUse.camoufrage`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|Color|矢印とフリーズアローの色が他のものに擬態します。|
|Arrow|矢印とフリーズアローの矢印形状が他のものに擬態します。<br>※ImgTypeが「Note」の場合は自動で「OFF」になります。|
|ALL|矢印とフリーズアローの色・矢印形状の両方が他のものに擬態します。<br>※ImgTypeが「Note」の場合は自動で「Color」になります。|

<img src="https://github.com/user-attachments/assets/63c6092f-9f65-4c5d-9cf0-904256e83f9b" width="45%">

### Swapping
- ステップゾーンの位置をグループ単位で入れ替えます。
- 無効化する場合の設定：`swappingUse=false` （もしくは `g_presetObj.settingUse.swapping`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|Mirror|ステップゾーンの位置がグループ単位で反転して表示されます。|
|X-Mirror|ステップゾーンの位置の中央部のみグループ単位で反転して表示します。<br>5keyの場合、いわゆる「OldStyle」と同じになります。|

<img src="https://github.com/user-attachments/assets/ae701662-193e-4b2e-9728-5a1116502f3a" width="45%">

### JudgRange
- 判定の許容範囲を設定します。
- 無効化する場合の設定：`judgRangeUse=false` （もしくは `g_presetObj.settingUse.judgRange`）
- デフォルトは`g_judgObj`で設定したものが反映されます。
- 設定別にすべて書き換えたい場合、`g_judgRanges`にて設定別の変更が可能です。（後述）

|種類<br>Paramater|内容<br>Description|
|----|----|
|Normal|デフォルトの判定範囲です。|
|Narrow|シャキン、マターリの判定範囲がNormalより狭い判定範囲です。|
|Hard|Normalより全体的に厳しい判定範囲です。|
|ExHard|Hardより全体的に厳しい判定範囲です。|

### AutoRetry
- ミスやマターリを出したときに自動でリトライを行う設定です。
- 無効化する場合の設定：`autoRetryUse=false` （もしくは `g_presetObj.settingUse.autoRetry`）

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|デフォルト。何もしません。|
|Miss|ダメージ判定（ショボーン、ウワァン、イクナイ）が発生したときに<br>自動でリトライします。|
|Matari<br>(Good)|マターリ、ダメージ判定が発生したときに自動でリトライします。|
|Shakin<br>(Great)|シャキン、マターリ、ダメージ判定が発生したときに自動でリトライします。|
|Fast/Slow|シャキン、マターリ、ダメージ判定に加え、<br>Fast/Slowが発生したときに自動でリトライします。|
