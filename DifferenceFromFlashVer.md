# Flash版との機能差異について
- Dancing☆Onigiri (CW Edition)では基本的にFlash(ParaFla)版の仕様に準拠していますが、  
細かい点が従来と異なります。

- :heavy_check_mark: 対応 / :warning: 一部対応 / :x: 未サポート

## 動作環境

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|動作環境|:heavy_check_mark:<br>Windows, MacOS, <br>Android, iOS (iPadOS)<br>(モバイルはキーボードが<br>使用できる場合に限る)|:warning:<br>Windowsのみ|
|動作ブラウザ|:warning:<br>Chrome, MS Edge, Vivaldi<br>(Blink系)|:warning:<br>IE, Chrome, <br>MS Edge, Vivaldi|
|開発環境|:heavy_check_mark:<br>Windows, MacOS|:warning:<br>Windowsのみ|
|開発言語|JavaScript (ES6), CSS 3|ActionScript 1.0|
|開発ツール|テキストエディター<br>(Visual Studio Code 他)|ParaFla!|
|ローカルプレイ|:heavy_check_mark:|:heavy_check_mark:|
|使用可能音源|:heavy_check_mark:<br>mp3, wav, ogg|:warning:<br>mp3のみ|
|画面最小サイズ|500px x 500px<br>(設定にて変更可)|500px x 400px<br>(設定にて変更可)|
|キーコンフィグ|:heavy_check_mark:|:heavy_check_mark:|

