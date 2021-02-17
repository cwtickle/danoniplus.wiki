[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## createScText
### 概要
  - ショートカットキーの画面表示を行う関数。
  - [g_shortcutObj](obj-v0017-g_shortcutObj)よりボタンに対応するショートカットキーが存在すれば、  
そのキーをボタンの左上に表示する。
  - ショートカットキーが存在しない場合は何も表示しない。

### 引数（括弧内はデフォルト値）

|引数|型|必須|指定内容|
|----|----|----|----|
|_obj|object|*|ボタンオブジェクト|
|_settingLabel|string|*|ラベルに指定する任意の名前|
|----|object||※下記のオブジェクト引数を参照|

### オブジェクト引数
- オブジェクト引数は全て任意。指定が無い場合はデフォルト値が採用される。

|引数|型|デフォルト|用途|
|----|----|----|----|
|displayName|string|option|画面名|
|dfLabel|string||ショートカットキー表示に使用する代替文字列。<br>未指定の場合はg_shortcutObjに対応するキー名を表示する。<br>複数キーの組み合わせの場合、対応するキー名が取得できないため、この項目がある。|
|targetLabel|string|`lnk${_settingLabel}R`|ショートカットキーを検索するボタンのID名。<br>通常は_objと同じ名前のIDになるが、設定画面の各項目では右回り・左回りで複数のボタンがあるため、この項目がある。|
|x|number|95|ショートカットキー表示位置のX座標|

### 返却値
- なし

### 使用例
```javascript
createScText(spriteList.difficulty, `Difficulty`);
createScText(lnkScoreDetail, `ScoreDetail`, { targetLabel: `lnkScoreDetail`, x: -10 })
```

### 関連項目
- [**g_shortcutObj**](obj-v0017-g_shortcutObj)