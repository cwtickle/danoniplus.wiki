[← オブジェクトリファレンスに戻る](./ObjectReferenceIndex)  

## g_keyObj

### 概要
キー数の種別ごとの設定を管理するオブジェクト。タイトル画面呼び出し前（`keysConvert()` 実行時）に初期化され、キー数・キーパターンごとに設定が格納される。

カスタムキーの場合は `keysConvert()` 内で同様の構造に変換・補完されて格納される。

```javascript
// キー識別子 X、パターン Y の形式でプロパティを参照する
g_keyObj.chara7_0;   // → ['left', 'leftdia', 'down', 'space', 'up', 'rightdia', 'right']
g_keyObj.div11_0;    // → 6（上段6レーン、下段5レーン）
g_keyObj.blank7_0;   // → 55（px）
```

### 生成タイミング
タイトル画面呼び出し前（`keysConvert()` 呼び出し時）

### プロパティ命名規則
パターン依存プロパティは `プロパティ名X_Y` の形式で定義される。

- `X` : キー識別子（例: `7`, `7i`, `9A`, `11`, `17` など）
- `Y` : パターン番号（`0` 始まり）
- `Z` : グループ番号（`0` 始まり。カラー・シャッフル・形状グループで使用）

パターンが未定義のとき `g_copyKeyPtn` のコピー定義に基づいて他パターンから自動補完される。

### 関連項目
- [キーの仕様について](keys)

---

## プロパティ

### 選択状態管理
（ゲーム起動中に動的に更新される）

- **currentKey** (number|string) — 現在選択中のキー識別子（例: `7`, `'7i'`, `'9A'`）。設定画面での切替により変化する
- **currentPtn** (number) — 現在選択中のキーパターン番号（0始まり）。LocalStorageからの復元値が初期値
- **storagePtn** (number) — LocalStorageから復元したパターン番号。`currentPtn` の初期化に使用
- **defaultProp** (string) — キーパターン検索時のデフォルトプロパティ名（`'keyCtrl'` 固定。`Object.defineProperty` により書き換え不可）
- **prevKey** (string) — 直前に選択していたキー識別子（初期値: `'Dummy'`）。キー切替時の差分処理に使用
- **dfPtnNum** (number) — デフォルトパターン番号（通常は `0`）
- **minKeyCtrlNum** (number) — 1レーンあたりのキー割り当て最小数（`2`。これ以下の場合は `0` で埋める）
- **defaultKeyList** (array) — `keyCtrlX_0` が定義されているキー識別子の一覧（初期化時に自動生成）
- **initKeyLabel** (string) — 起動時のデフォルトキーラベル（`'7'`）

---

### キーキャラクタ（矢印種別と順番）

- **charaX_Y** (array) — キー `X`、パターン `Y` のステップゾーン表示順の矢印種別リスト。譜面データ中の矢印名とここの順番が対応する

```javascript
g_keyObj.chara7_0;
// → ['left', 'leftdia', 'down', 'space', 'up', 'rightdia', 'right']
// 0番レーン=left, 1番=leftdia, 2番=down, ...

// アルファベット拡張版（ptcharaX から自動生成）
g_keyObj.chara4A;   // → ['left', 'down', 'up', 'right']
g_keyObj.chara4A_a; // → ['aleft', 'adown', 'aup', 'aright']
```

---

### カラーグループ

- **colorX_Y_Z** (array) — キー `X`、パターン `Y`、カラーグループ `Z` のレーン別色グループ番号リスト。同じ番号のレーンが同じ色グループに属する

```javascript
g_keyObj.color7_0_0;
// → [0, 1, 0, 2, 0, 1, 0]
// 0番・2番・4番・6番レーンが色グループ0
// 1番・5番レーンが色グループ1（leftdia, rightdia）
// 3番レーンが色グループ2（space）
```

---

### シャッフルグループ

- **shuffleX_Y_Z** (array) — キー `X`、パターン `Y`、シャッフルグループ `Z` のレーン別グループ番号リスト。Mirror/Random/S-Random 使用時に同じ番号のレーン同士でシャッフルされる

```javascript
g_keyObj.shuffle11_0_0;
// → [0, 0, 0, 0, 1, 1, 1, 2, 1, 1, 1]
// 上段の4key部分はシャッフルグループ0, 下段のおにぎりを除いた6レーンはシャッフルグループ1に属する。
// シャッフル名に「+」がつかない場合は、同じシャッフルグループ同士でシャッフルされる。
```

---

### ステップゾーン形状・回転（ShapeGroup）