## 譜面データ
- 従来のエディターはほぼそのまま使えます。
- Flash非使用のエディターとして「[Dancing☆Onigiri エディター(CW Edition 対応)](https://github.com/superkuppabros/danoni-editor)」が開発されています。

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|記載場所|htmlファイル直指定<br>もしくは<br>テキストファイル|テキストファイル|
|譜面ファイルの分離|:heavy_check_mark:|:heavy_check_mark:|
|セパレート文字列|&#124;, $, :, ::<br>(&も使用可能だが<br>一部制限あり)|&, $|
|エディター互換|:heavy_check_mark:|:heavy_check_mark:|

## 譜面ヘッダー
- CW Editionの場合、下記の他に数多くの設定が可能です。  
詳細は「[譜面ヘッダー仕様](dos_header)」をご覧ください。
- 移行ツールとして「[Dancing☆Onigiri Chart Converter](https://github.com/cwtickle/danoniplus-converter)」があります。

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|musicTitle (曲名、アーティスト情報)|:heavy_check_mark:|:heavy_check_mark:|
|difData (譜面初期設定)|:heavy_check_mark:|:heavy_check_mark:|
|difStep (difDataの旧形式。キー数)|:x:<br>(変換ツールあり)|:heavy_check_mark:|
|difName (difDataの旧形式。譜面名)|:x:<br>(変換ツールあり)|:heavy_check_mark:|
|speedlock (difDataの旧形式。初期速度)|:x:<br>(変換ツールあり)|:heavy_check_mark:|
|setColor (矢印色設定)|:heavy_check_mark:|:heavy_check_mark:|
|frzColor (フリーズアロー色設定)|:heavy_check_mark:|:heavy_check_mark:|
|startFrame (楽曲フェードイン開始フレーム)|:heavy_check_mark:|:heavy_check_mark:|
|fadeFrame (楽曲フェードアウト開始フレーム)|:heavy_check_mark:|:x:|
|endFrame (楽曲終了フレーム)|:heavy_check_mark:|:x:|
|musicUrl (楽曲ファイルの名前)|:heavy_check_mark:|(ParaFla直指定)|
|tuning (製作者情報)|:heavy_check_mark:|:heavy_check_mark:|
|TwitURL (ツイッター用短縮リンク)|(自動付与)|:heavy_check_mark:|

## オブジェクトの種類

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|矢印|:heavy_check_mark:|:heavy_check_mark:|
|フリーズアロー|:heavy_check_mark:|:heavy_check_mark:|
|ダミー矢印|:heavy_check_mark:|:x:|
|ダミーフリーズアロー|:heavy_check_mark:|:x:|

## 譜面効果
- CW Editionの場合、従来のFlash版の仕様に加えて拡張仕様があります。  
詳細は「[譜面データによる画面効果](dos_effect)」をご覧ください。
- 色変化で使用する矢印番号は一部非互換です。  
「[Dancing☆Onigiri Chart Converter](https://github.com/cwtickle/danoniplus-converter)」のような変換ツールを使ったり、  
[色変化における仕様変更](dos-e0002-colorData#flash版との差異について)に関する記述を参考にしてください。

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|速度変化(全体)|:heavy_check_mark:|:heavy_check_mark:|
|速度変化(個別)|:heavy_check_mark:|:heavy_check_mark:|
|マイナス速度|:heavy_check_mark:|:heavy_check_mark:|
|色変化(全体)|:heavy_check_mark:|:heavy_check_mark:|
|色変化(個別)|:heavy_check_mark:|:heavy_check_mark:|
|歌詞表示|:heavy_check_mark:|:heavy_check_mark:|
|歌詞表示の<br>フェードイン・アウト|:heavy_check_mark:|:x:|
|歌詞表示の<br>表示位置変更|:heavy_check_mark:|:x:|
|歌詞表示の<br>フォント変更|:heavy_check_mark:|:x:|
|背景、マスク表示|:heavy_check_mark:<br>(譜面データ形式で指定)|:warning:<br>(Parafla!にて独自カスタマイズ)|

## プレイ中の設定

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|楽曲フェードイン|:heavy_check_mark:|:heavy_check_mark:|
|楽曲フェードアウト|:heavy_check_mark:|:x:|
|曲中ショートカット|:heavy_check_mark:|:heavy_check_mark:|

## プレイ画面

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|矢印・おにぎりのサイズ|すべて等幅|おにぎりのみ横長|
|おにぎりのシャウト|:x:|:heavy_check_mark:|
|現在の判定数表示|:heavy_check_mark:|:heavy_check_mark:|
|矢印を押したときの<br>判定に応じた色変更|:heavy_check_mark:|:heavy_check_mark:|
|現在のスコア・ランク表示|:x:|:heavy_check_mark:|
|クレジット表示|:heavy_check_mark:|:heavy_check_mark:|
|経過時間・プレイ時間表示|:heavy_check_mark:|:heavy_check_mark:|
|経過時間表示バー|:x:|:heavy_check_mark:|
|ライフ数値|:heavy_check_mark:|:x:|
|Fast/Slowの差分フレーム数|:heavy_check_mark:|:x:|
|ストップ時のキー操作|:heavy_check_mark:|:x:|
|フリーズアローを離したときの<br>猶予フレーム|:heavy_check_mark:|:heavy_check_mark:|

## 作成・プレイ可能なキー数

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|5, 7, 7i, 8, 9A[DP], 9B, <br>11, 11L, 11i, 12, 13[TP],<br>14i, 15A, 15B, 16i, 17|:heavy_check_mark:|:heavy_check_mark:|
|9i, 11W, 14|:heavy_check_mark:|:x:|
|上記以外の独自拡張キー|:heavy_check_mark:|:x:|

## キー数の設定

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|代替キー|:heavy_check_mark:<br>(設定で拡張可)|:heavy_check_mark:<br>(設定で拡張不可)|
|キーコンフィグパターン|:heavy_check_mark:<br>(設定で拡張可)|:heavy_check_mark:<br>(設定で拡張不可)|
|別キーモード|:heavy_check_mark:|:x:|

## オプション

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|難易度選択 (Difficulty)|:heavy_check_mark:|:heavy_check_mark:|
|譜面一覧選択、ランダム選択|:heavy_check_mark:|:x:|
|キー別譜面フィルター|:heavy_check_mark:|:x:|
|速度変更 (Speed)|:heavy_check_mark:|:heavy_check_mark:|
|速度モーション変更 (Motion)|:heavy_check_mark:|:heavy_check_mark:|
|ステップエリア変更 (StepArea)|:warning:<br>(Flatのみ)|:heavy_check_mark:|
|リバース (Reverse)|:heavy_check_mark:|:heavy_check_mark:|
|スクロール拡張 (Scroll)|:heavy_check_mark:|:heavy_check_mark:|
|画面内の非表示化 (Dark)|:heavy_check_mark:<br>(複数個別指定可)|:warning:<br>(パターン指定のみ)|
|矢印の一部非表示化 (Appearance)|:heavy_check_mark:|:heavy_check_mark:|
|ライフゲージの設定 (Gauge)|:heavy_check_mark:<br>(独自ゲージ設定可)|:warning:<br>(ゲージ設定固定)|
|オートプレイ (AutoMode)|:heavy_check_mark:|:heavy_check_mark:|
|ミラー、ランダム (Shuffle)|:heavy_check_mark:|:heavy_check_mark:|
|判定位置の設定 (JudgePos)|:x:|:heavy_check_mark:|
|判定幅の設定 (JudgeRange)|:x:|:heavy_check_mark:|
|Fast/Slow表示 (TimingCheck)|:heavy_check_mark:|:heavy_check_mark:|
|空押し判定有無 (Pgya)|:x:|:heavy_check_mark:|
|矢印色調整 (ColorType)|:heavy_check_mark:|:heavy_check_mark:|

## オプション（環境設定）

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|譜面位置調整 (Adjustment)|:heavy_check_mark:|:heavy_check_mark:|
|速度変化・色変化OFF|:heavy_check_mark:|:heavy_check_mark:|
|フェードイン|:heavy_check_mark:|:heavy_check_mark:|
|音量調整|:heavy_check_mark:|:heavy_check_mark:|

## 譜面情報表示

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|速度変化状況|:heavy_check_mark:<br>(グラフで表示)|:warning:<br>(最大/最小のみ表示)|
|速度変化数|:heavy_check_mark:|:x:|
|譜面密度分布|:heavy_check_mark:|:x:|
|APM|:heavy_check_mark:|:x:|
|プレイ時間|:heavy_check_mark:|:x:|
|総矢印数|:heavy_check_mark:|:x:|
|総フリーズアロー数|:heavy_check_mark:|:x:|
|譜面レベル表示|:heavy_check_mark:|:x:|
|レーン別矢印数|:heavy_check_mark:|:x:|
|3つ押し箇所表示|:heavy_check_mark:|:x:|

## ローカルデータ保存

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|ハイスコア|:heavy_check_mark:|:heavy_check_mark:|
|プレイ・クリア回数|:x:|:heavy_check_mark:|
|リバース設定(キー毎)|:heavy_check_mark:|:x:|
|キーコンフィグ(キー毎)|:heavy_check_mark:|:x:|

## 結果画面

|項目|CW Edition<br>(GitHub)|Flash ver 5.34x<br>(おにぎり☆ぼっくす)|
|----|----|----|
|結果判定数表示|:heavy_check_mark:|:heavy_check_mark:|
|オプション利用状況表示|:heavy_check_mark:|:heavy_check_mark:|
|ハイスコア表示|:heavy_check_mark:|:heavy_check_mark:|
|ハイスコア差分表示|:heavy_check_mark:|:x:|
|リザルトコピー|:heavy_check_mark:<br>(Tweet画面)|:heavy_check_mark:<br>(掲示板/Tweet)|
|リトライ|:heavy_check_mark:|:heavy_check_mark:|
