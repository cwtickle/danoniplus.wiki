
**[English](https://github.com/cwtickle/danoniplus-docs/wiki/AboutObjectViewing) | Japanese**

| [< オブジェクト構成・ボタン](./DOM) | **オブジェクト表示仕様** | [疑似フレーム処理仕様 >](./AboutFrameProcessing) |

# オブジェクト表示仕様

- 前提条件画面やデータ管理画面で表示しているオブジェクト表示（`formatObject`関数）の仕様です。
- 基本的にJSON形式でフォーマットして表示しますが、画面表示時は装飾を入れています。

## 共通

- 前提条件画面で表示するオブジェクトの一覧は`g_settings.preconditions`で管理しています。
- ver40.7.0時点のリストは次の通りです。カスタムJS側で追加も可能です。

```javascript
g_settings.preconditions = [
    `g_rootObj`, `g_headerObj`, `g_keyObj`, `g_scoreObj`, `g_workObj`,
    `g_detailObj`, `g_stateObj`, `g_attrObj`, `g_editorTmp`, `g_editorTmp2`,
];
```

### オブジェクト

- `"プロパティ名": {内容}`の形式で表示します。
- プロパティ内にオブジェクトがある場合は、ネストして表示します。

<img src="https://github.com/user-attachments/assets/96c05ab2-11cf-4dfa-a4b2-bb4e7c3ca691" width="50%">

### 配列

- 配列は二次元以上の配列があった場合に1回だけフォーマットする仕様です。

<img src="https://github.com/user-attachments/assets/484f5e8d-113f-4673-9f65-857e6368a53f" width="60%">

### カラーコード (装飾有効時)

- カラーコード（6桁・8桁）を検知して、実際の色を併記します。

<img src="https://github.com/user-attachments/assets/8024918a-bb39-4b14-a466-fabfe60f1159" width="70%">

### ブール値 (装飾有効時)

- true/false, ONの値を検知して、装飾します。

<img src="https://github.com/user-attachments/assets/08dba19d-86b2-45b8-9b5d-1eecbf8df56d" width="60%">

### 割り当てキーの表示 (装飾有効時、プロパティ限定)

- 対象のプロパティ: keyCtrl*X*, keyRetry*X*, keyTitleBack*X*
- 内部的に保持しているキーコードを、実際の割り当てキーに変換して表示します。
- 言語設定によって切り替わるようになっています。

<img src="https://github.com/user-attachments/assets/be446ccf-6dc4-48f6-8134-c97515106a48" width="60%">

### スクロール方向の表示 (装飾有効時、プロパティ限定)

- 対象のプロパティ: scrollDir*X*
- スクロール方向を色付きで併記します。

<img src="https://github.com/user-attachments/assets/d500c109-8bd8-4b47-adc8-8c8f6c3dfcd7" width="60%">

### 配列のセット表示 (装飾有効時、プロパティ限定)

- 対象のプロパティ: colorData, scrollchData など (g_dataSetObjで定義)
- 3つで1セットなど、組になっている配列を行に分割して表示します。
- `フレーム数: 表示1, 表示2`の形式で表示します。

<img src="https://github.com/user-attachments/assets/821783cd-153a-4660-bf84-af5a43c95fb1" width="60%">

- 対象はg_dataSetObjで定義しており、ver40.6.0時点で以下の通りです。プロパティ名に1セットあたりの数を指定します。

```javascript
const g_dataSetObj = {
    2: [`speedData`, `boostData`],
    4: [`colorData`, `arrowCssMotionData`, `frzCssMotionData`,
        `dummyArrowCssMotionData`, `dummyFrzCssMotionData`],
    5: [`ncolorData`, `scrollchData`],
}
```

### 100以上の配列 (装飾有効時)

- 配列長が100以上の場合、`配列番号: 中身`の形式で表示します。

<img src="https://github.com/user-attachments/assets/5cb1e038-7b7e-4522-8676-eefb92d06e84" width="50%">


## カスタムキー定義 / Dancing☆Onigiriエディター (CW Edition対応)

- g_editorTmpオブジェクトにて、Dancing☆Onigiri エディター(CW Edition対応)で使える定義フォーマットを自動生成します。

### 基本仕様

- エディター上、上下左右及び「B」「Space」は予約されているため、他のキーで代替します。
- 代替先に同じものがいるかどうかは見ません。その場合は個別に調整してください。
- idの値については、`keyCtrlXのリスト数×100 + (0～99までの乱数)`で定義しています。
こちらも既存のエディターのid値と同じかは確認できないので、必要に応じて変更してください。

|元のキー|代替先|
|----|----|
|ArrowLeft|KeyU|
|ArrowDown|KeyI|
|ArrowUp|Digit8|
|ArrowRight|KeyO|
|Space|KeyG|
|KeyB|KeyH|
|Enter|BackSlash|
|ShiftLeft|KeyZ|
|ShiftRight|Slash|
|Tab|KeyQ|

<img src="https://github.com/user-attachments/assets/1329dbb4-6885-4905-977a-846671049387" width="90%">

### keyGroup定義がある場合 (主にトランスキー)

- keyGroup*X*の定義がある場合は、keyGroupごとに定義を分割します。
- プロパティ名は `キー名_1, キー名_2, ...` のように表示します。

<img src="https://github.com/user-attachments/assets/1e7fefe0-3695-486e-a702-a481e961d05a" width="90%">


## カスタムキー定義 / ダンおに譜面作成エディタ ver3

- g_editorTmp2オブジェクトにて、ダンおに譜面作成エディタ ver3で使える定義フォーマットを自動生成します。

### 基本仕様

- カスタムキーが複数ある場合は複数分出力されるので、切り取って使うことを想定しています。
- 出力時の文字コードはUTF-8です。エディターのテンプレートファイルがANSI（SHIFT-JIS）のため、ファイル保存時はANSI（SHIFT-JIS）に変換して保存してください。

|項目|自動生成仕様|
|----|----|
|\$key|カスタムキー定義のキー数。keyNameXで設定している名前ではありません。|
|\$map|レーンごとの色。最大7つまで指定可能なため、7つを超えた場合は0から振り直します。<br>また、CW Editionと異なりおにぎりが0相当（CW Editonは2）のため、<br>0～2に限り1, 2, 0の順に割り当てます。|
|\$pos|列の幅。デフォルトは24で、矢印以外が指定された場合に28に設定します。<br>※stepRtnXの値を参照して決定しています。|
|\$txt|列の上部に表示するテキスト。割り当てキー名を表示します。<br>1つのキーに対して複数ある場合でも表示は1種類のみです。<br>また、区切り文字の関係でカンマが使えないためカンマは除去します。|
|\$conv1|範囲内のノート位置変換を行うルーチン。ミラー配置のみ自動生成します。<br>既存のシャッフルグループを使って、シャッフルグループ間でミラーになるように設定します。<br>複数あれば、複数分自動生成されます。|

<img src="https://github.com/user-attachments/assets/a2d92a93-e04a-4305-b4b0-5a44d4a1f99f" width="70%">

## 更新履歴

|Version|変更内容|
|----|----|
|[v40.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.7.0)|・ダンおに譜面作成エディタ ver3のカスタムキー定義を自動生成する機能を追加<br>・Dancing☆Onigiri エディター(CW Edition対応)についてカスタムキー定義のorderGroupsの自動生成に対応|
|[v40.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.6.0)|・keyRetryX, keyTitleBackX について実際の割り当てキーを表示する設定を追加<br>・値が「ON」を検知して装飾する設定を追加|
|[v40.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v40.3.1)|・配列のセット表示の設定を追加|
|[v40.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.3.0)|・Dancing☆Onigiriエディター (CW Edition対応)のカスタムキー定義を自動生成する機能を追加|
|[v40.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.2.0)|・ブール値を検知して装飾する設定を追加<br>・スクロール方向の表示の装飾設定を追加|
|[v40.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.0.0)|・配列長が100以上のときに配列要素ごとに表示する設定を追加|
|[v39.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.7.0)|・カラーコード部分に実際の色を表示する設定を追加<br>・キーコードに実際の割り当てキーを表示する設定を追加|
|[v39.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.5.0)|・初期実装|


| [< オブジェクト構成・ボタン](./DOM) | **オブジェクト表示仕様** | [疑似フレーム処理仕様 >](./AboutFrameProcessing) |
