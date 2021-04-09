# Changelog (v5)
[**<- v6**](Changelog-v6) | **v5** | [**v4 ->**](Changelog-v4)

## [Warning] 更新終了後の不具合情報
- [更新を終了したバージョンの不具合情報#v5](DeprecatedVersionBugs#v5) を参照

## v5.12.17 ([2019-12-14](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.17))
- 🛠️ Localhost時にフレーム数を表示するように変更 ( #561 )
- 🛠️ ラベルのID重複を解消 ( #545, #546, #562 )
- 🛠️ fileでも起動可能なようにcrossorigin属性の付加条件を変更 ( #564 )

## v5.12.16 ([2019-11-11](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.16))
- 🐞 MacOS, iOS (Safari)においてWeb Audio APIが動作しない問題を修正 ( #523, #525, #527 )

## v5.12.14 ([2019-10-12](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.14))
- 🐞 低速時かつフリーズアロー開始判定時にPF判定が早まる問題を修正 ( #481 )

## v5.12.13 ([2019-10-08](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.13))
- 🐞 速度変化が同一フレームにあると正常に動作しなくなる不具合を修正 ( #477 )

## v5.12.12 ([2019-10-06](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.12))
- 🐞 エスケープ文字の適用順序誤りを修正 ( #472, #473 )

## v5.12.11 ([2019-09-30](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.11))
- 🐞 エラーウィンドウが表示されない問題を修正 ( #459 )

## v5.12.10 ([2019-09-23](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.10))
- 🐞 ロード画面でEnterを押すと複数回ロードが発生する問題を修正 ( #432 )
- 🐞 メイン画面で曲中リトライキーを連打した場合に譜面がずれることがある問題を修正 ( #433 )

## v5.12.9 ([2019-09-16](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.9))
- 🐞 ゲームオーバー時の200ミリ秒遅延により、ハイスコア表示がおかしくなることがある問題を修正 ( #428 )

## v5.12.8 ([2019-09-15](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.8))
- 🐞 速度変化が補正込みで負のフレームにあるときの不具合を修正 ( #426 )

## v5.12.7 ([2019-08-03](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.7))
- 🐞 back_data, mask_dataで0フレームが指定された場合に動作しないことがある問題を修正 ( #388 )

## v5.12.6 ([2019-07-21](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.6))
- 🐞 リザルト画面で、フェードアウト中にTitleBack/Retryするとフェードアウト状態が引き継がれてしまう問題を修正 ( #384 )

## v5.12.5 ([2019-07-08](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.5))
- 🐞 変更したキーコンフィグ内容が反映されないことがある問題を修正 ( #365 )

## v5.12.4 ([2019-07-06](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.4))
- 🐞 フェードイン時に個別加速が掛からない問題を修正 ( #363 )

## v5.12.3 ([2019-06-26](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.3))
- 🐞 通常キー（キーコンフィグ保存済み）が1譜面目、独自キーが2譜面目の場合に譜面の読み込みやキーコンフィグの設定ができない問題を修正 ( #355 )
- 🐞 `danoni_setting.js` の `g_presetGaugeCustom` において0が指定できない問題を修正 ( #355 )

## v5.12.2 ([2019-06-18](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.2))
- 🐞 フリーズアローのみの譜面が再生できない問題を修正 ( #343 )

## v5.12.1 ([2019-06-17](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.1))
- 🛠️ フリーズアローの枠外判定の修正・見直し（条件により止まってしまう問題の修正）( #341 )
- 🐞 矢印の内側を塗りつぶす機能 ( #340 ) で、全体色変化時に矢印内側を含む全体が塗りつぶされる問題を修正 ( #341 )

## v5.12.0 ([2019-06-14](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.0))
- ⭐️ 通常矢印の内側を塗りつぶす機能を追加 ( #339, #340 )

## v5.11.0 ([2019-06-10](https://github.com/cwtickle/danoniplus/releases/tag/v5.11.0))
- ⭐️ PageUp/PageDown/End/Homeをキーブロック対象に追加 ( #336 )
- ⭐️ キー毎にタイトルバック、リトライ用ショートカットキーの指定を行えるように変更 ( #337 )

## v5.10.0 ([2019-06-09](https://github.com/cwtickle/danoniplus/releases/tag/v5.10.0))
- ⭐️ フリーズアローの許容フレームを譜面ヘッダーから指定できるように変更 ( #333 )
- ⭐️ プレイ中のショートカットキーを設定できるように変更 ( #334 )

## v5.9.0 ([2019-06-09](https://github.com/cwtickle/danoniplus/releases/tag/v5.9.0))
- ⭐️ 特殊キーの折り返し位置（下段終了位置）を指定できるように変更 ( #331 )
- 🛠️ キーコンフィグ周りのコードを整理 ( #331 )

## v5.8.1 ([2019-06-08](https://github.com/cwtickle/danoniplus/releases/tag/v5.8.1))
- 🐞 ステップゾーン位置がずれている問題を修正 ( #330 )

## v5.8.0 ([2019-06-01](https://github.com/cwtickle/danoniplus/releases/tag/v5.8.0))
- ⭐️ 譜面データのURIデコードに対応 ( #328 )
- ⭐️ 譜面データの&区切り可否の切替機能を追加 ( #328 )
- 🛠️ setVal関数のboolean対応 ( #328 )
- 🛠️ 外部dos読み込み処理中の&を|に置き換えるreplaceを削除 ( #328 )

## v5.7.0 ([2019-06-01](https://github.com/cwtickle/danoniplus/releases/tag/v5.7.0))
- ⭐️ フリーズアロー開始判定の実装 ( #324 )
- ⭐️ 見かけフレーム数(g_scoreObj.baseFrame)の実装 ( #324 )
- 🛠️ デフォルト背景画像描画のスクリプトを集約 ( #325 )

## v5.6.6 ([2019-05-31](https://github.com/cwtickle/danoniplus/releases/tag/v5.6.6))
- 🐞 歌詞表示のフェードイン・アウトのモーションが想定より早くなる問題を修正 ( #321 )
- 🐞 同時押しの数によって矢印タイミングがずれる問題を修正 ( #323 )
