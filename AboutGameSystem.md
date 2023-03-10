**[English](https://github.com/cwtickle/danoniplus-docs/wiki/AboutGameSystem) | Japanese** 

# ゲーム画面の説明 (About Game System)
- [ゲーム内で使用できるショートカット](Shortcut)も合わせてご覧ください。  
(See also [the shortcuts page](Shortcut).)

## GameTitle / ゲームタイトル
- Click Here!! を押してゲームをスタートします。  
※作品により、画面の見た目が異なる場合があります。  
(Press Click Here !! to start the game.)

<img src="./wiki/01game-title-1_v28.png" width="70%">

## Settings / 設定画面
- 譜面(Difficulty)や矢印の流れる速度などを変更できます。  
(You can change the charts (Difficulty) and the speed of the sequences.
 In DanOni, we call the sequences "arrows".)  
- PLAYボタンを押すとゲームがスタートします。  
譜面のタイミングがずれるときは、Adjustmentの設定を上下させてみてください。  
(Press the PLAY button to start the game.  
If the timing of the score shifts, try moving the Adjustment setting up or down.)

<img src="./wiki/11game-setting1-1_v28.png" width="90%">

### Difficulty (譜面)
譜面が複数あれば、変更することができます。  
(Set the charts if the works have multiple charts.)

### Speed (速度)
1x から 10x の間で矢印の流れる速度を変更できます。  
※譜面により、これ以上(以下)の速度で矢印が流れてくる場合があります。  
(Set the speed of the sequences between 1x and 10x.)

### Motion (矢印の流れるモーションの変化)
矢印の速度を一定ではなく、変動させるモーションをつけるか設定します。  
(Set the motion of sequences to make it faster or slower on the way.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|変化なし<br>(Same speed from beginning to end)|
|Boost|初めは初速、ステップゾーンに近づくにつれて速くなります。<br>(Initially initial speed, faster as it gets closer to the step zone)|
|Hi-Boost|基本的にはBoostと同じですが、終端速度が初速に比例して速くなります。<br>(Basically the same as Boost, but the termination speed is proportional to the initial speed.)|
|Brake|初めは速く、ステップゾーンに近づくにつれて初速になります。<br>(Initially fast, and becomes initial speed as it gets closer to the step zone)|

### Reverse (矢印の流れる向き)
矢印の流れる向きを設定します。  
(Set the flow direction of the sequences.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|OFF|下から上へ流れます。<br>両方にステップゾーンがある場合は一部上から下へも流れます。<br>(Generally, it flows from bottom to top. If there are step zones in both, some flow from top to bottom as well.)|
|ON|上から下へ流れます。<br>両方にステップゾーンがある場合は、OFFの状態に対してそれぞれ逆になります。<br>(Reverses the scrolling for the "OFF" state.)|

<img src="https://user-images.githubusercontent.com/44026291/193052561-235aa8b9-43a3-4045-a417-26fbced5beb0.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193052877-fc0b5dc6-307c-4311-befa-22ba29580413.png" width="45%">


### Scroll (各レーンのスクロール方向の設定)
各レーンのスクロール方向をパターンに沿って設定します。  
(Set the scroll direction of each lane according to the pattern.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|---|すべてのレーンが同じ方向に流れます。<br>(All lanes flow in the same direction.)|
|Cross|正、逆、正の順に流れるよう設定します。<br>(Generally, set the flow to be default, reverse, and default.)|
|Split|中央を境界として、スクロール方向を反転します。<br>(Reverses the scroll direction with the center as the boundary.)|
|Alternate|交互にスクロール方向が反転するよう設定します。<br>(Set the scroll direction to be reversed alternately.)|
|Twist|Crossの亜種で、もう少し細かくスクロール方向が反転するよう設定します。<br>(A variant of "Cross" that sets the scroll direction to be slightly more reversed.)|
|Asymmetry|Alternateの亜種で、基本的には交互にスクロール方向が反転するよう設定しますが、左右非対称になるよう設定します。<br>(A variant of "Alternate" that basically sets the scroll direction to be alternately reversed, but sets it to be asymmetrical.)|
|Flat|すべてのレーンが矢印の重なりに関係なく同じ方向に流れます。<br>一部のキーのみ使用できます。<br>(All lanes flow in the same direction regardless of arrow overlap. <br>Only some keys can be used.)|

#### キー別のスクロール機能利用可否 / Availability of scroll function by keys

|種類<br>Parameter|5, 17*key|7, 7i, 8, 9A, 9B, 9i*, 11ikey|12key|13key|11, 11L, 11W, 12, 14, 14i, 15A, 15B, 16ikey|23key|
|----|----|----|----|----|----|----|
|Reverse|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Cross|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:||:heavy_check_mark:|
|Split|:heavy_check_mark:|:heavy_check_mark:|||||
|Alternate|:heavy_check_mark:|:heavy_check_mark:|||||
|Twist||:heavy_check_mark:|:heavy_check_mark:||||:heavy_check_mark:|
|Asymmetry||:heavy_check_mark:||||:heavy_check_mark:|
|Flat|||:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|

- 17keyは**KeyPattern: 1**のみCross/Split/Alternateが使用可能です。  
(17key can use Cross, Split and Alternate for **KeyPattern: 1** only.)
- 9ikeyは**KeyPattern: 2**のみCross/Split/Alternate/Twist/Asymmetryが使用可能です。  
(9ikey can use Cross, Split, Alternate, Twist, and Asymmetry for **KeyPattern: 2** only.)

### Shuffle (ミラー、ランダム)
譜面を左右反転したり、ランダムにします。  
ランダムにした場合は別譜面扱いとなり、**ハイスコアは保存されません。**  
(Flip the sequences left or right or make it random.
If you make it random, it will be treated as another sequences, and the high score will not be saved.)

|種類<br>Parameter|内容<br>Description|
|----|----|
|OFF|変化なし|
|Mirror|譜面をグループレーンごとに左右反転します。<br>(Flip the sequences horizontally for each group lane.)|
|Asym-Mirror|Mirrorに対して、グループ内のレーン数が4の倍数のとき4n+2番目と4n+3番目（上下左右なら、上下矢印）のみさらに反転します。該当キーが無い場合は、Mirrorと同じです。<br>(For Mirror, when the number of lanes in the group is a multiple of 4, only the 4n+2nd and 4n+3rd arrows (for example, for up/down and left/right arrows, only the up/down arrows are applicable) are further inverted. If there is no corresponding key, it is the same as for Mirror.)|
|Random|譜面をグループレーンごとにランダムに再配置します。<br>(Rearrange the sequences randomly for each group lane.)|
|Random+|譜面をグループに関係なくレーンごとにランダムに再配置します。<br>(Rearrange the sequences randomly for each lane regardless of the group.)|
|S-Random|譜面をグループごとに矢印個別にランダムに再配置します。<br>(Arrange the sequences randomly for each group by arrows.)|
|S-Random+|譜面をグループに関係なく矢印個別にランダムに再配置します。<br>(Arrange the sequences randomly regardless of the groups and arrows individually.)|

### AutoPlay (オートプレイ)
一部もしくは全てのキーをアシストするかどうかを設定します。  
完全オートプレイ時は**ハイスコアを保存しません。**  
(Set whether some or all keys are assisted or not.  
High score is not saved during full auto play.)

#### キー別のキーアシスト機能利用可否 / Availability of key assist function by keys

|種類<br>Parameter|5key|9A, 11i, 17, 23key|Others|
|----|----|----|----|
|ALL|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Onigiri|:heavy_check_mark:|||
|Left||:heavy_check_mark:||
|Right||:heavy_check_mark:||

### Gauge (ライフゲージ設定)
クリア条件を設定します。  
Dancing☆Onigiri (CW Edition)の場合、  
クリア条件設定は譜面により大きくライフ制ゲージ・ノルマ制ゲージに分かれます。  
詳細は下記の通りです。  
(Set the clear condition. The details are as follows.)

#### ライフ制ゲージ（回復・ダメージ固定） / Life-Left Mode
- プレイ終了までにライフゲージが1でも残っていたらクリアです。  
ライフゲージが0になった場合、途中終了します。  
回復・ダメージ量は矢印数によらず固定です。  
(It is clear if there is **one** life gauge left by the end of play.
If the life gauge reaches 0, it will stop prematurely.
The amount of recovery and damage is fixed regardless of the number of sequences.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|Original|回復・ダメージ量固定のデフォルトゲージです。<br>(Default)|
|Light|Originalと同じですが、Originalよりも回復量が大きくなっています。<br>(Same as "Original", but with greater recovery than "Original")|
|Heavy|Originalよりも回復量が小さく、ダメージが大きい設定です。<br>(The amount of recovery is smaller than "Original", and the damage is large.)|
|NoRecovery|ゲージが最初からMAXの状態で開始しますが、回復しません。<br>(The gauge starts from the beginning in the state of MAX but does not recover.)|
|SuddenDeath|1ミス(ウワァン/イクナイ)で終了するモードです。<br>(It is a mode to end with 1 mistake.)|
|Practice|ゲージの変動が無い練習用モードです。<br>(This is a practice mode with no gauge fluctuation.)|

#### ノルマ制ゲージ（回復・ダメージ変動） / Norm Mode
- プレイ終了時、ライフゲージがノルマに達している必要があります。  
ノルマが0の場合は、ライフ制ゲージと同じです。  
回復・ダメージ量は矢印数に応じて変動します。（SuddenDeathを除く）  
矢印数が多くなると、回復・ダメージ量の幅は小さくなります。  
(At the end of play, the life gauge needs to reach the norm.
If the norm is 0, it is the same as a "Life-Left Mode".
The amount of recovery and damage changes according to the number of sequences. (Except SuddenDeath)
The greater the number of sequences, the smaller the amount of recovery and damage.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|Normal|ノルマ制ゲージが指定された場合のデフォルトゲージです。<br>目標ノルマ到達でクリアです。<br>(It is clear by reaching the target quota at the end of the play.)|
|Easy|Normalと同じですが、Normalよりも回復量が大きくなっています。<br>(Same as Normal, but with greater recovery than Normal)|
|Hard|ゲージが最初からMAXの状態で開始しますが、回復量が微小でダメージ量が大きいモードです。<br>最後までゲージが残っていればクリアです。<br>(The gauge starts from the beginning in the state of MAX, but it is a mode with a small amount of recovery and a large amount of damage. It is clear if the gauge remains to the end.)|
|SuddenDeath|1ミス(ウワァン/イクナイ)で終了するモードです。<br>(It is a mode to end with 1 mistake.)|

### Adjustment (タイミング調整)
タイミングにズレを感じる場合、数値を変えることでズレを直すことができます。  
(If you feel a gap in timing, you can correct the gap by changing the value.)

### Fadein (フェードイン)
譜面を途中から再生します。  
途中から開始した場合は**ハイスコアを保存しません。**  
(Play the music from the middle.
High score is not saved if you start from the middle.)

### Volume (音量)
ゲーム内の音量を設定します。  
(Set the in-game volume.)

## Display Settings / 画面の見え方
<img src="./wiki/12game-setting2-1_v28.png" width="70%">

### Display (オブジェクト等の表示／非表示)
プレイ画面上に存在するものの表示／非表示を切り替えます。  
(Switch between showing and hiding what exists on the play screen.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|StepZone|ステップゾーンの表示<br>(Display step zone)|
|Judgment|判定キャラクタ・コンボの表示<br>(Display judgment character and combo)|
|FastSlow|Fast/Slow表示<br>(Displays the number of difference frames by determining whether the timing of pressing is early or late)|
|LifeGauge|ライフゲージの表示<br>(Display life gauge)|
|Score|現時点の判定数を表示<br>(Display the current number of judgments)|
|MusicInfo|楽曲情報、時間表記の表示<br>(Display the music credits and current time)|
|FilterLine|Hidden+, Sudden+使用時のフィルターの境界線表示<br>(Filter border display when using "Hidden+" or "Sudden+")|
|Speed|途中変速、個別加速の有効化<br>(Enable mid-shift and individual acceleration)|
|Color|色変化の有効化<br>(Enable color change)|
|Lyrics|歌詞表示の有効化<br>(Enable lyrics display)|
|Background|背景・マスクモーションの有効化<br>(Enable background and mask motion)|
|ArrowEffect|矢印・フリーズアローモーションの有効化<br>(Enable arrow and freeze arrow motion)|
|Special|作品固有の特殊演出の有効化<br>(Enable special productions specific to the work)|

### Appearance (流れる矢印の見え方)
流れる矢印の見え方を制御します。  
(Controls the appearance of flowing sequences.)  
「Hidden+」と「Sudden+」についてはプレイ中に「pageUp」「pageDown」を押すことで可視範囲を調整できます。  
(For "Hidden+" and "Sudden+", you can adjust the viewable range by pressing "pageUp" or "pageDown" during play.)

|種類<br>Paramater|内容<br>Description|
|----|----|
|Visible|すべてが見える状態<br>(Everything is visible)|
|Hidden|初めの50%までは見えますが、その後は見えなくなります。<br>(Visible up to the first 50%, then disappears)|
|Sudden|初めの40%までは見えませんが、その後は見えるようになります。<br>(Not visible until first 40%, then visible)|
|Hidden+|基本的にHiddenと同じですが、Hiddenの可視範囲をプレイ中に調整できます。<br>(Same as "Hidden", but the visibility of "Hidden" can be adjusted during play)|
|Sudden+|基本的にSuddenと同じですが、Suddenの可視範囲をプレイ中に調整できます。<br>(Same as "Sudden", but the visibility of "Sudden" can be adjusted during play)|
|Hid&Sud+|Hidden+とSudden+を組み合わせて表示します。<br>(The combination of "Hidden+" and "Sudden+" is displayed.)|

<img src="https://user-images.githubusercontent.com/44026291/193053461-47c77dc3-4509-4a6e-923f-1f8e1a440b16.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193053721-93c59089-daf0-47ed-9192-3c0ab0b21ff0.png" width="45%">

### Opacity (判定キャラクタの透明度)
判定キャラクタ、コンボ数、Fast/Slow、Hidden+/Sudden+の境界線表示の透明度を設定します。  
(Set the transparency of the judgment character, the number of combos, Fast and Slow, and the border line display of "Hidden+" and "Sudden+".)

## KeyConfig / キーコンフィグ（矢印に対応するキーの割り当て）
- 画面が表示されている間に対応するキーを押すことで、割り当てるキーを変えることができます。変更されたキーは「黄色」で表示されます。  
- また、設定画面で「Data Save」を「ON」にしていれば、  
次回以降、設定したキーコンフィグをパターンとして丸ごと保存します。  
保存したキーは青色で表示されます。  
(By pressing the corresponding key while the screen is displayed,
You can change the key assigned.
The changed key is displayed in "yellow".
Also, if "Data Save" is set to "ON" on the setting screen,
From the next time, the set key configuration will be saved as a whole pattern.
Saved keys are displayed in "blue".)

<img src="./wiki/21game-keyconfig1-1_v23.png" width="90%">

### ConfigType
キーコンフィグ対象の矢印群を切り替えます。  
Dan★Oniでは、1つの矢印に2つ以上のキーを割り当てることが可能な場合があり、  
この場合は左上の「ConfigType」を「Replaced」「ALL」にすることで変更が可能です。  
(Switches sequences for key configuration.
DanOni may be able to assign more than one key per sequence,
In this case, you can change it by setting "ConfigType" on the top left to "Replaced" or "ALL".)

### ImgType
矢印、おにぎりなどのノーツスキンを変更できます。  
サイトによっては、設定できない場合があります。  
(You can change the skin of arrows, rice balls, and other notes.
Depending on the site, you may not be able to set them.)

<img src="https://user-images.githubusercontent.com/44026291/193057740-8968cf40-bf88-4e01-8e93-f7e0de61f86d.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193057878-0f4a2c42-5c60-4733-8c74-b11f5e3bddb6.png" width="45%">

### ColorType
矢印色の配色パターンを変更できます。  
Type1～4では、左側のカラーパレットを使用することでグループ別に好きな色を一時的に設定可能です。  
またこのとき、[↓]ボタンを押すことで矢印色とフリーズアロー色を同色にすることが可能です。  
(You can change the color scheme of the arrow color.
For Types 1-4, the color palette on the left side can be used to temporarily set a favorite color for each group.
At this time, the arrow color and freeze arrow color can be set to the same color by pressing the [↓] button.)

<img src="https://user-images.githubusercontent.com/44026291/193058182-9c650be9-66b5-4d3c-8f9c-01c846f7ec08.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193058317-e9be7c26-5713-448f-88eb-8f453c7807e1.png" width="45%">

### ShuffleGr. / ColorGr.
一部のキーでシャッフル、色グループのパターンを変更できます。  
この変更は、それぞれShuffle設定や色変化に影響します。  
(Some keys can be used to change the shuffle and color group patterns.
These changes affect the Shuffle setting and color change, respectively.)

<img src="https://user-images.githubusercontent.com/44026291/193059585-cef784d4-ebbf-4a04-8e96-b258844ef392.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193059780-8aed2aa3-11df-4e6c-b50f-795bccaa0dcf.png" width="45%">

#### キー別のShuffleGr., ColorGr.利用可否 / Availability of shuffle group and color group change functions by keys

|種類<br>Parameter|9A, 11, 11L, 11i, 15A, 15Bkey|9Bkey|17key|Others|
|----|----|----|----|----|
|ShuffleGr.|:heavy_check_mark:||:heavy_check_mark:||
|ColorGr.||:heavy_check_mark:|:heavy_check_mark:||

### KeyConfigパターン変更 (<< >> ボタン)
キーコンフィグの配列パターンを変更します。  
「前回のキーコンフィグパターン」→「パターン1」(→「パターン2」→・・・)  
の順に切り替わります。  
(Change the array pattern of key configuration.
"Previous key configuration pattern" → "pattern 1" (→ "pattern 2" → ...)
It changes in order of.)

<img src="https://user-images.githubusercontent.com/44026291/193061429-c5bea01c-99d3-4e56-a5eb-fce55bf69681.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193061590-4b48f9b9-8799-4b3d-bd19-741de598031a.png" width="45%">

#### 別キーモード (Another Key Mode)
キーによっては、形状の似ている別のキーで遊ぶことができます。  
ただし、正規の譜面では無い遊び方のため、キーコンフィグやハイスコアは保存されません。  
詳細は[こちらのページ](AnotherKeysMode)をご覧ください。  
(Depending on the key, you can play with another key that has a similar shape.  
However, the key config and high score will not be saved because it is not a regular music.  
See [this page](AnotherKeysMode) for details.)

<img src="https://user-images.githubusercontent.com/44026291/193061901-cbc42b0c-8b96-4c19-a35b-584d203c84d8.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193062032-6f472daa-c266-44b8-a10d-19adf4ea7b71.png" width="45%">

|キー数<br>Keys|対応している別キー<br>Another Keys|
|----|----|
|7key|7ikey, 12key(下段)|
|8key|12key(下段)|
|9Akey|9Bkey, 11ikey|
|9Bkey|9Akey|
|11key|11Lkey, 12key|
|11Lkey|11key, 12key|
|11Wkey|12key|

### Reset (KeyConfigのリセット)
キーコンフィグのキー配列をデフォルトのキーパターンに戻します。  
(Restore key configuration key layout to default key pattern.)

## Main / プレイ画面
- Ready? が出た後にゲームが始まります。  
※ゲームによって、表示の仕方が異なる場合があります。  
(The game starts after "Ready?".)

<img src="./wiki/31game-main1.png" width="70%">

タイミング良くキーボードを押すと(・∀・)ｲｲ!!や(ﾟ∀ﾟ)ｷﾀｰ!!となり、ライフが上がります。  
一方、タイミングを外すと(´・ω・\`)ｼｮﾎﾞｰﾝ、(\`Д´)ｳﾜｧﾝ、(・A・)ｲｸﾅｲとなり、ライフが下がります。  
ゲーム終了までにライフゲージのライフが残っているか、ノルマ以上であればゲームクリアです。  
(When you press the keyboard with good timing (・∀・)ｲｲ!! (ﾟ∀ﾟ)ｷﾀｰ!! and life will go up. On the other hand, if you remove the timing (´・ω・\`)ｼｮﾎﾞｰﾝ, (`Д´)ｳﾜｧﾝ, (・A・)ｲｸﾅｲ will be, life falls. If the life of the life gauge remains by the end of the game or it is over the quota, the game is cleared.)  

<img src="./wiki/howtoplay2.png" width="70%">

<img src="./wiki/32game-main2.png" width="70%">

## Result / 結果画面
- ゲームが終わると、結果画面へ移行します。  
最終的な判定やランク、ハイスコア差分やFast/Slowが画面に表示されます。  
「Tweet」ボタンを押すことでTwitterへ投稿が可能です。  
(When the game is over, the screen shifts to the result screen.
The final judgment, rank, high score diffs, fast and slow values are displayed on the screen.
You can post to Twitter by pressing the "Tweet" button.)

<img src="./wiki/41game-resultView1_v24.png" width="70%">

### Rank / ランク
- ランクは下記の基準で決定します。  
スコアについては、作品により独自の仕様が入っている場合があります。  
(Ranks will be determined based on the following criteria.  
Scores may contain unique specifications depending on the work.)

|Rank|ランク決定条件 / Rank Determination Conditions|
|----|----|
|AP|スコアが100万点でクリア<br>(Clear with a score of 1,000,000 points)|
|PF|獲得した判定がイイ、シャキン、キターのみでクリア<br>(Clear with only "perfect", "great", or "O.K.")|
|SS|スコアが97万点以上でクリア<br>(Clear with a score of 970,000 or more)|
|S|スコアが90万点以上でクリア<br>(Clear with a score of 900,000 or more)|
|SA|スコアが85万点以上でクリア<br>(Clear with a score of 850,000 or more)|
|AAA|スコアが80万点以上でクリア<br>(Clear with a score of 800,000 or more)|
|AA|スコアが75万点以上でクリア<br>(Clear with a score of 750,000 or more)|
|A|スコアが70万点以上でクリア<br>(Clear with a score of 700,000 or more)|
|B|スコアが65万点以上でクリア<br>(Clear with a score of 650,000 or more)|
|C|スコアが60万点以上でクリア<br>(Clear with a score of 600,000 or more)|
|D|スコアが60万点未満でクリア<br>(Clear with a score of less than 600,000 points)|
|F|クリア失敗<br>(Clear Failure)|

## Screen Transition Diagram / 画面遷移図

```mermaid
 graph LR;
   GameTitle--ClickHere-->Settings/Display;
   Settings/Display--Back-->GameTitle;
   Settings/Display--KeyConfig-->KeyConfig;
   Settings/Display--Play-->Main;
   KeyConfig--Play-->Main;
   KeyConfig--ToSettings-->Settings/Display;
   Main-->Result;
   Result--Retry-->Main;
   Result--Back-->GameTitle;
   Result--CopyResult-->Result;
```
