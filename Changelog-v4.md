# Changelog (v4)
[**<- v5**](Changelog-v5) | **v4** | [**v3 ->**](Changelog-v3)

## [Warning] 更新終了後の不具合情報
- [更新を終了したバージョンの不具合情報#v4](DeprecatedVersionBugs#v4) を参照

## v4.10.22 ([2019-10-08](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.22))
- 🐞 速度変化が同一フレームにあると正常に動作しなくなる不具合を修正 ( #477 )

## v4.10.21 ([2019-10-06](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.21))
- 🐞 エスケープ文字の適用順序誤りを修正 ( #472, #473 )

## v4.10.20 ([2019-09-30](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.20))
- 🐞 エラーウィンドウが表示されない問題を修正 ( #459 )

## v4.10.19 ([2019-09-23](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.19))
- 🐞 ロード画面でEnterを押すと複数回ロードが発生する問題を修正 ( #432 )
- 🐞 メイン画面で曲中リトライキーを連打した場合に譜面がずれることがある問題を修正 ( #433 )

## v4.10.18 ([2019-09-16](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.18))
- 🐞 ゲームオーバー時の200ミリ秒遅延により、ハイスコア表示がおかしくなることがある問題を修正 ( #428 )

## v4.10.17 ([2019-09-15](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.17))
- 🐞 速度変化が補正込みで負のフレームにあるときの不具合を修正 ( #426 )

## v4.10.16 ([2019-08-03](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.16))
- 🐞 back_data, mask_dataで0フレームが指定された場合に動作しないことがある問題を修正 ( #388 )

## v4.10.15 ([2019-07-21](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.15))
- 🐞 リザルト画面で、フェードアウト中にTitleBack/Retryするとフェードアウト状態が引き継がれてしまう問題を修正 ( #384 )

## v4.10.14 ([2019-07-08](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.14))
- 🐞 変更したキーコンフィグ内容が反映されないことがある問題を修正 ( #365 )

## v4.10.13 ([2019-07-06](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.13))
- 🐞 フェードイン時に個別加速が掛からない問題を修正 ( #363 )

## v4.10.12 ([2019-06-27](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.12))
- 🐞 #355 にて直す必要のない条件文を再修正

## v4.10.11 ([2019-06-26](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.11))
- 🐞 通常キー（キーコンフィグ保存済み）が1譜面目、独自キーが2譜面目の場合に譜面の読み込みやキーコンフィグの設定ができない問題を修正 ( #355 )
- 🐞 `danoni_setting.js` の `g_presetGaugeCustom` において0が指定できない問題を修正 ( #355 )

## v4.10.10 ([2019-06-18](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.10))
- 🛠️ フリーズアローの枠外判定の修正・見直し（条件により止まってしまう問題の修正）( #341 )
- 🐞 フリーズアローのみの譜面が再生できない問題を修正 ( #343 )

## v4.10.9 ([2019-05-31](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.9))
- 🐞 同時押しの数によって矢印タイミングがずれる問題を修正 ( #323 )