- **stepRtnX_Y_Z** (array) — キー `X`、パターン `Y`、形状グループ `Z` のレーン別矢印回転角度またはAAキャラクタ名。数値は回転角（度）、文字列は AA キャラクタ種別名

```javascript
g_keyObj.stepRtn7_0_0;
// → [0, -45, -90, 'onigiri', 90, 135, 180]
// 3番レーン（space）はonigiriキャラクタ
// 0番レーン（left）は0度、2番レーン（down）は-90度
```

---

### ステップゾーン折り返し位置

- **divX_Y** (number) — キー `X`、パターン `Y` の上段から下段への折り返しレーン番号。未指定時は全レーンが1行に並ぶ
- **divMaxX_Y** (number) — キー `X`、パターン `Y` の下段最終位置（`pos` 基準の最大値）。下段の表示横幅計算に使用

```javascript
g_keyObj.div11_0;    // → 6（0〜5番が上段、6〜10番が下段）
g_keyObj.divMax9h_0; // → 15（下段の末端位置）
```

---

### ステップゾーン表示横位置

- **posX_Y** (array) — キー `X`、パターン `Y` の各レーンの表示横位置（`blank` の倍数）。未指定時は `0` からの連番が自動補完される。小数指定でレーン間に隙間を設けることができる

```javascript
g_keyObj.pos9h_0;
// → [0, 4, 5, 6, 8, 9, 10, 11.75, 13]
// レーン間に意図的な空白・ずれを持たせている
```

---

### ステップゾーン間距離

- **blank** (number) — ステップゾーン間の基準距離（px）。デフォルト: `55`
- **blank_def** (number) — `blank` のデフォルト値（`55`）。キー切替時のリセット基準値
- **blankX_Y** (number) — キー `X`、パターン `Y` 固有のステップゾーン間距離（px）。未指定時は `blank` が使用される

```javascript
g_keyObj.blank17_0; // → 45
g_keyObj.blank5_0;  // → 57.5
```

---

### 矢印群の表示倍率

- **scale** (number) — 矢印群の表示倍率（デフォルト: `1`）
- **scale_def** (number) — `scale` のデフォルト値（`1`）
- **scaleX_Y** (number) — キー `X`、パターン `Y` 固有の表示倍率。未指定時は `scale` が使用される

```javascript
g_keyObj.scale17_0; // → 0.95（17keyは少し小さく表示）
```

---

### キーコンフィグ（キー割り当て）

- **keyCtrlX_Y** (array2) — キー `X`、パターン `Y` のレーン別割り当てキーコード一覧。各要素は 1 レーンに割り当てられたキーコードの配列（複数キー同時割り当て可）。初期化時に `getKeyCtrlVal()` によりキー名からキーコードに変換済み
- **keyCtrlX_Yd** (array2) — `keyCtrlX_Y` のデフォルト値コピー（`KeyConfig` のリセット処理で参照される）

```javascript
g_keyObj.keyCtrl7_0;
// → [[83], [68], [70], [32], [74], [75], [76]]
// S, D, F, Space, J, K, L

// 複数キー割り当て例
g_keyObj.keyCtrl9A_0[2]; // → [69, 82]  E または R

// キーリセット時の参照
g_keyObj.keyCtrl7_0d; // → keyCtrl7_0 のコピー（変更前の値を保持）
```

---

### ショートカットキー

- **keyRetry** (number) — リトライのデフォルトキーコード（`8`: Backspace）
- **keyRetryX_Y** (number) — キー `X`、パターン `Y` 固有のリトライキーコード。未指定時は `keyRetry` が使用される
- **keyTitleBack** (number) — タイトルバックのデフォルトキーコード（`46`: Delete）
- **keyTitleBackX_Y** (number) — キー `X`、パターン `Y` 固有のタイトルバックキーコード

```javascript
g_keyObj.keyRetry8_0;      // → 9 (Tab)
g_keyObj.keyTitleBack11j_0; // → 27 (Escape)
```

---

### スクロール方向オプション

- **scrollName_def** (array) — スクロールオプションのデフォルト名リスト（`['-']`）
- **scrollDirX_Y** (object) — キー `X`、パターン `Y` のスクロールオプション名 → レーン別スクロール方向配列（`1`: 通常, `-1`: リバース）のマッピング

```javascript
g_keyObj.scrollDir7_0;
// → {
//     '-': [1, 1, 1, 1, 1, 1, 1],
//     'Cross': [1, 1, -1, -1, -1, 1, 1],
//     'Split': [1, 1, 1, -1, -1, -1, -1],
//     'Alternate': [1, -1, 1, -1, 1, -1, 1],
//     'Twist': [1, 1, -1, -1, 1, 1, -1],
//     'Asymmetry': [1, -1, 1, -1, -1, 1, -1],
// }
```

