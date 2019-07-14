# ゲーム画面の説明

## GameTitle / ゲームタイトル
- Click Here!! を押してゲームをスタートします。  
※作品により、画面の見た目が異なる場合があります。  
(Press Click Here !! to start the game.)

![01game-title](https://cw7.sakura.ne.jp/danoni/wiki/01game-title-1.png)

## Settings / 設定画面
- 譜面(Difficulty)や矢印の流れる速度などを変更できます。  
(You can change the charts (Difficulty) and the speed of the sequences.
 In DanOni, we call the sequences "arrows".)

![11game-setting1](https://cw7.sakura.ne.jp/danoni/wiki/11game-setting1-1.png)

### Difficulty (譜面)
譜面が複数あれば、変更することができます。  
(You can set the charts if the works have multiple charts.)

### Speed (速度)
1x から 10x の間で矢印の流れる速度を変更できます。  
※譜面により、これ以上(以下)の速度で矢印が流れてくる場合があります。  
(You can set the speed of the sequences between 1x and 10x.)

### Motion (矢印の流れるモーションの変化)
矢印の速度を一定ではなく、変動させるモーションをつけるか設定します。  
(You can set the motion of sequences to make it faster or slower on the way.)

|種類|内容|
|----|----|
|OFF|変化なし<br>(Same speed from beginning to end)|
|Boost|初めは初速、ステップゾーンに近づくにつれて速くなる<br>(Initially initial speed, faster as it gets closer to the step zone)|
|Brake|初めは速く、ステップゾーンに近づくにつれて初速になる<br>(Initially fast, and becomes initial speed as it gets closer to the step zone)|

### Reverse (矢印の流れる向き)
矢印の流れる向きを設定します。  
(You can set the flow direction of the sequences.)

|種類|内容|
|----|----|
|OFF|下から上へ流れます。<br>（両方にステップゾーンがある場合は一部上から下へも流れます）|
|ON|上から下へ流れます。<br>両方にステップゾーンがある場合は、OFFの状態に対してそれぞれ逆になります。|

### Shuffle (ミラー、ランダム)
譜面を左右反転したり、ランダムにします。  
ランダムにした場合は別譜面扱いとなり、**ハイスコアは保存されません。**

|種類|内容|
|----|----|
|OFF|変化なし|
|Mirror|譜面をグループレーンごとに左右反転する。|
|Random|譜面をグループレーンごとにランダムに再配置する。|
|Random+|譜面をグループに関係なくレーンごとにランダムに再配置する。|
|S-Random|譜面をグループごとに矢印個別にランダムに再配置する。|
|S-Random+|譜面をグループに関係なく矢印個別にランダムに再配置する。|

### AutoPlay (オートプレイ)
オートプレイにするかどうかを設定します。  
オートプレイ時は**ハイスコアを保存しません。**

### Gauge (ライフゲージ設定)
クリア条件を設定します。  
Dancing☆Onigiri (CW Edition)の場合、  
クリア条件設定は譜面により大きくライフ制ゲージ・ノルマ制ゲージに分かれます。  
詳細は下記の通りです。  

■ ライフ制ゲージ（回復・ダメージ固定）
- プレイ終了までにライフゲージが1でも残っていたらクリアです。  
ライフゲージが0になった場合、途中終了します。  
回復・ダメージ量は矢印数によらず固定です。  

|種類|概要|
|----|----|
|Original|回復・ダメージ量固定のデフォルトゲージです。|
|Light|Originalと同じですが、Originalよりも回復量が大きくなっています。|
|NoRecovery|ゲージが最初からMAXの状態で開始しますが、回復しません。|
|SuddenDeath|1ミス(ウワァン/イクナイ)で終了するモードです。|

■ ノルマ制ゲージ（回復・ダメージ変動）
- プレイ終了時、ライフゲージがノルマに達している必要があります。  
ノルマが0の場合は、ライフ制ゲージと同じです。  
回復・ダメージ量は矢印数に応じて変動します。（SuddenDeathを除く）  
矢印数が多くなると、回復・ダメージ量の幅は小さくなります。  

|種類|概要|
|----|----|
|Normal|ノルマ制ゲージが指定された場合のデフォルトゲージです。<br>目標ノルマ到達でクリアです。|
|Easy|Normalと同じですが、Normalよりも回復量が大きくなっています。|
|Hard|ゲージが最初からMAXの状態で開始しますが、回復量が微小でダメージ量が大きいモードです。<br>最後までゲージが残っていればクリアです。|
|SuddenDeath|1ミス(ウワァン/イクナイ)で終了するモードです。|

### Adjustment (タイミング調整)
タイミングにズレを感じる場合、数値を変えることでズレを直すことができます。

### Fadein (フェードイン)
譜面を途中から再生します。  
途中から開始した場合は**ハイスコアを保存しません。**

### Volume (音量)
ゲーム内の音量を設定します。

## Display Settings / 画面の見え方
- プレイ画面上に存在するものの表示／非表示を切り替えます。

![12game-setting2](https://cw7.sakura.ne.jp/danoni/wiki/12game-setting2-1.png)

## Keyconfig / キーコンフィグ（矢印に対応するキーの割り当て）
- 画面が表示されている間に対応するキーを押すことで、  
割り当てるキーを変えることができます。  
変更されたキーは「黄色」で表示されます。  
- また、設定画面で「Data Save」を「ON」にしていれば、  
次回以降、設定したキーコンフィグをパターンとして丸ごと保存します。  
保存したキーは青色で表示されます。  

![21game-keyconfig1](https://cw7.sakura.ne.jp/danoni/wiki/21game-keyconfig1-1.png)

![22game-keyconfig2](https://cw7.sakura.ne.jp/danoni/wiki/22game-keyconfig2.png)

### ConfigType
キーコンフィグ対象の矢印群を切り替えます。  
Dan★Oniでは、1つの矢印に2つ以上のキーを割り当てることが可能な場合があり、  
この場合は左上の「ConfigType」を「Replaced」「ALL」にすることで変更が可能です。

### ColorType
矢印色の配色パターンを変更できます。  

### PtnChange (KeyConfigパターン変更)
キーコンフィグの配列パターンを変更します。  
「前回のキーコンフィグパターン」→「パターン1」(→「パターン2」→・・・)  
の順に切り替わります。  

### Reset (KeyConfigのリセット)
キーコンフィグのキー配列をデフォルトのキーパターンに戻します。  

## Main / プレイ画面
- Ready? が出た後にゲームが始まります。  
※ゲームによって、表示の仕方が異なる場合があります。

![31game-main1](https://cw7.sakura.ne.jp/danoni/wiki/31game-main1.png)

![32game-main2](https://cw7.sakura.ne.jp/danoni/wiki/32game-main2.png)

## Result / 結果画面
- ゲームが終わると、結果画面へ移行します。  
最終的な判定やランクが画面に表示されます。  
「Tweet」ボタンを押すことでTwitterへ投稿も可能です。  

![41game-resultView1](https://cw7.sakura.ne.jp/danoni/wiki/41game-resultView1.png)