**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0065-jdgPosReset) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [プレイ時の初期設定](dos_header#-プレイ時の初期設定) &gt; [プレイ画面位置の設定](dos_header#プレイ画面位置の設定)

| [<- arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) | **jdgPosReset** | [bottomWordSet ->](dos-h0059-bottomWordSet) |

## jdgPosReset
- 判定キャラクタ位置のリセット設定(Background:OFF時)

### 使い方
```
|jdgPosReset=false|
```
### 説明
判定キャラクタ及びコンボ表示について、  
Backgroundの表示がOFFのときに[arrowJdgY / frzJdgY](dos-h0058-jdgY)を初期化するかどうかを設定します。 

|値|既定|内容|
|----|----|----|
|false||初期化しない (Backgroundの設定によらず判定位置を変えない)|
|true|*|初期化する (Background:OFF時、判定位置をデフォルトに戻す)|

### 関連項目
- [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) 判定キャラクタのX/Y座標位置

### 更新履歴

|Version|変更内容|
|----|----|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|・初回実装|

| [<- arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) | **jdgPosReset** | [bottomWordSet ->](dos-h0059-bottomWordSet) |