---

### 別キーモード

- **transKeyX_Y** (string) — キー `X`、パターン `Y` での別キーモード指定。値は別キー識別子（例: `'12'`）または `''`（無効）。`g_copyKeyPtn` によるコピー時に自動伝播される
- **keyTransPattern** (object) — 旧バージョンや略記のキー識別子から正式識別子へのエイリアスマッピング（互換維持用）

```javascript
g_keyObj.transKey8_2;    // → '12'（8keyパターン2は12keyの別キーモード）
g_keyObj.keyTransPattern;
// → { '9': '9A', 'DP': '9A', '15': '15A', '15R': '15B', ... }
```

---

### プレイアシスト

- **assistPosX_Y** (object) — キー `X`、パターン `Y` の AutoPlay 部分アシスト設定。アシスト名 → レーン別フラグ（`0`: 手動, `1`: 自動）配列のマッピング。`g_autoPlays` に追加されて設定画面に反映される

```javascript
g_keyObj.assistPos9A_0;
// → {
//     'Left': [1, 1, 1, 1, 0, 0, 0, 0, 0],  // 左半分を自動
//     'Right': [0, 0, 0, 0, 0, 1, 1, 1, 1],  // 右半分を自動
// }
```

---

### 最小ウィンドウ横幅

- **minWidth** (number) — 全キー共通の最小ウィンドウ横幅（px）。デフォルト: `500`
- **minWidthDefault** (number) — レイアウト計算時のデフォルト最小横幅（`600`）。`minWidthX` 未定義時に使用
- **minWidthX** (number) — キー識別子 `X` 固有の最小ウィンドウ横幅（px）

```javascript
g_keyObj.minWidth17; // → 825
g_keyObj.minWidth23; // → 900
```

---

### FlatBarモード

- **flatModeX_Y** (boolean) — キー `X`、パターン `Y` で FlatBar（ステップゾーンをフラットな帯状にする）を強制有効にするフラグ。未指定時は `false`

---

### キーグループ・レイヤー定義
（主にカスタムキー定義で使用。標準キーでは未定義が多い）

- **keyGroupOrderX_Y** (array) — キー `X`、パターン `Y` でのキーグループの表示順
- **keyGroupX_Y** (array2) — キー `X`、パターン `Y` のキーグループ定義（グループ番号 → 所属レーン番号配列）
- **layerGroupX_Y** (array) — キー `X`、パターン `Y` のレイヤーグループ定義（レーン → レイヤー番号の対応）
- **layerTransX_Y** (array) — キー `X`、パターン `Y` のレイヤー遷移定義（スクロール変化時のレイヤー切替ルール）

---

### 補足：プロパティの自動生成・補完

`g_keyObj` の初期化時に以下の自動処理が行われる。

**posX_Y の自動補完**
`charaX_Y` が定義されていて `posX_Y` が未定義のとき、`0` からの連番が自動補完される。

**ptchara の展開**
`ptcharaX`（頻出矢印種別の部分定義）は、`charaX`・`charaX_a`〜`charaX_z` として自動展開される。

```javascript
// ptchara4A: ['left', 'down', 'up', 'right'] から
g_keyObj.chara4A;    // → ['left', 'down', 'up', 'right']
g_keyObj.chara4A_a;  // → ['aleft', 'adown', 'aup', 'aright']
g_keyObj.chara4A_b;  // → ['bleft', 'bdown', 'bup', 'bright']
// ...
```

**keyCtrlX_Yd の自動生成**
全 `keyCtrlX_Y` について `keyCtrlX_Yd`（デフォルト値コピー）が自動生成される。

**g_copyKeyPtn によるパターンコピー**
`g_copyKeyPtn` に定義されたコピー先 → コピー元の対応に従い、`chara`, `color`, `shuffle`, `stepRtn`, `pos`, `keyCtrl`, `scrollDir` 等が未定義のとき自動コピーされる（定義済みのものは上書きされない）。

---
---

## 補足）keysConvert 関数

`keysConvert` は、カスタムキーの設定および初期化を行うための主要な関数です。
引数で指定されたオブジェクト（`_dosObj`）からキー情報を抽出し、略記記法の展開や、各種パラメータ（キーコンフィグ、配置座標、カラー、スクロール方向など）の補完を行い、グローバルなキー管理オブジェクト（`g_keyObj`）へ格納します。

