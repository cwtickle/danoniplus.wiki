**[English](https://github.com/cwtickle/danoniplus-docs/wiki/Changelog-latest) | Japanese** 

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

| **v29** | [**v28 ->**](Changelog-v28)  
(**🔖 [4 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av29)** )

## v29.3.0 ([2022-11-15](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v29.3.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v29.3.0...master#files_bucket)
- ⭐ タイトル文字関連の多言語表示対応 ( PR [#1365](https://github.com/cwtickle/danoniplus/pull/1365) )
    - Support for multilingual display of title text-related.
- 🛠️ シャッフル設定が無効もしくは一部無効のとき、表示メッセージを変更 ( PR [#1364](https://github.com/cwtickle/danoniplus/pull/1364) )
    - Display message changed when shuffle setting is disabled or partially disabled.
- 🛠️ 矢印・フリーズアロー処理部分のコード整理 ( PR [#1366](https://github.com/cwtickle/danoniplus/pull/1366) )
    - Refactoring of code for arrow and freeze arrow processing sections.
- 🐞 **C)** Motionオプションを使用し、フリーズアローについてタイミングをずらして押したとき、そのズレの中にストップが含まれていると、処理が止まる可能性がある問題を修正 ( PR [#1366](https://github.com/cwtickle/danoniplus/pull/1366) ) <- :boom: [**v23.1.1**](Changelog-v23#v2311-2021-09-17)
    - Fixed an issue where, when using the Motion option and pressing the Freeze Arrow button with staggered timing, the process could stop if the displacement included a stop.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v29.3.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v29.2.0...v29.3.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.3.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.3.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v29.3.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v29.3.0/js/lib/danoni_constants.js)

## v29.2.0 ([2022-11-09](https://github.com/cwtickle/danoniplus/releases/tag/v29.2.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v29.2.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v29.2.0...master#files_bucket)
- ⭐ ショボーンに対してFast/Slow表示するよう変更 ( PR [#1361](https://github.com/cwtickle/danoniplus/pull/1361) )
    - Changed to display Fast and Slow for *Bad*.
- ⭐ 制作者クレジットについて多言語表記に対応 ( PR [#1362](https://github.com/cwtickle/danoniplus/pull/1362) )
    - Multi-language support for creators' credits.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v29.2.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v29.1.0...v29.2.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.2.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.2.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v29.2.0/js/danoni_main.js)

## v29.1.0 ([2022-11-05](https://github.com/cwtickle/danoniplus/releases/tag/v29.1.0))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v29.1.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v29.1.0...master#files_bucket)
- ⭐ 途中終了時でもクリア判定を行うよう変更 ( PR [#1357](https://github.com/cwtickle/danoniplus/pull/1357) )
    - Changed to use clear judgment even at the end of the process.
- ⭐ 楽曲クレジット表示の多言語対応 ( PR [#1358](https://github.com/cwtickle/danoniplus/pull/1358) )
    - Multi-language support for music credit display.
- 🛠️ 関数引数名の見直し ( PR [#1359](https://github.com/cwtickle/danoniplus/pull/1359) )
    - Revised function argument names.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v29.1.0)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v29.0.1...v29.1.0#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.1.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.1.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v29.1.0/js/danoni_main.js)

## v29.0.1 ([2022-11-05](https://github.com/cwtickle/danoniplus/releases/tag/v29.0.1))
[![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v29.0.1/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v29.0.1...master#files_bucket)
- ⭐ フリーズアロー（始点）に対してFast/Slowを常時カウントするよう変更 ( PR [#1352](https://github.com/cwtickle/danoniplus/pull/1352) )
    - Changed to always count Fast and Slow against the starting point of Freeze Arrow.
- ⭐ フリーズアロー（始点）の判定範囲をマターリ、ショボーンへ拡大 ( PR [#1355](https://github.com/cwtickle/danoniplus/pull/1355) )
    - Expanded the starting point of Freeze Arrow to *Good* and *Bad*.
- 🛠️ 共通部分のコード整理 ( PR [#1353](https://github.com/cwtickle/danoniplus/pull/1353) )
    - Refactoring source code for common parts.
- 🐞 **C)** クレジットリンク表示の折り返しが利かない問題を修正 ( PR [#1350](https://github.com/cwtickle/danoniplus/pull/1350) ) <- :boom: [**v28.2.1**](Changelog-v28#v2821-2022-10-05)
    - Fixed an issue with long credit links not wrapping.

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v29.0.1)
/ :arrow_up_down: [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v28.6.0...v29.0.1#files_bucket)
/ :inbox_tray: **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.0.1.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v29.0.1.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v29.0.1/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v29.0.1/js/lib/danoni_constants.js)

| **v29** | [**v28 ->**](Changelog-v28)  
