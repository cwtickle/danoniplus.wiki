**[English](https://github.com/cwtickle/danoniplus-docs/wiki/Changelog-v27) | Japanese** 

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

[**<- v28**](Changelog-v28) | **v27** | [**v26 ->**](Changelog-v26)  
(**🔖 [14 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av27)** )

## v27.8.4 ([2022-11-15](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.4))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.8.4/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.8.4...support/v27#files_bucket) 
- 🐞 **C)** Motionオプションを使用し、フリーズアローについてタイミングをずらして押したとき、そのズレの中にストップが含まれていると、処理が止まる可能性がある問題を修正 ( PR [#1366](https://github.com/cwtickle/danoniplus/pull/1366) ) <- :boom: [**v23.1.1**](Changelog-v23#v2311-2021-09-17)
    - Fixed an issue where, when using the Motion option and pressing the Freeze Arrow button with staggered timing, the process could stop if the displacement included a stop.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.8.4)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.8.3...v27.8.4#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.4.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.4.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.8.4/js/danoni_main.js)


## v27.8.3 ([2022-10-31](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.3))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.8.3/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.8.3...support/v27#files_bucket) 
- 🐞 **C)** 譜面データの値が極端に小さい場合、baseFrameの値がずれてしまう問題を修正 ( PR [#1348](https://github.com/cwtickle/danoniplus/pull/1348) ) <- :boom: [**v25.3.2**](Changelog-v25#v2532-2022-01-18)
    - Fixed an issue in which baseFrame values were out of alignment when score data values were extremely small.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.8.3)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.8.2...v27.8.3#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.3.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.3.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.8.3/js/danoni_main.js)


## v27.8.2 ([2022-10-29](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.2))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.8.2/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.8.2...support/v27#files_bucket) 
- 🐞 **C)** フリーズアローを強制削除した場合の判定関数の引数誤りを修正 ( PR [#1343](https://github.com/cwtickle/danoniplus/pull/1343) ) <- :boom: [**v5.12.1**](Changelog-v5#v5121-2019-06-17)
    - Corrected an error in the judgment function argument when freeze-arrows are forcibly deleted.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.8.2)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.8.1...v27.8.2#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.2.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.2.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.8.2/js/danoni_main.js)


---

## v27.8.1 ([2022-08-01](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.8.1/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.8.1...support/v27#files_bucket) 
- 🐞 **C)** 重複するID名の解消 ( PR [#1300](https://github.com/cwtickle/danoniplus/pull/1300) ) <- :boom: [**v27.8.0**](Changelog-v27#v2780-2022-07-31) / [**v11.4.0**](Changelog-v11#v1140-2020-02-05)
    - Eliminate duplicate ID names.
- 🐞 **C)** 譜面明細画面でID名に英数以外が入りうる問題の修正 ( PR [#1300](https://github.com/cwtickle/danoniplus/pull/1300) ) <- :boom: [**v19.3.0**](Changelog-v19#v1930-2021-01-30)
    - Fixed an issue where non-alphanumeric characters could be included in ID name on the chart details screen.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.8.1)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.8.0...v27.8.1#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.1.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.1.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.8.1/js/danoni_main.js)

## v27.8.0 ([2022-07-31](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.8.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.8.0...support/v27#files_bucket) 
- 🛠️ 譜面明細（速度変化・譜面密度グラフなど）への直接移動ボタン及びショートカットを実装 ( PR [#1297](https://github.com/cwtickle/danoniplus/pull/1297), [#1298](https://github.com/cwtickle/danoniplus/pull/1298) )
    - Direct buttons and shortcuts to chart details (speed change, chart density graph, etc.) are implemented.

<img src="https://user-images.githubusercontent.com/44026291/182018132-b8734cb3-0aea-470d-9c25-f29b464d8174.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/182018176-815228a0-7a4e-4564-998d-b79431362426.png" width="45%">

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.8.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.7.0...v27.8.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.8.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.8.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.8.0/js/lib/danoni_constants.js) 

## v27.7.0 ([2022-07-01](https://github.com/cwtickle/danoniplus/releases/tag/v27.7.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.7.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.7.0...support/v27#files_bucket) 
- ⭐ Dランク追加、B, Cランク基準見直し ( PR [#1295](https://github.com/cwtickle/danoniplus/pull/1295) )
    - D rank added, B and C rank criteria revised.

|ランク名|ランク基準(変更前)|ランク基準(変更後)|
|----|----|----|
|B|スコアが50万以上70万未満でクリア|スコアが**65万**以上70万未満でクリア|
|C|スコアが50万未満でクリア|スコアが**60万以上65万未満**でクリア|
|D|-|スコアが60万未満でクリア|

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.7.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.6.0...v27.7.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.7.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.7.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.7.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.7.0/js/lib/danoni_constants.js) 

## v27.6.0 ([2022-06-07](https://github.com/cwtickle/danoniplus/releases/tag/v27.6.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.6.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.6.0...support/v27#files_bucket) 
- ⭐ カスタムキーのパターン追記方法を拡張 ( PR [#1293](https://github.com/cwtickle/danoniplus/pull/1293) )
    - Expanded method of adding custom key patterns.
- 🛠️ タイトル・設定画面以外のデフォルトイベントを抑止 ( PR [#1292](https://github.com/cwtickle/danoniplus/pull/1292) )
    - Suppress default events other than title and settings screens.
- 🛠️ currentScriptが取得できないときの処理を見直し ( PR [#1291](https://github.com/cwtickle/danoniplus/pull/1291) )
    - Revised process when currentScript cannot be obtained.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.6.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.5.1...v27.6.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.6.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.6.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.6.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.6.0/js/lib/danoni_constants.js) 

## v27.5.1 ([2022-05-22](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.1))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.5.1/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.5.1...support/v27#files_bucket) 
- 🐞 **B)** フォルダ名に半角スペースや全角文字が含まれている場合に起動できないことがある問題を修正 ( PR [#1289](https://github.com/cwtickle/danoniplus/pull/1289) ) <- :boom: [**v27.3.1**](Changelog-v27#v2731-2022-04-10)
    - Fixed an issue that may not be able to start when a folder name contains single-byte spaces or double-byte characters.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.5.1)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.5.0...v27.5.1#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.5.1.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.5.1.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.5.1/js/danoni_main.js) 

## v27.5.0 ([2022-05-21](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.5.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.5.0...support/v27#files_bucket) 
- ⭐ $区切りの一部譜面ヘッダーについて改行区切りに対応 ( PR [#1287](https://github.com/cwtickle/danoniplus/pull/1287) )
    - Supported line feed delimitation for some $-delimited chart headers.
- 🛠️ 関数名間違い、コードの一部見直し ( PR [#1285](https://github.com/cwtickle/danoniplus/pull/1285), [#1286](https://github.com/cwtickle/danoniplus/pull/1286) )
    - Revised function name error and refactor partial source code.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.5.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.4.0...v27.5.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.5.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.5.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.5.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.5.0/js/lib/danoni_constants.js) 

## v27.4.0 ([2022-04-16](https://github.com/cwtickle/danoniplus/releases/tag/v27.4.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.4.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.4.0...support/v27#files_bucket) 
- ⭐ カラーオブジェクトについて矢印以外の回転に対応 ( PR [#1283](https://github.com/cwtickle/danoniplus/pull/1283) )
    - Rotation support for color objects except for arrows.
- 🛠️ 11ikeyの別パターンのアシスト設定に対応 ( PR [#1282](https://github.com/cwtickle/danoniplus/pull/1282) )
    - Support for another pattern of 11ikey assist settings.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.4.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.3.1...v27.4.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.4.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.4.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.4.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.4.0/js/lib/danoni_constants.js) 

## v27.3.1 ([2022-04-10](https://github.com/cwtickle/danoniplus/releases/tag/v27.3.1))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.3.1/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.3.1...support/v27#files_bucket) 
- ⭐ タイトル画面表示前にカスタム関数を挿入できるよう変更 ( PR [#1278](https://github.com/cwtickle/danoniplus/pull/1278), [#1280](https://github.com/cwtickle/danoniplus/pull/1280) )
    - Changed to allow custom functions to be inserted before the title screen is displayed.
- 🛠️ ラベル・ボタンの座標・サイズ設定をdanoni_constants.jsへ移動 ( PR [#1275](https://github.com/cwtickle/danoniplus/pull/1275), [#1276](https://github.com/cwtickle/danoniplus/pull/1276) )
    - Move label and button coordinate and size settings to *danoni_constants.js*.
- 🛠️ キーコンフィグ、結果画面周りのコードを整理 ( PR [#1274](https://github.com/cwtickle/danoniplus/pull/1274) )
    - Organize source code around key configurations and results screens.
- 🐞 **C)** カレントパス、譜面ファイル取得部分をエスケープするよう修正 ( PR [#1277](https://github.com/cwtickle/danoniplus/pull/1277) ) <- :boom: [**v19.4.1**](Changelog-v19#v1941-2021-02-06)
    - Fixed escaping of current path and chart file acquisition part.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.3.1)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.2.0...v27.3.1#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.3.1.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.3.1.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.3.1/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.3.1/js/lib/danoni_constants.js) 

## v27.2.0 ([2022-03-27](https://github.com/cwtickle/danoniplus/releases/tag/v27.2.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.2.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.2.0...support/v27#files_bucket) 
- ⭐ ColorType:1～4に対して矢印・フリーズアロー色を任意の色に変更する機能を実装 ( PR [#1270](https://github.com/cwtickle/danoniplus/pull/1270), [#1272](https://github.com/cwtickle/danoniplus/pull/1272) )
    - Implemented the ability to change the arrow and freeze-arrow color to any color for ColorType 1-4.
- 🐞**C)** canvas要素があるとき背景部の表示が欠けることがある問題を修正 ( PR [#1271](https://github.com/cwtickle/danoniplus/pull/1271) ) <- :boom: [**v27.1.0**](Changelog-v27#v2710-2022-03-25)
    - Fixed an issue where the display of the background section was sometimes missing when a canvas element was present.

<img src="https://user-images.githubusercontent.com/44026291/160271672-cb697a62-5dee-43ea-a131-04b656ed8a2e.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/160271706-b2e1479e-ec24-4349-8764-14cb2219668a.png" width="45%">

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.2.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.1.0...v27.2.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.2.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.2.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.2.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.2.0/js/lib/danoni_constants.js)🔴 

## v27.1.0 ([2022-03-25](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.1.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.1.0...support/v27#files_bucket) 
- ⭐ キー別にウィンドウ横幅・配置を自動制御する機能を実装 ( PR [#1267](https://github.com/cwtickle/danoniplus/pull/1267) )
    - Automatic control of window width and placement by keys is implemented.
- ⭐ 作品別のカスタムファイル指定に対して共通設定を参照する機能を追加 ( PR [#1268](https://github.com/cwtickle/danoniplus/pull/1268) )
    - Added ability to reference common settings for work-specific custom file designations.
- 🛠️ ウィンドウサイズのうち、可変なものを後で再設定する仕様に変更 ( PR [#1267](https://github.com/cwtickle/danoniplus/pull/1267) )
    - Changed the specification of window size to be variable and re-set later.
- 🛠️ HTMLファイル上で danoni_main.css を読み込む記述を任意化 ( PR [#1265](https://github.com/cwtickle/danoniplus/pull/1265) )
    - Optional description of loading "danoni_main.css" on HTML file.
- 🛠️ 型変換周りのコード整理 ( PR [#1266](https://github.com/cwtickle/danoniplus/pull/1266) )
    - Organize code around type conversion.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.1.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v27.0.0...v27.1.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.1.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.1.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.1.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.1.0/js/lib/danoni_constants.js) 

## v27.0.0 ([2022-03-18](https://github.com/cwtickle/danoniplus/releases/tag/v27.0.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v27.0.0/support/v27?style=social)](https://github.com/cwtickle/danoniplus/compare/v27.0.0...support/v27#files_bucket) 
- ⭐ プレイ画面からリザルト画面移行時の100ミリ秒を廃止 ( Issue [#902](https://github.com/cwtickle/danoniplus/pull/902), PR [#1256](https://github.com/cwtickle/danoniplus/pull/1256), [#1261](https://github.com/cwtickle/danoniplus/pull/1261) )
    - Eliminate 100 milliseconds when transitioning from play screen to results screen.
- 🛠️ 全体的にコードを整理 ( PR [#1258](https://github.com/cwtickle/danoniplus/pull/1258), [#1260](https://github.com/cwtickle/danoniplus/pull/1260), [#1262](https://github.com/cwtickle/danoniplus/pull/1262), [#1263](https://github.com/cwtickle/danoniplus/pull/1263) )
    - Refactor the source code.
- 🛠️ 非推奨関数を danoni_legacy_function.js へ移動 ( PR [#1259](https://github.com/cwtickle/danoniplus/pull/1259) )
    - Move deprecated functions to "danoni_legacy_function.js".

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v27.0.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v26.7.0...v27.0.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.0.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v27.0.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v27.0.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v27.0.0/js/lib/danoni_constants.js) 


[**<- v28**](Changelog-v28) | **v27** | [**v26 ->**](Changelog-v26)  