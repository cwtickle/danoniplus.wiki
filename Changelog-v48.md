**[English](https://github.com/cwtickle/danoniplus-docs/wiki/Changelog-v48) | Japanese**

[^ Back to All Version List (Security Policy)](https://github.com/cwtickle/danoniplus/security/policy)  
[^ Back to Update Info](./UpdateInfo#-v48-changelog)

[**<- v49**](./Changelog-v49) | **v48** | [**v47 ->**](./Changelog-v47)  
(**🔖 [20 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av48)** )

## 🔃 Files changed (v48)

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js | danoni_main.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/danoni_main.js) | **v48.5.10** |
| /js/lib | danoni_constants.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/danoni_constants.js) | [v48.5.9](./Changelog-v48#v4859-2026-09-13) |
| /css | danoni_main.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/danoni_main.css) | [v48.0.0](./Changelog-v48#v4800-2026-05-17) |
| /skin | danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/skin_css.zip) | [v48.0.0](./Changelog-v48#v4800-2026-05-17) |


<details>
<summary>Changed file list before v47</summary>

| Directory | FileName                                                                                                                                               |                                                                                              | Last Updated                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| /js/lib   | danoni_localbinary.js                                                                                                                                  | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/danoni_localbinary.js) | [v15.1.0](./Changelog-v15#v1510-2020-05-21)    |
| /img      | aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/img.zip)               | [v15.1.0](./Changelog-v15#v1510-2020-05-21)    |

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## [Warning] 更新終了後の不具合情報
- [更新を終了したバージョンの不具合情報#v48](./DeprecatedVersionBugs#v48) を参照

## v48.5.10 ([2026-09-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.10))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.10/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.10/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.10...support/v48#files_bucket)

- 🐞 **C)** カスタムゲージでOriginalとNormalが混在している場合で、Original -> Normalの順にしていてもNormalが表示されてしまう問題を修正 ( PR [#2232](https://github.com/cwtickle/danoniplus/pull/2232), [#2235](https://github.com/cwtickle/danoniplus/pull/2235) ) <- :boom: [**v9.4.0**](./Changelog-v9#v940-2019-10-20)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.10)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.9...v48.5.10#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.10)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.10/js/danoni_main.js)
> / 🎣 [**v51.0.0**](./Changelog-latest#v5100-2026-09-23)

## v48.5.9 ([2026-09-13](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.9))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.9/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.9/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.9...support/v48#files_bucket)

- 🛠️ 結果画面のリザルト画像コピーが失敗する場合のガードを追加 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) )
- 🛠️ キーコンフィグ画面からの離脱時に明示的にdisposeするように変更 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) )
- 🐞 **C)** カラーピッカーの作成処理で入力値のsetColorが10を超えた場合にエラーが出る可能性があった問題を修正 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) ) <- :boom: [**v36.3.0**](./Changelog-v36#v3630-2024-05-08)
- 🐞 **C)** makeInfoWindowに引数が無いことにより、無音時のメッセージ位置が想定と異なる問題を修正 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224), [#2225](https://github.com/cwtickle/danoniplus/pull/2225) ) <- :boom: [**v33.4.0**](./Changelog-v33#v3340-2023-08-27) / [**v33.6.0**](./Changelog-v33#v3360-2023-09-07)
- 🐞 **C)** 選曲画面で、曲の切り替え時に一時的に古い音楽が再生されることがあり、キー設定の操作を繰り返すと、切り離されたプレビューリソースが残ってしまうことがある問題を修正 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) ) <- :boom: [**v41.2.0**](./Changelog-v41#v4120-2025-05-09)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.9)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.8...v48.5.9#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.9)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.9/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.9/js/lib/danoni_constants.js)
> / 🎣 [**v50.5.0**](./Changelog-v50#v5050-2026-09-13)

## v48.5.8 ([2026-08-20](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.8))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.8/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.8/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.8...support/v48#files_bucket)

- 🐞 **A)** 初回プレイ時、別タブから復帰時などのケースで音源のオフセットずれが起きる問題を修正 ( PR [#2199](https://github.com/cwtickle/danoniplus/pull/2199) ) <- :boom: **initial**

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.8)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.7...v48.5.8#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.8)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.8/js/danoni_main.js)
> / 🎣 [**v49.6.1**](./Changelog-v49#v4961-2026-08-20)

## v48.5.7 ([2026-08-12](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.7))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.7/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.7/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.7...support/v48#files_bucket)

- 🐞 **C)** カスタムキー定義のlayerTransX適用時、符号の変換処理が一部間違っている問題を修正 ( PR [#2189](https://github.com/cwtickle/danoniplus/pull/2189) ) <- :boom: [**v39.1.0**](./Changelog-v39#v3910-2025-02-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.7)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.6...v48.5.7#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.7)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.7/js/danoni_main.js)
> / 🎣 [**v49.4.2**](./Changelog-v49#v4942-2026-08-12)

## v48.5.6 ([2026-08-01](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.6))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.6/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.6/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.6...support/v48#files_bucket)

- 🐞 **B)** 11key, 11Lkeyの一部の別キーモードで割当先の譜面がおかしくなる問題を修正 ( PR [#2180](https://github.com/cwtickle/danoniplus/pull/2180), [#2181](https://github.com/cwtickle/danoniplus/pull/2181) ) <- :boom: [**v44.1.0**](./Changelog-v44#v4410-2026-02-08)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.6)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.5...v48.5.6#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.6)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.6/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.6/js/lib/danoni_constants.js)
> / 🎣 [**v49.3.3**](./Changelog-v49#v4933-2026-08-01)

## v48.5.5 ([2026-07-31](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.5))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.5/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.5/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.5...support/v48#files_bucket)

- 🐞 **B)** カスタムキー定義のlayerTransXについて、Reverse設定時に想定しない方向へステップゾーンや矢印が表示される問題を修正 ( PR [#2178](https://github.com/cwtickle/danoniplus/pull/2178) ) <- :boom: [**v39.1.0**](./Changelog-v39#v3910-2025-02-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.5)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.4...v48.5.5#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.5)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.5/js/danoni_main.js)
> / 🎣 [**v49.3.2**](./Changelog-v49#v4932-2026-07-31)

## v48.5.4 ([2026-07-18](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.4))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.4/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.4/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.4...support/v48#files_bucket)

- 🐞 **C)** Ex-Setting画面で設定名が短い場合に、拡張ボタンの有無に応じてフォントサイズが変わるべきところ変わらなかった問題を修正 ( PR [#2174](https://github.com/cwtickle/danoniplus/pull/2174) ) <- :boom: [**v46.0.0**](./Changelog-v46#v4600-2026-03-12)
- 🐞 **C)** 拡張設定ボタンがある場合に、設定名が長いと通常ボタン側のラベル幅に収まらない問題を修正 ( PR [#2174](https://github.com/cwtickle/danoniplus/pull/2174) ) <- :boom: [**v46.0.0**](./Changelog-v46#v4600-2026-03-12)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.4)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.3...v48.5.4#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.4)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.4/js/danoni_main.js)
> / 🎣 [**v49.3.1**](./Changelog-v49#v4931-2026-07-18)

## v48.5.3 ([2026-07-04](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.3))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.3/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.3/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.3...support/v48#files_bucket)

- 🐞 **B)** iPadOSかつSafariの場合のみプレイ中の音が鳴らない問題を修正 ( PR [#2163](https://github.com/cwtickle/danoniplus/pull/2163) ) <- :boom: [**v10.1.0**](./Changelog-v10#v1010-2019-11-10)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.3)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.2...v48.5.3#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.3)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.3/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.3/js/lib/danoni_constants.js)
> / 🎣 [**v49.1.1**](./Changelog-v49#v4911-2026-07-04)

## v48.5.2 ([2026-06-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.2...support/v48#files_bucket)

- 🐞 **C)** 設定画面のヘルプボタンにより譜面名がボタンに重なる場合がある問題を修正 ( PR [#2157](https://github.com/cwtickle/danoniplus/pull/2157) ) <- :boom: [**v48.5.0**](./Changelog-v48#v4850-2026-06-14)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.1...v48.5.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.2/js/danoni_main.js)

---

## v48.5.1 ([2026-06-15](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.1...support/v48#files_bucket)

- 🛠️ キーモードの説明リンクについて、別キーモードの表示に対応 ( PR [#2152](https://github.com/cwtickle/danoniplus/pull/2152) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.0...v48.5.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.1/js/danoni_main.js)

## v48.5.0 ([2026-06-14](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.0...support/v48#files_bucket)

- ⭐ 設定画面のDifficulty設定の近くに選択中の譜面のキーモードの説明リンクを追加 ( PR [#2149](https://github.com/cwtickle/danoniplus/pull/2149), [#2150](https://github.com/cwtickle/danoniplus/pull/2150) )
- 🛠️ 言語別のラベル・メッセージ処理位置を変更 ( PR [#2149](https://github.com/cwtickle/danoniplus/pull/2149) )
- 🛠️ HTMLを直接設定不要なdiv要素を見直し・分割 ( PR [#2148](https://github.com/cwtickle/danoniplus/pull/2148) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.2...v48.5.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.0/js/lib/danoni_constants.js)

## v48.4.2 ([2026-06-06](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.2...support/v48#files_bucket)

- 🛠️ キーコンフィグのキーボードマッププレビューにおけるコードの整理 ( PR [#2144](https://github.com/cwtickle/danoniplus/pull/2144), [#2145](https://github.com/cwtickle/danoniplus/pull/2145) )
- 🛠️ キー別のShapeパターンが複数無い場合のキーコンフィグ画面の表示を改善 ( PR [#2146](https://github.com/cwtickle/danoniplus/pull/2146) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.1...v48.4.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.2/js/danoni_main.js)

## v48.4.1 ([2026-06-05](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.1...support/v48#files_bucket)

- 🛠️ Display、キーコンフィグ画面のプレビュー周りのコード整理 ( PR [#2141](https://github.com/cwtickle/danoniplus/pull/2141), [#2142](https://github.com/cwtickle/danoniplus/pull/2142) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.0...v48.4.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.1/js/danoni_main.js)

## v48.4.0 ([2026-06-02](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.0...support/v48#files_bucket)

- ⭐ Display設定のプレビューでOpacity, HitPositionの内容を可視化するように変更 ( PR [#2137](https://github.com/cwtickle/danoniplus/pull/2137) )
- ⭐ 背景の明暗に合わせてDisplay設定のプレビューが変わるように変更 ( PR [#2138](https://github.com/cwtickle/danoniplus/pull/2138), [#2139](https://github.com/cwtickle/danoniplus/pull/2139) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.3.0...v48.4.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.4.0/js/lib/danoni_constants.js)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/8ceafafa-66df-4ce3-9bf0-c7c5109c7347" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/30156c86-6dd7-46b1-bc79-fa1de726f597" />

## v48.3.0 ([2026-05-31](https://github.com/cwtickle/danoniplus/releases/tag/v48.3.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.3.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.3.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.3.0...support/v48#files_bucket)

- ⭐ ショートカット表示をDisplay設定のプレビューで調整できる機能を実装 ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- ⭐ ショートカット表示の初期位置及び判定キャラクタのX座標を制御する譜面ヘッダーを追加 ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- ⭐ ローカルストレージにDisplay設定のプレビューで調整した座標を追加 ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- 🛠️ Display設定のプレビュー機能周りのコード整理 ( PR [#2134](https://github.com/cwtickle/danoniplus/pull/2134) )
- 🐞 **C)** Display設定のプレビューでのドラッグ時にカーソルの位置が完全に追従しない問題を修正 ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) ) <- :boom: [**v48.0.0**](./Changelog-v48#v4800-2026-05-17)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.3.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.2.0...v48.3.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.3.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.3.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.3.0/js/lib/danoni_constants.js)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/a67bd97e-ed1e-409e-89ea-d607f5d944bf" />

## v48.2.0 ([2026-05-30](https://github.com/cwtickle/danoniplus/releases/tag/v48.2.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.2.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.2.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.2.0...support/v48#files_bucket)

- ⭐ Display設定のプレビュー用にカスタム関数を追加 ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )
- ⭐ プレイ画面にゲージ設定名を表示するよう変更 ( PR [#2129](https://github.com/cwtickle/danoniplus/pull/2129) )
- ⭐ Display設定のプレビューにゲージ設定名とFrzReturn用ゲージの表示を追加 ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )
- 🛠️ データ管理画面で何も選択していない場合に別のメッセージを出すように変更 ( PR [#2128](https://github.com/cwtickle/danoniplus/pull/2128) )
- 🛠️ Display設定のプレビューでのドラッグ周りの処理を整理 ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.2.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.2...v48.2.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.2.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.2.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.2.0/js/lib/danoni_constants.js)<br>:heart: chip

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/a937c626-4066-4ad9-9e5b-bd4f6c9f62fa" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/fa6e71f0-9275-4f47-8050-98beebf44610" />

## v48.1.2 ([2026-05-26](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.2...support/v48#files_bucket)

- 🐞 **C)** keyGroupOrderで指定した部分キーが空のときに無限ループが発生する問題を修正 ( PR [#2126](https://github.com/cwtickle/danoniplus/pull/2126) ) <- :boom: [**v35.1.0**](./Changelog-v35#v3510-2024-02-03)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.1...v48.1.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.2/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.2/js/lib/danoni_constants.js)<br>:heart: MFV2 ( @MFV2 ), ★ぞろり★

## v48.1.1 ([2026-05-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.1...support/v48#files_bucket)

- 🛠️ Display設定のショートカットキーの割り当てを変更 ( PR [#2124](https://github.com/cwtickle/danoniplus/pull/2124) )
- 🛠️ Display設定のマウスオーバー時のメッセージを一部変更 ( PR [#2124](https://github.com/cwtickle/danoniplus/pull/2124) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.0...v48.1.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.1/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.1/js/lib/danoni_constants.js)

## v48.1.0 ([2026-05-20](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.0...support/v48#files_bucket)

- ⭐ Display設定のプレビュー機能を追加、判定位置を変更する機能を実装 ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- ⭐ Display設定の一部機能（Judgment/FastSlow, Background/Lyrics）を統合 ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- ⭐ Opacity設定について、Hidden+/Sudden+のフィルターバーを対象から除外するよう変更 ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- 🛠️ Display設定のボタンの高さや位置を変更 ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- 🛠️ 設定オブジェクト周りのコード整理 ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.0.0...v48.1.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.0/js/lib/danoni_constants.js)<br>:heart: イトトン (@ittn-exe)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/ddb07542-76fa-4215-8e55-234afcfb6746" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/3a3f9eee-03ba-4108-934b-44d029d11564" />

## v48.0.0 ([2026-05-17](https://github.com/cwtickle/danoniplus/releases/tag/v48.0.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.0.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.0.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.0.0...support/v48#files_bucket)

- ⭐ 判定系のカスタム関数の引数にレーン番号を追加 ( PR [#2114](https://github.com/cwtickle/danoniplus/pull/2114) )
- ⭐ 色変化(ncolor_data)の0フレーム時の色をキーコンフィグ画面に一部反映する仕様を追加 ( PR [#2117](https://github.com/cwtickle/danoniplus/pull/2117), [#2118](https://github.com/cwtickle/danoniplus/pull/2118) )
- ⭐ 譜面明細子画面、FrzReturn用ゲージのCSSカスタムプロパティを分離 ( PR [#2119](https://github.com/cwtickle/danoniplus/pull/2119) )
- 🛠️ ColorTypeでカラーパレット表示時にキーコンフィグ画面に警告メッセージを表示する仕様に変更 ( PR [#2115](https://github.com/cwtickle/danoniplus/pull/2115), [#2116](https://github.com/cwtickle/danoniplus/pull/2116) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.0.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v47.6.4...v48.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.0.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.0.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.0.0/js/lib/danoni_constants.js)[🔴](https://github.com/cwtickle/danoniplus/blob/v48.0.0/css/danoni_main.css)<br>:heart: apoi, FUJI

[**<- v49**](./Changelog-v49) | **v48** | [**v47 ->**](./Changelog-v47)  
