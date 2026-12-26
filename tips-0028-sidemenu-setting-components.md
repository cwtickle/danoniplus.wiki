**[English](https://github.com/cwtickle/danoniplus-docs/wiki/tips-0028-sidemenu-setting-components) | Japanese**

[^ Tips Indexに戻る](./tips-index)

| < [設定追加の実装例](./tips-0025-freeze-return) | **sidemenuスキンで見る設定部品の使い方** || [タイトルや歌詞表示に半角コンマ(,)を使う](./tips-0001-comma) > |

# sidemenuスキンで見る設定部品の使い方
- サンプルスキン `sidemenu` (`skin/danoni_skin_sidemenu.js`) は、設定画面を「左: 設定の一覧 / 右: 選択中の設定とヘルプ」の構成に組み替えるスキンです。
- このページでは、sidemenuが本体の設定部品をどのように組み合わせているかを解説します。独自の設定画面を作る際の参考にしてください。
- 使い方は譜面ヘッダーで `|skinType=default,sidemenu|` と指定します。色などの見た目は `default` / `light` / `skyblue` と組み合わせます。
  - `|skinType=$light$default,sidemenu|` のように `$` 区切りで指定すると、タイトル画面でスキンを切り替えられます。

## 全体の流れ
sidemenuの初期化は、おおむね次の順序です。

1. `registerSettingScreen` で標準の設定画面 (`option`) を差し替える
2. 標準の設定画面の部品を、非表示の領域に作る (値の保持・更新は標準の部品が行う)
3. 左側に `createSettingList` で設定の一覧を作る
4. 一覧で選択された設定を、右側に `createSettingPicker` と `openHelpPane` (または `createDisplayPreview`) で表示する
5. `commonSettingBtn` でBack / KeyConfig / PLAYなどの共通ボタンを作る

ポイントは、**設定の値そのものは標準の部品に持たせたまま、見せ方だけを差し替える**ことです。部品側は `g_settingDefs` に登録された設定定義を通して値を読み書きするため、保存や連動変更 (ReverseとScrollの関係など) は標準画面と同じ処理が使われます。

## 1. 設定画面の差し替え (registerSettingScreen / openSettingPage)
```javascript
const PAGE = `sidemenuOption`;
registerSettingScreen(PAGE, sidemenuOptionInit, { replace: `option` });
```
- `replace` に既存の画面名を指定すると、その画面を差し替えます。タイトル画面からの遷移や、キーコンフィグから戻る画面も新しい画面になります。
- `replace` を省略すると新しい画面として追加され、`nav: true` (既定) なら設定画面間の移動 (> ボタン) の順番に加わります。
- 画面の移動は `openSettingPage(画面名)` で行います。移動先が移動の順番に無い画面の場合は、戻り先として記録されます。
- 初期化関数は標準の設定画面と同様に `clearWindow()` で始め、`g_currentPage` に画面名を設定します。

sidemenuではDisplay・Ex-Settingsを同じ画面のグループとして含めるため、設定画面間の移動の順番からは外しています。
```javascript
[`settingsDisplay`, `exSetting`].forEach(name => {
    g_settings.settingWindows = g_settings.settingWindows.filter(func => func !== g_settingPages.get(name));
});
```
外した画面も `openSettingPage` では開けます。

## 2. 標準の部品を非表示領域に作る
設定部品 (`createSettingList` など) は、対象の設定が画面上に作成されていることを前提にします (`hasSettingDef` が、設定定義と対応するボタン要素の有無で判定します)。そのため、まず標準の設定画面の部品を透明な領域に作ります。
```javascript
const host = createEmptySprite(divRoot, `sidemenuHost`, { x: 0, y: 0, w: g_sWidth, h: g_sHeight });
Object.assign(host.style, { opacity: 0, pointerEvents: C_DIS_NONE });
buildStandardParts(host, visibleGroups);
```
- `display: none` にはしません。ショートカットキーからの操作を妨げないためです。クリックを通さないよう、CSSでも `#sidemenuHost, #sidemenuHost * { pointer-events: none !important; }` を指定しています。
- 部品を作る際は `g_currentPage` を標準の画面名 (`option` / `settingsDisplay` / `exSetting`) にしてから作成し、終わったら自分の画面名に戻します。設定の定義には作成時の画面名が記録されるためです。
- 各画面が同じID (`optionsprite`) で作られるため、続けて作れるよう別のIDへ変更します。
- Displayは譜面を切り替えても作り直さないため、リング設定も先に作成しておきます (`createSettingsDisplayWindow(host, { createRingSettings: true })`)。リングノートが無い譜面では無効化され、一覧からも詰めて表示されます。
- `displayWindowUse` / `exSettingWindowUse` が `false` の画面は、タブごと出さないため部品も作りません。

### 標準部品の一部を右側へ移す
Gaugeの詳細表 (`lblGauge2`)・Excessive (`lblExcessive`, `lnkExcessive`)・判定範囲詳細 (`lblJudgRangeView`)・曲中変更 (`lblSpeedChange`, `btnSpeedChange`)・Appearanceの範囲スライダー (`lblAppearancePos`, `lblAppearanceBar`, `lnkLockBtn`) は、標準部品で作られた要素をそのまま右側の領域へ移し、対応する設定を選んだときだけ表示しています。要素を移すだけなので、値の更新は標準側の処理がそのまま行います。

判定範囲詳細の表自体は、本体側の部品 `createJudgRangeDetail(配置先, { x, y, w, h, siz })` で作成され、JudgRangeの変更に追従して作り直されます。標準画面とsidemenuの両方で使われています。

## 3. 設定の一覧 (createSettingList)
```javascript
list = createSettingList(side, getItems(group), {
    id: `sidemenuList`, x: 0, y: 86, w: SIDE_W, h: g_sHeight - 86 - 110, rowH: 30, siz: 14,
    shortcutPage: PAGE, onSelect: showItem, borders: group.borders ?? [], highlightNonDefault: true,
});
```
- 第2引数は設定名の一覧です。`{ name, label }` の形で表示名を指定できます。sidemenuでは、Settingsは並び順を指定し、Display・Ex-Settingsは `g_settingDefs` から対象画面 (`def.page`) の設定をすべて集めています。
- 使えない設定 (譜面ヘッダーの `xxxUse` など) は、一覧から詰めて表示されます。使えるようになると元の位置に戻ります。選択中の設定が使えなくなった場合は、次の設定が選択され `onSelect` が呼ばれます。
- 行には設定名と現在値が表示され、他の操作による変更も反映されます。
- `shortcutPage` を指定すると、その画面のショートカットとして ↑↓ (設定の切り替え)・←→ (値の変更)・Shift+←→ (大きく変更) が登録されます。破棄時 (`remove`) には元のショートカットに戻ります。
- `borders` はカテゴリの境界として上辺にボーダーを引く設定名です。その設定が詰められる場合は、次に表示される設定の上辺に引かれます。
- `highlightNonDefault: true` で、初期値 (`g_settingDefaults`) と異なる設定の現在値を強調します (Speedは対象外)。一覧に無い付随設定 (曲中変更・Excessive) がONの場合は、親設定の行に添えて表示されます。
- 戻り値の `getSelected()` で選択中の設定名、`select(設定名)` / `moveItem(方向)` / `stepValue(方向)` で操作、`remove()` で破棄ができます。同じIDの部品が既にある場合は `null` が返ります。
- 既定の配置は `x: g_btnX()`, `w: g_btnWidth(1 / 4)`, `h: g_sHeight - 200` と画面基準になっています。

グループ (Settings / Display / Ex-Settings) の切り替えでは、古いリストを `list?.remove()` で破棄してから新しいリストを作り、先頭の使える設定を右側に表示します。使える設定が無いグループでは、右側の詳細表示を空にします。

## 4. 選択中の設定の変更 (createSettingPicker)
```javascript
picker = createSettingPicker(pickerArea, name, { id: `sidemenuPk`, x: 0, y: 0, w: panelW, h: 44 });
```
- 設定画面のボタンとは別の場所に、同じ設定を操作する部品を置きます。対象の設定が作成されていない場合や、同じIDの部品が既にある場合は `null` が返ります。
- 表示パターンは設定定義の `pattern` が既定で、`pattern` オプションで上書きできます。
  - `slider`: スライダーと左右ボタン (左右ボタンは `stepNum` 目盛りずつ微調整。既定は1目盛り)
  - `toggle`: 2択ボタン
  - `stepper`: 「 < 」現在値「 > 」
  - `popup`: ボタンを押すと全選択肢が出て選ぶ (2列表示)
- 既定パターンが未定義の場合は、選択肢が2つなら `toggle`、12以下なら `popup`、それ以外は `slider` になります。Scrollのように譜面で選択肢数が変わる設定は、作り直すたびに決め直されます。
- 横幅は `g_btnWidth(3 / 4)` が上限です。
- 他の操作による変更や、設定の有効/無効の切り替えも反映されます。選択肢自体が変わった場合は作り直されます。
- 設定を切り替えるたびに、古いpickerを `picker?.remove()` で破棄してから作り直します。

値の読み書きを直接行いたい場合は、次の関数が使えます。いずれも対象の設定が作成されていることが前提で、無効な設定は動きません。
- `stepSetting(設定名, 方向, { level })`: 値を前後に動かす (`level` は設定ボタンのスキップ間隔の番号)
- `setSettingValue(設定名, 値)`: 指定した値にする
- `getSettingText(設定名)`: 現在値の表示名
- `isSettingDisabled(設定名)`: 使えない状態かどうか
- `onSettingChange(キー, 関数)`: 設定変更の通知を受け取る (キーは設定名・配列・`null` で全て)。戻り値は登録解除用の関数です。画面を切り替えると通知先は破棄されます。

## 5. 詳細ヘルプの埋め込み表示 (openHelpPane / closeHelpPane)
```javascript
openHelpPane(helpArea, msg, key, { x: 0, y: 0, w: panelW, h: panelH - helpY, chips: false, previewRate: 0.68, summary: `current` });
```
- 詳細ヘルプを指定した領域に埋め込んで表示します。オーバーレイと異なり、画面の操作は継続できます。見出しや閉じるボタンは表示されません。
- 第2引数は `g_msgObj` の文字列、第3引数は `g_stateObj` のキーです。設定が変更されると自動的に内容が作り直されます。
- `summary` は説明文の絞り込みです (プレビューがある設定の場合のみ。プレビューが無い場合は全て表示されます)。
  - `true` (既定): 概要のみ
  - `'current'`: 概要と現在値の説明のみ
  - `false`: 選択肢にある説明のみ
- `chips: false` でプレビューの選択肢ボタンを出しません。設定側にボタン (`createSettingPicker`) があるため、プレビューを大きく表示できます。
- `previewRate` は領域の高さのうちプレビューに使う割合です。
- `apply` (既定 `true`) が有効な場合、プレビューの選択が実際の設定へ反映されます。設定画面に対象の設定がない場合は反映されず、従来どおりの表示になります。
- 設定を切り替える際は `closeHelpPane()` で閉じてから開き直します。オーバーレイ表示中は作成が保留され、オーバーレイを閉じたときに作成されます。

## 6. Displayプレビューの埋め込み (createDisplayPreview)
Opacity・HitPosition・StepZone・Judgment・LifeGauge・Score・MusicInfoを選んだときは、詳細ヘルプの代わりにDisplayプレビューを表示します。
```javascript
const preview = createDisplayPreview(helpArea, { x: 0, y: 24, w: panelW, h: panelH - helpY - 24 });
```
- 指定した領域にプレイ画面を縮小表示します。`rate` を省略すると領域に収まる率になります。
- 判定キャラクタ・ショートカット・速度変更表示はドラッグで位置を調整できます。関係する設定が変更されると自動で再描画されます。
- 戻り値は `{ root, refresh, remove }` です。設定を切り替える際は `remove()` で破棄します。
- ドラッグで調整した位置は `resetDisplayPreviewPositions()` で初期状態に戻せます (確認ダイアログが出ます)。sidemenuではResetボタンを置き、リセット後に `preview.refresh()` しています。

## 7. 譜面選択の配置 (setDifSelectorArea)
譜面数が多い場合の譜面選択画面は、表示する配置先と領域を指定できます。
```javascript
const difX = (g_sWidth - 445) / 2;
setDifSelectorArea(divRoot, {
    cover: { ...g_windowObj.difCover, x: difX, y: g_windowObj.difCover.y + 30 },
    list: { ...g_windowObj.difList, x: difX + 165, y: g_windowObj.difList.y + 30 },
});
```
- `list` は譜面一覧、`cover` はキー別フィルタの領域、`filter` はフィルタボタンの領域です。省略すると標準の設定画面の値 (`g_windowObj.difList` など) を使います。
- 譜面セレクターは配置先の最前面に作成されます。他の要素より前面に出したい場合は、その要素より後ろの配置先を指定します。
- 現在の画面でのみ有効で、画面を切り替えると解除されます。
- 譜面選択ボタン自体は、標準の `lnkDifficulty` / `lnkDifficultyL` / `lnkDifficultyR` をクリックする形で操作しています。譜面名の表示は標準ボタンのテキストを `MutationObserver` で追従し、括弧の前で折り返しています。

## 8. ショートカットの扱い
- 標準画面の設定ショートカット (S: Shuffle など) をそのまま引き継ぐと、タブを切り替えても裏で設定が変わってしまうため、sidemenuでは画面操作のもの (Back / KeyConfig / PLAY / Data Save / Setting Summary / 譜面選択 / グラフなど) だけを残しています。
- 付随設定のショートカット (E: Excessive、Y: 曲中変更) は、対応する設定 (Gauge / Speed) の詳細を表示中だけ有効にしています。
- Tab / Shift+Tab でグループを前後に切り替えるため、グループ切り替えのたびに `g_shortcutObj[PAGE].Tab` などを書き換えています。
- ショートカット表示の対象ボタンは `g_btnPatterns[PAGE] = { Back: 0, KeyConfig: 0, Play: 0, Save: -10, SettingSummary: -10 }` のように画面名で登録します。

## 9. カスタムイベント (sidemenuOption)
標準の設定画面 (`option`) 向けのカスタムイベントは、div要素を指定するような処理がこの画面でエラーになる可能性があるため、sidemenuでは分けて `sidemenuOption` を使います。
```javascript
g_customJsObj.sidemenuOption ??= [];
g_skinJsObj.sidemenuOption ??= [];
// 初期化の最後に呼ぶ
safeExecuteCustomHooks(`g_skinJsObj.sidemenuOption`, g_skinJsObj.sidemenuOption);
safeExecuteCustomHooks(`g_customJsObj.sidemenuOption`, g_customJsObj.sidemenuOption);
```
派生スキンやカスタムJSから登録する場合は、スキンjsとカスタムjsの読み込み順が保証されないため、登録側でも `??=` で用意してから `push` します。
```javascript
(g_customJsObj.sidemenuOption ??= []).push(() => { ... });
(g_skinJsObj.sidemenuOption ??= []).push(() => { ... });
```

## 10. 後始末 (g_settingCleanups)
画面を切り替えるときに実行する後始末は `g_settingCleanups` に登録します。`createSettingList` や `setDifSelectorArea` は自分で登録しますが、`MutationObserver` のような自前の監視は自分で登録します。
```javascript
const difObserver = new MutationObserver(updateDif);
difObserver.observe(lnkDifficulty, { childList: true, characterData: true, subtree: true });
g_settingCleanups.push(() => difObserver.disconnect());
```

## 動作確認バージョン
- v54.3.0 以降で利用可能です。

## ページ作成者
- ティックル

[^ Tips Indexに戻る](./tips-index)

| < [設定追加の実装例](./tips-0025-freeze-return) | **sidemenuスキンで見る設定部品の使い方** || [タイトルや歌詞表示に半角コンマ(,)を使う](./tips-0001-comma) > |
