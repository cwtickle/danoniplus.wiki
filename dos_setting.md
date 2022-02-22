# 共通設定ファイル仕様
- 作品の共通設定については`danoni_setting.js`で設定することができます。
- グループごとに共通設定を分けることが可能です。詳細は譜面ヘッダー：[settingType](dos-h0056-settingType)をご覧ください。
- 対応する譜面ヘッダーがある場合は、譜面ヘッダーの値が優先されます。

## 設定可能項目

|カテゴリー|設定項目|
|----|----|
|[制作者クレジット](dos-s0001-makerInfo)|**tuning** (譜面製作者名) / **tuningUrl** (譜面製作者URL)|
|[カスタムファイル設定](dos-s0002-customFile)|**skinType** (デフォルトスキン) / **customJs** (カスタムJS) / **customCss** (カスタムCss) / **syncBackPath** (背景・マスクモーションで使う画像パスの基準フォルダ設定)|
|[ゲージ設定](dos-s0003-initialGauge)|**gauge** (デフォルトのゲージ設定) / **gaugeCustom** (デフォルト以外のゲージ値の初期設定) / **gaugeList** (カスタムゲージリスト)|
|[フリーズアロー設定](dos-s0004-frzArrow)|**frzColors** (フリーズアローのデフォルト色セットの利用有無) / <br>**frzScopeFromAC** (矢印色変化に対応してフリーズアロー色を追随する範囲の設定) / **frzStartjdgUse** (フリーズアローの始点判定設定)|
|[デフォルトデザイン・画像設定](dos-s0005-defaultDesign)|**customDesignUse** (デフォルトデザインの使用有無設定) / **imageSets** (デフォルト画像セットの設定) / **overrideExtension** (デフォルト画像の拡張子設定) / **customImageList** (追加指定する画像のリスト)|
|[オプション有効化](dos-s0006-settingUse)|settingUse (オプション有効化設定)|
|[プレイ画面制御](dos-s0007-viewControl)|**wordAutoReverse** (Reverse時の歌詞の自動反転制御設定) / **unStockCategories** (フェードイン前のデータを保持しない種別の設定) / **stockForceDelList** (フェードイン前のデータを保持しないパターンの設定)|
|[リザルトデータ](dos-s0008-resultVals)|**resultFormat** (リザルトデータのフォーマット設定) / **resultVals** (リザルトデータ用のカスタム変数群)|
|[ラベルテキスト・メッセージの上書き](dos-s0009-labelUpdate)|**lblName** (ラベルテキスト設定) / **msg** (オンマウステキスト、確認メッセージ定義設定) /  **lblRenames** (設定名の上書き可否設定)|
|[カスタムキー定義](dos-s0010-customKeys)|**keysData** (共通カスタムキー定義)|


## 更新履歴（共通）

|Version|変更内容|
|----|----|
|[v26.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.0)|・共通設定ファイルで使用する変数名を g_presetObj へ統合|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|・共通設定ファイルの変更、分割設定（-> [settingType](dos-h0056-settingType)）の実装|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|・初期実装|