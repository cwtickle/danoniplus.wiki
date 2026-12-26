**[English](https://github.com/cwtickle/danoniplus-docs/wiki/Changelog-latest) | Japanese**

[^ Back to All Version List (Security Policy)](https://github.com/cwtickle/danoniplus/security/policy)  
[^ Back to Update Info](./UpdateInfo#-v54-changelog)

| **v54** | [**v53 ->**](./Changelog-v53)  
(**🔖 [5 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av54)** )

## 🔃 Files changed (v54)

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js | danoni_main.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_main.js) | **v54.3.0** |
| /js/lib | dosConverter.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/dosConverter.js) | **v54.3.0** |
| /js/lib | title.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/title.js) | **v54.3.0** |
| /js/lib | settings.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/settings.js) | **v54.3.0** |
| /js/lib | keyconfig.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/keyconfig.js) | [v54.1.0](./Changelog-latest#v5410-2026-12-12) |
| /js/lib | dataLoader.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/dataLoader.js) | **v54.3.0** |
| /js/lib | mainWindow.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/mainWindow.js) | [v54.1.0](./Changelog-latest#v5410-2026-12-12) |
| /js/lib | result.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/result.js) | **v54.3.0** |
| /js/lib | danoni_constants.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_constants.js) | **v54.3.0** |
| /css | danoni_main.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_main.css) | **v54.3.0** |
| /skin | danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css<br>danoni_skin_sidemenu.css<br>danoni_skin_sidemenu.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/skin_css.zip) | **v54.3.0** |

<details>
<summary>Changed file list before v53</summary>

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js/lib | pseudoFullscreen.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v53.1.0/pseudoFullscreen.js) | [v53.1.0](./Changelog-v53#v5310-2026-11-19) |
| /js/lib | danoni_localbinary.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/danoni_localbinary.js) | [v15.1.0](./Changelog-v15#v1510-2020-05-21) |
| /img | aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/img.zip) | [v15.1.0](./Changelog-v15#v1510-2020-05-21) |

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## v54.3.0 ([2026-12-26](https://github.com/cwtickle/danoniplus/releases/tag/v54.3.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.3.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.3.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.3.0...master#files_bucket)

- ⭐ スキンJSにレイアウト調整用フック(g_skinJsObj.layout)を追加 ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405) )
- ⭐ 設定項目の横位置・幅・非表示を g_settingPos で指定可能に変更 ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405) )
- ⭐ Display設定の詳細ヘルプの選択肢をボタンにし、設定へ反映できるように変更 ( PR [#2404](https://github.com/cwtickle/danoniplus/pull/2404), [#2414](https://github.com/cwtickle/danoniplus/pull/2414) )
- ⭐ 設定リスト部品 `createSettingList` を追加 ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405), [#2407](https://github.com/cwtickle/danoniplus/pull/2407), [#2408](https://github.com/cwtickle/danoniplus/pull/2408), [#2411](https://github.com/cwtickle/danoniplus/pull/2411), [#2416](https://github.com/cwtickle/danoniplus/pull/2416), [#2417](https://github.com/cwtickle/danoniplus/pull/2417), [#2418](https://github.com/cwtickle/danoniplus/pull/2418), [#2420](https://github.com/cwtickle/danoniplus/pull/2420), [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )
- ⭐ サイドメニュー型のサンプルスキン (sidemenu) を追加 ( PR [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )
- ⭐ タイトル画面でスキンを切り替えられるようにする ( PR [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.3.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.2.0...v54.3.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.3.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.3.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.3.0/js/lib/danoni_constants.js) [🔴](https://github.com/cwtickle/danoniplus/blob/v54.3.0/css/danoni_main.css)

## v54.2.0 ([2026-12-18](https://github.com/cwtickle/danoniplus/releases/tag/v54.2.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.2.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.2.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.2.0...master#files_bucket)

- ⭐ Display設定のVelocity / Color / Background / ArrowEffectに詳細ヘルプを追加 ( PR [#2392](https://github.com/cwtickle/danoniplus/pull/2392), [#2393](https://github.com/cwtickle/danoniplus/pull/2393), [#2395](https://github.com/cwtickle/danoniplus/pull/2395) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.2.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.1.1...v54.2.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.2.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.2.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.2.0/js/lib/danoni_constants.js) [🔴](https://github.com/cwtickle/danoniplus/blob/v54.2.0/css/danoni_main.css)

## v54.1.1 ([2026-12-14](https://github.com/cwtickle/danoniplus/releases/tag/v54.1.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.1.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.1.1/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.1.1...master#files_bucket)

- 🛠️ danoni_localbinary.jsの呼び出しをファイル起動時に限定するよう変更 ( PR [#2382](https://github.com/cwtickle/danoniplus/pull/2382) )
- 🛠️ リングノートのみの場合の結果画面の速度表記を変更 ( PR [#2383](https://github.com/cwtickle/danoniplus/pull/2383) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.1.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.1.0...v54.1.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.1.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.1.1/js/danoni_main.js)

## v54.1.0 ([2026-12-12](https://github.com/cwtickle/danoniplus/releases/tag/v54.1.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.1.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.1.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.1.0...master#files_bucket)

- ⭐ 速度の曲中変更表示をDisplay設定のプレビューで調整できる機能を実装 ( PR [#2371](https://github.com/cwtickle/danoniplus/pull/2371) )
- 🛠️ 共通ボタンの支援技術対応と、無効状態の表現の統一 ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🛠️ 設定項目・Display の無効化表示の統一 (xxxUse=false / リングのみ譜面) ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🛠️ ヘルプのプレビュー Speed の境界処理を整理 ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🐞 **C)** サブ設定の無効設定がヘッダーから読み込まれず機能していなかった問題を修正 ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) ) <- :boom: [**v45.4.0**](./Changelog-v45#v4540-2026-03-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.1.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.0.0...v54.1.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.1.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.1.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.1.0/js/lib/danoni_constants.js)

## v54.0.0 ([2026-12-08](https://github.com/cwtickle/danoniplus/releases/tag/v54.0.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.0.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.0.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.0.0...master#files_bucket)

- ⭐ プレイ中に最大2倍まで個別加速を行える機能(Home/End)を追加 ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ Speed設定の詳細ヘルプ画面を実装 ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ プレイ中のキーが実質使われないときはキーボードマッププレビューに表示しないよう変更 ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ PgUp/PgDown/Home/Endキーがショートカットキーで使われる状態では、既存のキー割り当て先に使えないよう改善 ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.0.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v53.6.0...v54.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.0.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.0.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.0.0/js/lib/danoni_constants.js)

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/099b696d-9bc5-4ddd-bf85-ce8f7d46e5d3" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/a854a7fb-280b-440e-8adf-1b4a53f622e3" />

| **v54** | [**v53 ->**](./Changelog-v53)  
