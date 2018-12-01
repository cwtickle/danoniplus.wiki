# オブジェクトリファレンス
- danoni_main.js で定義されており、cumtom側で制御できるオブジェクトを定義する。

## ライフゲージ

|変数名|規定値|内容|
|----|----|----|
|C_CLR_MAXLIFE|#440000|ライフゲージのライフがMAX時の色|
|C_CLR_CLEARLIFE|#004444|ノルマ以上のライフ時の色|
|C_CLR_DEFAULTLIFE|#444444|ノルマ未満のライフ時の色|
|C_CLR_BORDER|#555555|ノルマ位置を示す数字の背景色|
|C_CLR_BACKLIFE|#222222|ライフゲージの裏側の背景色|

## 判定許容フレーム数 (g_judgObj)

### arrowJ
- 矢印の許容フレーム数。  
左から「イイ」「シャキン」「マターリ」「ショボーン」の許容フレーム数、  
「ウワァン」の判定開始フレーム数を表す。  
```javascript
g_judgObj.arrowJ = [2, 4, 6, 8, 8];
```

### frzJ
- フリーズアローの許容フレーム数。  
左から「キター」「セフセフ」の許容フレーム数、  
「イクナイ」の判定開始フレーム数を表す。　※セフセフは未実装
```javascript
g_judgObj.frzJ = [2, 4, 8];
```

## ランク表示 (g_rankObj)

### rankMarks
```javascript
g_rankObj.rankMarks = ["SS", "S", "SA", "AAA", "AA", "A", "B"];
```
- ランク文字の定義。上位ランク順に記載する。
- PF, C, Fランクは別定義。

### rankRate
```javascript
g_rankObj.rankRate = [97, 90, 85, 80, 75, 70, 50];
```
- ランクの獲得条件(総スコアのパーセント表記)。数字必須。  
- rankMarksと同じ配列数とすること。  

### rankColor
```javascript
g_rankObj.rankColor = ["#00ccff", "#6600ff", "#ff9900", "#ff0000", "#00ff00", "#ff00ff", "#cc00ff"];
```
- ランクの色。カラーコード指定。  
- rankMarksと同じ配列数とすること。  


## function: setVal
- 変数の中身の型をチェックし、指定された型に変換する。
- 不適切な値の場合は、デフォルト値を返却する。
- undefinedやNaN、空白など、扱いにくい変数が入りそうなときに  
チェックを兼ねて使用する。

|引数|型|内容|
|----|----|----|
|_checkStr|string|型チェック対象の変数|
|_defaultStr|string|型チェックがNGの場合のデフォルト値|
|_type|string|チェックする型<br>("number":整数, "float":小数, "string":文字列)|

### 使用例
```javascript
const checkStr = "abc123";
const returnStr1 = setVal(checkStr, "a", "string");  // abc123
const returnStr2 = setVal(checkStr, 0, "number");    // 0
```