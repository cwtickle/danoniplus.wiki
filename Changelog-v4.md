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

## v4.10.5 ([2019-05-26](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.5))
- 🐞 譜面ヘッダー：titlesizeを64以上に指定すると文字欠けが起こる問題を修正 ( #308 )

## v4.10.4 ([2019-05-21](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.4))
- 🐞 back_data, mask_dataのフレーム数が小さすぎる場合に画面が止まる問題を修正 ( #305 ) 
- 🐞 既存キーの譜面から特殊キーへ移るときにリバースの設定がリセットされない問題を修正 ( #305 )

## v4.10.3 ([2019-05-19](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.3))
- 🐞 LocalStorageが設定されていないキーのときにReverseが初期化されない問題を修正 ( #299 ) 

## v4.10.2 ([2019-05-17](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.2))
- 🐞 特殊キーが既存キーと同一の場合に、設定画面で止まる問題を修正 ( #295 ) 

## v4.10.1 ([2019-05-16](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.1))
- 🐞 fadeFrame指定あり・endFrameが無指定のときにendFrameが優先されない場合がある問題を修正 ( #290 ) 

## v4.10.0 ([2019-05-15](https://github.com/cwtickle/danoniplus/releases/tag/v4.10.0))
- ⭐️ 曲中リトライ以外のタイミングで曲の再読み込みを行う仕様に変更 ( #288 )  
- ⭐️ fadeFrameとendFrameが同時指定された場合、endFrameの時間を優先するように変更 ( #289 ) 
- 🛠️ ローディングバーについて、Canvas描画からdiv要素へ変更 ( #288 )

## v4.9.1 ([2019-05-12](https://github.com/cwtickle/danoniplus/releases/tag/v4.9.1))
- 🐞 Display画面からEnterキーで開始すると画面が止まる問題を修正 ( #287 ) 

## v4.9.0 ([2019-05-11](https://github.com/cwtickle/danoniplus/releases/tag/v4.9.0))
- 🛠️ タイトル画面において、Maker, Artistが空のときに空ウィンドウを表示しないように修正 ( #285 ) 
- 🛠️ キーコンフィグ画面において、別キーモード時にデータ保存しない旨のメッセージを追加  ( #285 ) 

## v4.8.1 ([2019-05-11](https://github.com/cwtickle/danoniplus/releases/tag/v4.8.1))
- 🐞 ライフ回復・ダメージ量計算でフリーズアローのカウントが間違っていたのを修正 ( #284 )

## v4.8.0 ([2019-05-10](https://github.com/cwtickle/danoniplus/releases/tag/v4.8.0))
- ⭐️ 11key譜面を11Lkeyとしてプレイできるモードを追加 ( #282 , Issue #281 関連 )  
- ⭐️ 別キープレイを許可するかどうかのフラグ（譜面ヘッダー）を追加 ( #282 ) 
- ⭐️ 11key, 11Lkeyのキーコンパターンの見直し（おにぎりが上段（5key側）に来るパターンを削除）( #282 )
- 🐞 独自キー(keyExtraList)を指定した作品で、複数譜面時に譜面選択できない問題を修正
 
## v4.7.0 ([2019-05-05](https://github.com/cwtickle/danoniplus/releases/tag/v4.7.0))
- ⭐️ タイトルモーション(backtitle_data)において、キーワード指定によりループやフレームジャンプが行えるように変更 ( #279 ) 

## v4.6.2 ([2019-05-04](https://github.com/cwtickle/danoniplus/releases/tag/v4.6.2))
- 🐞 タイトルバック時に速度、ゲージ、リバース設定が初期化されることがある問題を修正 ( #278 )

## v4.6.1 ([2019-05-03](https://github.com/cwtickle/danoniplus/releases/tag/v4.6.1))
- 🐞 キーコンフィグ(ローカル保存中データ)を使用する際、Shuffle配列がコピーされない可能性がある問題を修正 ( #277 )

## v4.6.0 ([2019-05-03](https://github.com/cwtickle/danoniplus/releases/tag/v4.6.0))
- ⭐️ (ドメイン別)キー毎にリバース、キーコンフィグを自動保存する機能を実装 ( #272 ) 
- ⭐️ キーコンフィグ画面において、変更・自動保存色を設定 ( #272 ) 
- ⭐️ ローカルストレージ保存有無ボタンの追加 ( #274 )
- 🐞 キーコンフィグを変更した場合に、変更後のキーコンフィグが既存キーパターンに継承されてしまう問題を修正 ( #274, #275 ) 

## v4.4.1 ([2019-05-02](https://github.com/cwtickle/danoniplus/releases/tag/v4.4.1))
- 🐞 Volumeのカーソル位置をLocalStorageから読み込んだ値に合わせるように修正 ( #270 ) 
- 🐞 startFrameがundefined以外でかつ、未指定の場合にエラーとなる問題を修正 ( #271 ) 

## v4.4.0 ([2019-05-01](https://github.com/cwtickle/danoniplus/releases/tag/v4.4.0))
- ⭐️ タイトル画面に対して背景表示をつける機能 (backtitle_data) を追加 ( #267 ) 
- ⭐️ ローカルストレージを削除(初期化)するボタンを追加 ( #268 )
 