---

### 1. 独立関数・関数内関数の詳細

`keysConvert` 内部で定義されている、型変換や略記展開、パラメータ生成のための各種ローカル関数の詳細です。

#### existParam

* **概要**: すでにパラメータが存在しているか、または定義済みかを判定します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_data` : `any` | 判定対象のデータ |
|  | `_paramName` : `string` | `g_keyObj` 内のプロパティ名 |
| **戻り値** | `boolean` | `_data` が存在せず、かつ `g_keyObj[_paramName]` が定義されている場合は `true` |

#### toString / toInt / toFloat

* **概要**: 値の型変換を行うユーティリティ関数群です。
* **詳細**:
  * `toString`: 文字列をそのまま返します。
  * `toInt`: 文字列を整数値（`parseInt`）に変換します。数値化できない場合は元の値を返します。
  * `toFloat`: 文字列を浮動小数点値（`parseFloat`）に変換します。数値化できない場合は元の値を返します。



#### toKeyCtrlArray

* **概要**: スラッシュ（`/`）区切りのキーコンフィグ文字列を解析し、内部のキーコントロール配列に変換・補完します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | スラッシュ区切りのキー設定文字列 |
| **戻り値** | `any[]` | 補完されたキーコントロール配列 |

#### toSplitArrayStr

* **概要**: スラッシュ（`/`）区切りの文字列を、単純な文字配列に分割します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | スラッシュ区切りの文字列 |
| **戻り値** | `string[]` | 分割後の文字列配列 |

#### toOriginalArray

* **概要**: カンマ区切りの文字列、およびそこに含まれる略記記法（`...` や `@:`）を、指定された展開関数を用いて元の平坦な配列に復元します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_val` : `string` | 変換前の略記を含む文字列 |
|  | `_func` : `Function` | 個々の要素に適用する展開・変換関数 |
| **戻り値** | `string[]` | 展開完了後の平坦な文字列配列 |

#### toFloatStr

* **概要**: 数値の連続を意味する略記記法（`...`）をカンマ区切りの具体的な数値列に展開します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | 略記文字列（例: `1...5`, `3...+4`, `b1...b3`） |
| **戻り値** | `string` | 展開後のカンマ区切り文字列 |

* **展開例**:
* `1...5` $\rightarrow$ `1,2,3,4,5`
* `3...+4` $\rightarrow$ `3,4,5,6,7` （`+` から始まる場合は相対的な加算数として処理）
* 頭文字に `b` が付く下段指定（例: `b1...b3`）にも対応しています。



#### toSameValStr

* **概要**: 同一値の繰り返しを表す略記記法（`@:`）および複数グループ（`!`）を展開します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | 略記文字列（例: `1@:5`, `onigiri!giko!c@:2`） |
| **戻り値** | `string` | 展開後のカンマ区切り文字列 |

* **展開例**:
* `1@:5` $\rightarrow$ `1,1,1,1,1`
* `onigiri!giko!c@:2` $\rightarrow$ `onigiri,giko,c,onigiri,giko,c`



#### getKeyPtnName

* **概要**: 括弧で囲まれた相対的なキーパターン番号を、デフォルトパターン番号（`g_keyObj.dfPtnNum`）を加算した実際の絶対パターン番号文字列に変換します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | パターン名候補文字列（例: `12_(0)`） |
| **戻り値** | `string` | 置換後の文字列（マッチしない場合は元の文字列をそのまま返却） |

#### getKeyPosNum

* **概要**: `divX` や `posX` などのパラメータにおいて、下段（ダブルプレイ時等の2画面目）を意味する `b` プレフィックスが付いた数値を、分割数（`_divNum`）を元に絶対座標へと補完します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_num` : `string|number` | 変換対象の数値または文字列 |
|  | `_divNum` : `number` | 下段加算用の基準分割数（デフォルト: `0`） |
| **戻り値** | `number|string` | 補完後の絶対数値（`b` プレフィックスがない場合はパースした浮動小数点数） |

#### expandKeyPtn

* **概要**: `charaX` パラメータ等で用いられる、既存のキーパターン展開を伴う略記（`>` 記法）を実際のデータに展開します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_str` : `string` | 対象文字列（例: `a>5_0`） |
|  | `_name` : `string` | パラメータの種別名（例: `'chara'`） |
|  | `_convFunc` : `Function` | マッピング関数 |
| **戻り値** | `string[]|number[]` | 展開されたデータの配列 |

#### newKeyMultiParam

