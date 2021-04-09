# Changelog (v3)
[**<- v4**](Changelog-v4) | **v3** | [**v2 ->**](Changelog-v2)

## [Warning] 更新終了後の不具合情報
- [更新を終了したバージョンの不具合情報#v3](DeprecatedVersionBugs#v3) を参照

## v3.13.9 ([2019-05-31](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.9))
- 🐞 同時押しの数によって矢印タイミングがずれる問題を修正 ( #323 )

## v3.13.5 ([2019-05-26](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.5))
- 🐞 譜面ヘッダー：titlesizeを64以上に指定すると文字欠けが起こる問題を修正 ( #308 )

## v3.13.4 ([2019-05-21](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.4))
- 🐞 back_dataのフレーム数が小さすぎる場合に画面が止まる問題を修正 ( #305 )

## v3.13.3 ([2019-05-11](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.3))
- 🐞 ライフ回復・ダメージ量計算でフリーズアローのカウントが間違っていたのを修正 ( #284 )

## v3.13.2 ([2019-04-27](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.2))
- 🐞 back_dataでOpacityが機能していない問題を修正 ( #254 )
- 🐞 back_dataでX/Y座標の整数値制限を緩和（小数が使えるように）( #254 )

## v3.13.1 ([2019-04-21](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.1))
- 🐞 startFrameが指定されないときにプレイ画面で止まる問題を修正 ( #250 )

## v3.13.0 ([2019-04-21](https://github.com/cwtickle/danoniplus/releases/tag/v3.13.0))
- 🛠️ ColorTypeがDefault以外の場合、Display:ColorをOFFにするよう修正 ( #247 )

## v3.12.0 ([2019-04-21](https://github.com/cwtickle/danoniplus/releases/tag/v3.12.0))
- ⭐️ キーコンフィグ画面で作品毎の矢印色ではない、
共通デフォルト色を指定できるように変更 (ColorTypeの追加) ( #245 )

## v3.11.1 ([2019-04-17](https://github.com/cwtickle/danoniplus/releases/tag/v3.11.1))
- 🐞 画像ファイル読込(preloadImages)時にjsエラーになる問題を修正 ( #244 )

## v3.11.0 ([2019-04-17](https://github.com/cwtickle/danoniplus/releases/tag/v3.11.0))
- ⭐️ 全ての矢印を判定させていれば、フェードイン位置によらずクリアと見做すように変更 ( #242 ) 
- ⭐️ 譜面ヘッダー「startFrame」について、譜面毎に設定できるように変更 ( #242 )

## v3.10.0 ([2019-04-17](https://github.com/cwtickle/danoniplus/releases/tag/v3.10.0))
- ⭐️ 複数譜面で歌詞表示（wordX_data）が無い場合、自動的に1譜面目のword_dataも見るように変更 ( #240 ) 
- ⭐️ 速度変化、色変化、歌詞表示のセット毎改行区切りに対応 ( #240 )

