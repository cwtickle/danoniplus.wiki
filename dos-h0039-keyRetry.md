**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0039-keyRetry) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [プレイ時の初期設定](dos_header#-プレイ時の初期設定) &gt; [画面表示・キーコントロール](dos_header#画面表示キーコントロール)

| [<- finishView](dos-h0023-finishView) | **keyRetry / keyPause** | [keyTitleBack ->](dos-h0040-keyTitleBack) |

## keyRetry / keyPause
- リトライ, ポーズ(一時停止／再開)を行うショートカットキーの設定

### 使い方
```
|keyRetry=9|
|keyRetry=Tab|

|keyPause=17|
|keyPause=AltLeft|
```
### 説明

#### keyRetry

プレイ中ショートカットで、リトライに割り当てるキーのキーコードもしくはキー名を指定します。  
デフォルトは8(BackSpace)。  
キー毎の設定である、[keyRetryX_Y](./keys)よりも優先されます。  

#### keyPause

プレイ中ショートカットで、一時停止／再開に割り当てるキーのキーコードもしくはキー名を指定します。  
デフォルトは19(Pause)。  
キー毎の設定である、[keyPauseX_Y](./keys)よりも優先されます。  

### 関連項目
- [keyTitleBack](./dos-h0040-keyTitleBack) [:pencil:](./dos-h0040-keyTitleBack/_edit) タイトルバックを行うショートカットキーの設定
- [キー数仕様](./keys)
- [KeyCtrl属性で使用するキーコード](./KeyCtrlCodeList)

### 更新履歴

|Version|変更内容|
|----|----|
|[v50.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v50.1.0)|・初回実装 (keyPause)|
|[v31.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.4.0)|・[KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code)及び略記での指定に対応|
|[v5.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.10.0)|・初回実装 (keyRetry)|

| [<- finishView](dos-h0023-finishView) | **keyRetry / keyPause** | [keyTitleBack ->](dos-h0040-keyTitleBack) |