* **概要**: 配列形式を持つ新キー用の複合パラメータ（`keyCtrl`, `chara`, `pos`, `keyGroup` など）を解析・展開し、`g_keyObj` に一括設定します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_key` : `string` | キー数（識別子） |
|  | `_name` : `string` | パラメータ名（例: `'keyCtrl'`） |
|  | `_convFunc` : `Function` | 各要素に適用する変換関数 |
|  | `options` : `object` | `{ errCd, baseCopyFlg, loopFunc }` のオプションオブジェクト |
| **戻り値** | `number` | 処理された最小パターン数（`tmpMinPatterns`） |

#### newKeyTripleParam

* **概要**: 3階層の構造（`/`区切りによる複数パターン化とカンマ区切りによる配列化）を持つ、新キー用の特殊複合パラメータ（`color`, `stepRtn`, `shuffle` など）を設定します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_key` : `string` | キー数（識別子） |
|  | `_name` : `string` | パラメータ名 |
| **戻り値** | なし | `g_keyObj` へ直接データを格納します |

#### newKeySingleParam

* **概要**: ドルマーク（`$`）で区切られたパターンを持つ、新キー用の単一パラメータ（`blank`, `scale`, `keyRetry` など）を解析し、各パターンに割り当てます。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_key` : `string` | キー数（識別子） |
|  | `_name` : `string` | パラメータ名 |
|  | `_type` : `string` | 変換先の型指定（`float`, `number`, `string`, `boolean`） |
|  | `_defaultVal` : `any` | 初期デフォルト値 |
| **戻り値** | なし | `g_keyObj` へ直接データを格納します |

#### newKeyPairParam

* **概要**: コロン2つ（`::`）で区切られたキー・値ペアを持つ複合パラメータ（`scroll` の `scrollDir` や、`assist` の `assistPos` など）を設定します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_key` : `string` | キー数（識別子） |
|  | `_name` : `string` | パラメータ名 |
|  | `_pairName` : `string` | 詳細設定を格納する変数名 |
|  | `_defaultName` : `string` | パラメータの初期プロパティ名（デフォルト: `''`） |
|  | `_defaultVal` : `number` | パラメータの初期一律設定値（デフォルト: `0`） |
| **戻り値** | なし | `g_keyObj` へオブジェクト形式でデータを直接格納します |

#### setKeyDfVal（外部関数）

* **概要**: 各種パラメータ（`chara`, `pos`, `keyGroup`, `div`, `divMax`）が未指定だった場合、ベースとなるキー配列長を基準にデフォルト値を自動生成して補完します。

| 要素 | 変数名 / 型 | 説明 |
| --- | --- | --- |
| **引数** | `_ptnName` : `string` | 対象となるパターン識別名 |
| **戻り値** | なし | `g_keyObj` の未定義プロパティを直接補完します |

---

### 2. メイン処理の流れ

`keysConvert` が呼び出されると、以下の順序で処理が実行されます。

1. **対象キーリストの確定**  
引数 `keyExtraList` がない場合、`_dosObj` のプロパティから `g_keyObj.defaultProp`（通常は `keyCtrl`）で始まるものを検索し、対象となる追加キーの一覧（配列）を自動抽出します。対象がない場合は空配列を返して終了します。
2. **キーごとのループ処理**  
抽出された `keyExtraList` 内の各 `newKey` に対して、以下のパラメータを順次解析・設定します。
    * **基本属性**: `keyName`, `minWidth`, `movLock`, `initManual`, `keyHelp(言語別)`
    * **入力・配置系**: `keyCtrl` (コンフィグ), `chara` (接頭辞), `color` (色), `stepRtn` (回転量)
    * **レーン位置・分割数**: `div` (区切り位置), `pos` (ステップゾーン位置)  
    *※この時点で未設定の項目があれば、`setKeyDfVal` によりデフォルト値が自動適用されます。*
    * **表示・プレイ補助**: `blank`, `scale`, `keyRetry`, `keyTitleBack`, `transKey`, `flatMode`, `shuffle`, `keyGroup`, `keyGroupOrder`
    * **配置・演出詳細**: `scroll` (スクロール方向), `assist` (アシスト位置), `layerGroup` (レイヤー群), `layerTrans` (アニメーション情報)
3. **後処理**  
`keyRetry` および `keyTitleBack` に設定された文字列を、最終的に内部で利用するキーコードへと変換します。
4. **エラーハンドリング**  
解析中に例外が発生した場合は、対象キーを `g_headerObj.undefinedKeyListFinal` に退避させ、コンソールに警告を出力します。