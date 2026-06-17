**[English](https://github.com/cwtickle/danoniplus-docs/wiki/ObjectReferenceIndex) | Japanese**

| [< ID一覧](./IdReferenceIndex) | **オブジェクト一覧** | [オブジェクト構成・ボタン >](./DOM) |

# オブジェクトリファレンス
- Base Version: [**v48.5.1**](./Changelog-latest#v4851-2026-06-15)

> このドキュメントはカスタムJS（`g_customJsObj` 経由）から利用できる、主要なオブジェクト・関数を対象としています。内部処理専用のものは原則省略しています。

-> 過去のページは[こちら](ObjectReferenceIndex-v41)

---

## 主要オブジェクト

### ゲームデータ
- [g_rootObj](./obj-v0001-g_rootObj) — 譜面データ（dosデータ）の生データ
- [**g_headerObj**](./obj-v0002-g_headerObj) — 譜面ヘッダー解析後の設定値
- [**g_keyObj**](./obj-v0003-g_keyObj) — キー定義（パターン・配置・色・シャッフルグループ等）
- [**g_stateObj**](./obj-v0004-g_stateObj) — プレイ中の各種状態（速度・ゲージ・オプション等）
- [g_scoreObj](./obj-v0005-g_scoreObj) — 譜面データ（矢印・フリーズアロー・モーション等）
- [g_detailObj](./obj-v0008-g_detailObj) — 譜面詳細情報（密度・速度データ等）
- [g_wordObj](./obj-v0009-g_wordObj) — 歌詞表示状態管理
- [**g_attrObj**](./obj-v0010-g_attrObj) — 矢印・フリーズアロー個別の属性（位置・色・カウンタ等）
- [g_workObj](./obj-v0027-g_workObj) — メイン画面の動的ワーク変数（ステップゾーン位置・スクロール方向等）
- [g_resultObj](./obj-v0011-g_resultObj) — 判定カウンタ・スコア・コンボ等のリザルトデータ
- [g_presetObj](./dos_setting) — 共通設定ファイル（`danoni_setting.js`）の設定値
- [g_loadObj](./obj-v0006-g_loadObj) — ファイル読み込み状態管理

### 設定・オプション
- [**g_settings**](./obj-v0025-g_settings) — 設定画面の各種リスト・カーソル位置管理
- [g_gaugeOptionObj](./obj-v0007-g_gaugeOptionObj) — ゲージ設定オプション
- [g_rankObj](./obj-v0013-g_rankObj) — ランク条件・色定義
- [g_judgObj](./obj-v0028-g_judgObj) — 判定幅の設定値

### UI・表示
- [**g_lblNameObj** / g_lang_lblNameObj](./obj-v0015-g_lblNameObj) — ラベル文字列定義（多言語対応）
- [**g_msgObj** / g_lang_msgObj](./obj-v0016-g_msgObj) — オンマウス・確認メッセージ定義
- [g_msgInfoObj](./obj-v0024-g_msgInfoObj) — 警告・情報メッセージ定義
- [g_errMsgObj](./obj-v0026-g_errMsgObj) — 画面別エラーメッセージ管理
- [g_cssObj](./fnc-c0004-createCss2Button) — CSS クラス名定数
- [g_hidSudObj / g_hidSudFunc](./obj-v0014-g_hidSudObj) — Hidden+/Sudden+ の状態・表示管理
- g_graphColorObj — グラフ・ゲージの色定義
- g_emojiObj — 絵文字定数

### ショートカット・ボタン制御
- [**g_shortcutObj**](./obj-v0017-g_shortcutObj) — 画面別ショートカットキー定義
- [**g_btnWaitFrame**](./obj-v0020-g_btnWaitFrame) — ボタン・ショートカット有効化タイミング
- [g_btnPatterns](./obj-v0021-g_btnPatterns) — 画面別の主要ボタンリスト
- [**g_btnAddFunc** / **g_cxtAddFunc**](./obj-v0018-g_btnAddFunc) — ボタンへの処理追加
- [**g_btnDeleteFlg** / **g_cxtDeleteFlg**](./obj-v0019-g_btnDeleteFlg) — ボタン処理の無効化フラグ

### カスタム関数フック
- [**g_customJsObj**](./AboutCustomFunction) — カスタムJS の挿入ポイント（タイトル・メイン・結果等）
- [**g_skinJsObj**](./AboutCustomFunction) — スキンJS の挿入ポイント

### アニメーション・モーション
- g_animationData — アニメーション種別リスト（`back`, `mask`, `style`）
- g_animationFunc — アニメーション生成・描画関数群（`.make`, `.draw`, `.drawMain`）
- g_shuffleFunc — シャッフル処理関数Map（`Mirror`, `Random`等）
- g_motionFunc — モーションオプション処理関数Map
- g_playWindowFunc — PlayWindowオプション処理関数Map
- g_stepAreaFunc — StepAreaオプション処理関数Map
- g_shakingFunc — Shakingオプション処理関数Map
- g_effectFunc — Effectオプション処理関数Map
- g_frzReturnFunc — FrzReturnオプション処理関数Map

### 変換・定数
- g_escapeStr — 文字列置換ペアの定義集
- g_kCd — キーコード→表示名マッピング
- g_kCdN — キーコード→`KeyboardEvent.code` マッピング
- g_posObj — ステップゾーン位置・到達距離
- g_diffObj — 判定位置・ショートカット表示位置の補正値
- g_imgObj — 画像パス管理
- g_typeLists — 矢印・色変化等の種別リスト定数
- g_limitObj — 各種サイズ・フォントサイズ定数
- g_templateObj — リザルトフォーマットのデフォルト定義
- g_pointAllocation — スコア計算の配点定義

---

## 主要関数

### 要素・属性操作
- [**$id** (_id)](./fnc-c0014-id) — `document.getElementById(_id).style` を返す
- [**multiAppend** (_baseObj, ...rest)](./fnc-c0042-multiAppend) — 複数の子要素を一括 `append`
- setAttrs (_baseObj, { ...rest }) — 複数属性を一括設定
- convertStrToVal (_str) — 文字列中の `{変数名}` を展開
- wUnit (_val, _unitName=`px`) — 数値に単位を付けた文字列を返す

### 値・型変換
- [**hasVal** (_data, ...strs)](./fnc-c0017-hasVal) — 値が存在するか（`undefined`・空文字列を除外）
- **hasValN** (_data, ...strs) — `null` も除外した存在チェック
- [**setVal** (_checkStr, _default, _type)](./fnc-c0001-setVal) — 型変換付きの値取得
- setBoolVal (_val, _defaultVal) — boolean 型への変換
- setIntVal (_val, _defaultVal) — 整数への変換
- boolToSwitch (_condition) — `true/false` → `"ON"/"OFF"` 変換
- [toCapitalize (_str)](./fnc-c0015-toCapitalize) — 先頭のみ大文字化
- [roundZero (_num, _init)](./fnc-c0016-roundZero) — 0未満を `_init` に丸める
- nextPos (_basePos, _num, _length) — 循環インデックス計算
- **sumData** (_array) — 配列の合計値
- fillArray (_length, _val=0) — 指定値で埋めた配列を作成
- makeDedupliArray (_array1, ..._arrays) — 重複排除した配列を作成
- [checkDuplicatedObjects (_obj)](./fnc-c0038-checkDuplicatedObjects) — 多重配列が存在しない場合は作成、存在する場合は重複を避けて配列を作成
- makeBaseArray (_array, _minLength, _defaultVal) — 最小長を保証した配列作成
- [**listMatching** (_str, _list, { prefix, suffix })](./fnc-c0006-listMatching) — 部分一致検索
- [**fuzzyListMatching** (_str, _headerList, _footerList)](./fnc-c0039-fuzzyListMatching) — 前方・後方一致の組み合わせ検索
- [**replaceStr** (_str, _pairs)](./fnc-c0046-replaceStr) — 文字列の一括置換
- [**escapeHtml** (_str, _escapeList)](./fnc-c0032-escapeHtml) — HTMLエスケープ
- [**escapeHtmlForEnabledTag** (_str)](./fnc-c0032-escapeHtml) — タグ許容版エスケープ
- [**unEscapeHtml** (_str)](./fnc-c0033-unEscapeHtml) — エスケープを元に戻す
- [**splitLF** (_str)](./fnc-c0045-splitLF) — 改行コード区切りで配列化
- [**splitLF2** (_str, _delim)](./fnc-c0045-splitLF#splitlf2) — 改行→区切り文字に変換して配列化
- getCurrentNo (_list, _target) — 配列内の位置を返す（未発見時は0）

### ファイル・リンク
- [**openLink** (_url)](./fnc-c0018-openLink) — 外部リンクを新規タブで開く
- [**loadScript2** (_url, _requiredFlg, _charset)](./fnc-c0010-loadScript) — JSファイルの非同期読み込み
- [importCssFile2 (_href)](./fnc-c0020-importCssFile) — CSSファイルの読み込み
- [preloadFile (_as, _href, _type, _crossOrigin)](./fnc-c0019-preloadFile) — リソースのプリロード
- [**getFilePath** (_fileName, _directory)](./fnc-c0037-getFilePath) — ファイルパスとディレクトリへの分解
- [**checkImage** (_str)](./fnc-c0026-checkImage) — 画像ファイルの拡張子チェック

### 色・グラデーション
- [**makeColorGradation** (_colorStr, { _defaultColorgrd, _colorCdPaddingUse, _objType, _shadowFlg })](./fnc-c0036-makeColorGradation) — グラデーション文字列の生成
- [colorToHex (_color)](./fnc-c0027-colorToHex) — 色名→カラーコード変換
- [colorNameToCode (_color)](./fnc-c0040-colorNameToCode) — Canvas経由の色名変換
- [**checkLightOrDark** (_colorStr)](./fnc-c0041-checkLightOrDark) — 明色・暗色の判定
- isColorCd (_str) — カラーコード（`#`始まり）かどうかの判定

### フォント・テキスト
- [getBasicFont (_priorityFont)](./fnc-c0029-getBasicFont) — ゲーム基本フォント文字列の生成
- [**getFontSize2** (_str, _maxWidth, { font, maxSiz, minSiz })](./fnc-c0009-getFontSize) — 幅に収まる最大フォントサイズを返す
- getStrWidth (_str, _fontsize, _font) — 文字列の描画幅を取得
- getStrHeight (_str, _fontsize, _font) — 文字列の描画の高さを取得

### UI要素の生成
- [**createDivCss2Label** (_id, _text, { x, y, w, h, siz, align, ...rest }, ..._classes)](./fnc-c0002-createDivCss2Label) — テキスト付きdiv要素の生成
- [**createColorObject2** (_id, { x, y, w, h, rotate, styleName, ...rest }, ..._classes)](./fnc-c0003-createColorObject2) — 矢印・マスク画像付きdiv要素の生成
- [**createEmptySprite** (_parentObj, _newObjId, { x, y, w, h, title, ...rest }, ..._classes)](./fnc-c0043-createEmptySprite) — 空のスプライト（div）の生成
- [**createCss2Button** (_id, _text, _func, { x, y, w, h, siz, align, title, resetFunc, cxtFunc, ...rest }, ..._classes)](./fnc-c0004-createCss2Button) — ボタン要素の生成
- [**changeStyle** (_id, { x, y, w, h, siz, align, title, ...rest })](./fnc-c0005-changeStyle) — 既存要素のスタイル一括変更
- [**deleteChildspriteAll** (_parentObjName)](./fnc-c0022-deleteChildspriteAll) — 子要素を全削除（イベントリスナーも解除）
- deleteDiv (_parentId, _idName) — 指定要素を削除
- createImg (_id, _imgPath, _x, _y, _width, _height) — img要素を含むdivの生成
- createColorPicker (_parentObj, _id, _func, { x, y }) — カラーピッカーの生成
- getTitleDivLabel (_id, _titlename, _x, _y) — タイトル文字ラベルの生成
- createDescDiv (_id, _str, { altId, siz }) — 補足説明ラベルの生成
- makePlayButton (_func) — PLAYボタンの生成

### 画面・スプライト管理
- [**clearWindow** (_redrawFlg, _customDisplayName)](./fnc-c0021-clearWindow) — 画面クリアと背景再描画
- createMultipleSprite (_baseName, _num) — 階層スプライトの生成（back/maskSprite等）
- makeBgCanvas (_ctx, { w, h }) — Canvas背景の描画

### transform・座標管理
- [**addTransform** (_id, _transformId, _transform, _priority)](./fnc-c0047-addTransform) — 要素のtransformを追加・変更
- delTransform (_id, _transformId) — 指定transformを削除
- getTransform (_id, _transformId) — 指定transformの値を取得
- [**addX** (_id, _typeId, _x, { overwrite, priority })](./fnc-c0048-addXY) — X方向の座標加算
- [**addY** (_id, _typeId, _y, { overwrite, priority })](./fnc-c0048-addXY) — Y方向の座標加算
- [**addXY** (_id, _typeId, _x, _y, { overwrite, priority })](./fnc-c0048-addXY) — XY方向の座標加算
- delX / delY / delXY (_id, _typeId) — 座標加算の削除
- rotateXY (_x, _y, _angleDeg) — 座標の回転変換

### ショートカット・キー操作
- [**setShortcutEvent** (_displayName, _func, { displayFlg, dfEvtFlg })](./fnc-c0035-setShortcutEvent) — ショートカットキーの有効化
- [**createScText** (_obj, _settingLabel, { displayName, dfLabel, targetLabel, x, y, w, siz })](./fnc-c0008-createScText) — ショートカットキー表示ラベルの作成
- [**commonKeyDown** (_evt, _displayName, _func, _dfEvtFlg)](./fnc-c0007-commonKeyDown) — キー押下時の汎用処理
- [**keyIsDown** (_keyCode)](./fnc-c0023-keyIsDown) — キーの押下状態チェック
- keyIsShift () — Shiftキー押下チェック

### 通知・メッセージ
- [**makeWarningWindow** (_text, { resetFlg, backBtnUse })](./fnc-c0013-makeWarningWindow) — 警告ウィンドウの表示
- [makeInfoWindow (_text, _animationName, { _backColor, _textColor, _pointerEvents })](./fnc-c0012-makeInfoWindow) — お知らせウィンドウの表示
- [**copyTextToClipboard** (_textVal, _msg)](./fnc-c0028-copyTextToClipboard) — クリップボードへのコピー

### 時間・フレーム変換
- [transFrameToTimer (_frame)](./fnc-c0030-transFrameToTimer) — フレーム数 → `"分:秒"` 変換
- [transTimerToFrame (_str)](./fnc-c0031-transTimerToFrame) — タイマー表記 → フレーム数変換
- [getQueryParamVal (_name)](./fnc-c0025-getQueryParamVal) — URLクエリパラメータの取得

### 設定画面補助
- g_moveSettingWindow (_changePageFlg, _direction) — 設定画面間の移動
- **setDifficulty** (_initFlg) — 譜面選択時の各種再設定
- setSetting (_scrollNum, _settingName, { func, unitName, roundNum }) — 設定値の変更
- setGauge (_scrollNum, _gaugeInitFlg) — ゲージ設定の切り替え
- gaugeFormat (_mode, _border, _rcv, _dmg, _init, _lifeValFlg) — ゲージ詳細テキストの整形
- getStgDetailName (_name) — 設定名の表示用変換（`g_lblNameObj.u_*` 参照）
- getKeyName (_key) — キーラベルの表示名取得
- getKeyUnitName (_key) — キー単位名の取得（例: `"key"`）
- makeHighScore (_scoreId) — ハイスコア表示の更新
- changeAppearanceFilter (_num) — Appearance フィルターの再描画
- drawSpeedGraph (_scoreId) — 速度変化グラフの描画
- drawDensityGraph (_scoreId) — 密度グラフの描画
- makeDifInfo (_scoreId) — 難易度情報ラベルの更新
- getScoreBaseData (_scoreId) — 譜面基礎データ（矢印数・APM等）の取得
- updateSettingSummary () — 設定サマリー表示の更新

### 判定・スコア（メイン画面）
- **judgeArrow** (_j) — 矢印の判定処理
- lifeRecovery () — ゲージ回復
- lifeDamage (_excessive) — ゲージダメージ
- changeLifeColor (_state) — ゲージバーの色・数値更新
- displayDiff (_difFrame, _fjdg, _justFrames) — Fast/Slow表示
- quickRetry (_retryCondition) — 自動リトライの判定
- judgeIi / judgeShakin / judgeMatari / judgeShobon / judgeUwan (_difFrame, _j) — 各判定処理
- judgeKita / judgeIknai (_difFrame, _j) — フリーズアロー判定処理
- **changeHitFrz** (_j, _k, _name, _difFrame) — フリーズアローヒット時の描画変更
- **changeFailedFrz** (_j, _k) — フリーズアロー失敗時の描画変更
- makeFinishView (_text) — フルコンボ・パーフェクト演出の表示
- finishViewing () — 全矢印到達時の状態チェック

### スプライト・色変化（メイン画面）
- **makeArrow** (_attrs, _arrowCnt, _name, _color, _shadowColor) — 矢印の生成
- **makeFrzArrow** (_attrs, _arrowCnt, _name, _normalColor, _barColor, _shadowColor) — フリーズアローの生成
- makeStepZone (_j, _keyCtrlPtn) — ステップゾーンの生成
- appearStepZone (_j, _display, _alpha) — ステップゾーンの表示切替
- appearKeyTypes (_j, _targets, _alphas) — 部分キーのステップゾーン表示制御
- **changeColors** (_mkColor, _mkColorCd, _header, _name) — 個別・全体色変化の適用
- changeAppearanceBar (_num, _dirPlus) — Appearanceフィルターバーの表示更新
- safeExecuteCustomHooks (_hookName, _funcArray, ...args) — カスタム関数の安全な実行

### リザルト
- makeResultText (_format, { hashTag, musicTitle, ... }) — リザルトテキストの整形
- getSelectedSettingList (_orgShuffleFlg) — 選択中の設定情報の取得

### 汎用ユーティリティ
- [**safeExecuteCustomHooks** (_hookName, _funcArray, ...args)](./AboutCustomFunction) — `g_customJsObj` 内の関数を安全に順次実行
- **getHeader** (_obj, ..._params) — ロケール付きヘッダー値の優先取得
- **getShadowColor** (_colorPos, _arrowColor) — 影矢印色の取得
- getKeyInfo () — 現在のキーパターン基礎情報（`keyCtrlPtn`, `keyNum`等）の取得
- setPlayingShortcut () — プレイ中ショートカットキーの更新
- getShuffleName () — 現在のシャッフル表示名の取得
- getOrgShuffleFlg () — シャッフルがデフォルトかどうかの判定
- getTransKeyName (_spaceFlg) — 別キーモード表示名の取得
- getStorageKeyName (_key, _transName, _assistFlg, _mirrorName, _scoreId) — ハイスコアのストレージキー名取得
- parseStorageData (_keyName, _default) — ローカルストレージのパース
- getQueryParamVal (_name) — URLクエリパラメータの取得

---

| [< ID一覧](./IdReferenceIndex) | **オブジェクト一覧** | [オブジェクト構成・ボタン >](./DOM) |