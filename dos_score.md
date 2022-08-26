# 譜面本体仕様
- 譜面データは、譜面ヘッダーと譜面本体、画面効果データ(フッター)の3つから構成されます。  
譜面本体の仕様はParaFlaソースのものとほぼ同一です。  
    - Chart data consists of three parts: chart header, chart body, and screen effect data (footer).

## データ書式
- 数字のデータは、矢印・フリーズアローがステップゾーンに到達したフレーム数を順に記載します。
    - The numerical data is the number of frames in which the arrow or freeze-arrow reached the step zone in sequence.
- フリーズアローの場合は、開始と終了の2つで1セットです。下記の例では2つのフリーズアローが流れます。
    - In the case of freeze-arrows, one set consists of a start and an end. In the example below, two freeze-arrows are played.
```
|left_data=200,220,240,260|
|frzLeft_data=300,320,360,380|
```

## 複数譜面の場合の書式
- 複数譜面（2譜面目以降）の場合、`_data`の前に数字を入れることで区別します。
    - In the case of multiple scores, from the second chart onward, they are distinguished by putting a number in front of `_data`.
- left2_data, down2_data なら2譜面目、left3_data, down3_data なら3譜面目といった具合です。
    - If *left2_data*, *down2_data*, then it is the second chart, if *left3_data*, *down3_data*, then it is the third chart, and so on.

## キー別のデータ名（標準搭載キー）
- ここでは譜面本体の仕様を記述しています。  
Noは上から下、左から右になるように割り振っています。パターン1基準。  
    - This section describes the specifications of the score itself. No. is assigned from top to bottom and left to right. Pattern 1 Standard.

### 5key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|←|0|0|
|1|上|down_data|frzDown_data|↓|0|0|
|2|上|up_data|frzUp_data|↑|0|0|
|3|上|right_data|frzRight_data|→|0|0|
|4|上|space_data|frzSpace_data|Space|2|1|

### 7key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|S|0|0|
|1|上|leftdia_data|frzLdia_data|D|1|0|
|2|上|down_data|frzDown_data|F|0|0|
|3|上|space_data|frzSpace_data|Space|2|1|
|4|上|up_data|frzUp_data|J|0|0|
|5|上|rightdia_data|frzRdia_data|K|1|0|
|6|上|right_data|frzRight_data|L|0|0|

### 7ikey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|Z|2|0|
|1|上|leftdia_data|frzLdia_data|X|2|0|
|2|上|down_data|frzDown_data|C|2|0|
|3|上|space_data|frzSpace_data|←|0|1|
|4|上|up_data|frzUp_data|↓|0|1|
|5|上|rightdia_data|frzRdia_data|↑|0|1|
|6|上|right_data|frzRight_data|→|0|1|

### 8key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|S|0|0|
|1|上|leftdia_data|frzLdia_data|D|1|0|
|2|上|down_data|frzDown_data|F|0|0|
|3|上|space_data|frzSpace_data|Space|2|1|
|4|上|up_data|frzUp_data|J|0|0|
|5|上|rightdia_data|frzRdia_data|K|1|0|
|6|上|right_data|frzRight_data|L|0|0|
|7|上|sleft_data|sfrzLeft_data|Enter|2|2|

### 9Akey(DP)
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|S|0|0|
|1|上|down_data|frzDown_data|D|0|0|
|2|上|up_data|frzUp_data|E (R)|0|0|
|3|上|right_data|frzRight_data|F|0|0|
|4|上|space_data|frzSpace_data|Space|2|1|
|5|上|sleft_data|sfrzLeft_data|J|3|2 (0)|
|6|上|sdown_data|sfrzDown_data|K|3|2 (0)|
|7|上|sup_data|sfrzUp_data|I|3|2 (0)|
|8|上|sright_data|sfrzRight_data|L|3|2 (0)|

### 9Bkey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|A|1 (3)|0|
|1|上|down_data|frzDown_data|S|0 (2)|0|
|2|上|up_data|frzUp_data|D|1|0|
|3|上|right_data|frzRight_data|F|0|0|
|4|上|space_data|frzSpace_data|Space|2|1|
|5|上|sleft_data|sfrzLeft_data|J|0|0|
|6|上|sdown_data|sfrzDown_data|K|1|0|
|7|上|sup_data|sfrzUp_data|L|0 (2)|0|
|8|上|sright_data|sfrzRight_data|+|1 (3)|0|

### 9ikey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleft_data|sfrzLeft_data|←|0|0|
|1|上|sdown_data|sfrzDown_data|↓|0|0|
|2|上|sup_data|sfrzUp_data|↑|0|0|
|3|上|sright_data|sfrzRight_data|→|0|0|
|4|下|left_data|frzLeft_data|A|2|1|
|5|下|down_data|frzDown_data|S|2|1|
|6|下|up_data|frzUp_data|D|2|1|
|7|下|right_data|frzRight_data|F|2|1|
|8|下|space_data|frzSpace_data|Space|2|1|


### 11key, 11Lkey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleft_data|sfrzLeft_data|← / W|3|0|
|1|上|sdown_data|sfrzDown_data|↓ / E|3|0|
|2|上|sup_data|sfrzUp_data|↑ / 3 (4)|3|0|
|3|上|sright_data|sfrzRight_data|→ / R|3|0|
|4|下|left_data|frzLeft_data|S|0|1|
|5|下|leftdia_data|frzLdia_data|D|1|1|
|6|下|down_data|frzDown_data|F|0|1|
|7|下|space_data|frzSpace_data|Space|2|2|
|8|下|up_data|frzUp_data|J|0|1 (3)|
|9|下|rightdia_data|frzRdia_data|K|1|1 (3)|
|10|下|right_data|frzRight_data|L|0|1 (3)|

### 11Wkey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleft_data|sfrzLeft_data|1 (2)|2|0|
|1|上|sdown_data|sfrzDown_data|T|3|0|
|2|上|sup_data|sfrzUp_data|Y|3|0|
|3|上|sright_data|sfrzRight_data|0 (-)|2|0|
|4|下|left_data|frzLeft_data|S|0|1|
|5|下|leftdia_data|frzLdia_data|D|1|1|
|6|下|down_data|frzDown_data|F|0|1|
|7|下|space_data|frzSpace_data|Space|2|2|
|8|下|up_data|frzUp_data|J|0|1|
|9|下|rightdia_data|frzRdia_data|K|1|1|
|10|下|right_data|frzRight_data|L|0|1|


### 11ikey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|left_data|frzLeft_data|S|0|0|
|1|上|down_data|frzDown_data|X (C)|0|0|
|2|上|gor_data|frzGor_data|D|2|1|
|3|上|up_data|frzUp_data|E (R)|0|0|
|4|上|right_data|frzRight_data|F|0|0|
|5|上|space_data|frzSpace_data|Space|2|2|
|6|上|sleft_data|sfrzLeft_data|J|3|3 (0)|
|7|上|sdown_data|sfrzDown_data|M (&lt;)|3|3 (0)|
|8|上|siyo_data|sfrzIyo_data|K|2|4 (1)|
|9|上|sup_data|sfrzUp_data|I (O)|3|3 (0)|
|10|上|sright_data|sfrzRight_data|L|3|3 (0)|

### 12key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleft_data|sfrzLeft_data|U|3|0|
|1|上|sdown_data|sfrzDown_data|I|3|0|
|2|上|sup_data|sfrzUp_data|8 (9)|3|0|
|3|上|sright_data|sfrzRight_data|O|3|0|
|4|下|oni_data|foni_data|Space|2|1|
|5|下|left_data|frzLeft_data|N|0|2|
|6|下|leftdia_data|frzLdia_data|J|1|2|
|7|下|down_data|frzDown_data|M|0|2|
|8|下|space_data|frzSpace_data|K|1|2|
|9|下|up_data|frzUp_data|&lt;|0|2|
|10|下|rightdia_data|frzRdia_data|L|1|2|
|11|下|right_data|frzRight_data|&gt;|0|2|

### 13key(TP)
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|tleft_data|tfrzLeft_data|←|4|0|
|1|上|tdown_data|tfrzDown_data|↓|4|0|
|2|上|tup_data|tfrzUp_data|↑|4|0|
|3|上|tright_data|tfrzRight_data|→|4|0|
|4|下|left_data|frzLeft_data|S|0|1|
|5|下|down_data|frzDown_data|D|0|1|
|6|下|up_data|frzUp_data|E (R)|0|1|
|7|下|right_data|frzRight_data|F|0|1|
|8|下|space_data|frzSpace_data|Space|2|2|
|9|下|sleft_data|sfrzLeft_data|J|3|3|
|10|下|sdown_data|sfrzDown_data|K|3|3|
|11|下|sup_data|sfrzUp_data|I|3|3|
|12|下|sright_data|sfrzRight_data|L|3|3|

### 14key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleftdia_data|sfrzLdia_data|T (Y)|4|3|
|1|上|sleft_data|sfrzLeft_data|U|3|0|
|2|上|sdown_data|sfrzDown_data|I|3|0|
|3|上|sup_data|sfrzUp_data|8 (7, 9)|3|0|
|4|上|sright_data|sfrzRight_data|O|3|0|
|5|上|srightdia_data|sfrzRdia_data|@ (P)|4|3|
|6|下|oni_data|foni_data|Space|2|1|
|7|下|left_data|frzLeft_data|N|0|2|
|8|下|leftdia_data|frzLdia_data|J|1|2|
|9|下|down_data|frzDown_data|M|0|2|
|10|下|space_data|frzSpace_data|K|1|2|
|11|下|up_data|frzUp_data|&lt;|0|2|
|12|下|rightdia_data|frzRdia_data|L|1|2|
|13|下|right_data|frzRight_data|&gt;|0|2|

### 14ikey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|gor_data|frzGor_data|Z (W)|2|0|
|1|上|space_data|frzSpace_data|X (E)|2|0|
|2|上|iyo_data|frzIyo_data|C (R)|2|0|
|3|上|left_data|frzLeft_data|←|3|1|
|4|上|down_data|frzDown_data|↓|3|1|
|5|上|up_data|frzUp_data|↑|3|1|
|6|上|right_data|frzRight_data|→|3|1|
|7|下|sleft_data|sfrzLeft_data|S|0|2|
|8|下|sleftdia_data|sfrzLdia_data|D|1|2|
|9|下|sdown_data|sfrzDown_data|F|0|2|
|10|下|sspace_data|sfrzSpace_data|Space|2|3|
|11|下|sup_data|sfrzUp_data|J|0|2|
|12|下|srightdia_data|sfrzRdia_data|K|1|2|
|13|下|sright_data|sfrzRight_data|L|0|2|

### 15Akey, 15Bkey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|sleft_data|sfrzLeft_data|W|3|0|
|1|上|sdown_data|sfrzDown_data|E|3|0|
|2|上|sup_data|sfrzUp_data|3 (4)|3|0|
|3|上|sright_data|sfrzRight_data|R|3|0|
|4|上|tleft_data|tfrzLeft_data|← / U|4|1 (2, 1)|
|5|上|tdown_data|tfrzDown_data|↓ / I|4|1 (2, 1)|
|6|上|tup_data|tfrzUp_data|↑ / 8 (9)|4|1 (2, 1)|
|7|上|tright_data|tfrzRight_data|→ / O|4|1 (2, 1)|
|8|下|left_data|frzLeft_data|S|0|2|
|9|下|leftdia_data|frzLdia_data|D|1|2|
|10|下|down_data|frzDown_data|F|0|2|
|11|下|space_data|frzSpace_data|Space|2|3|
|12|下|up_data|frzUp_data|J|0|2 (4, 2)|
|13|下|rightdia_data|frzRdia_data|K|1|2 (4, 2)|
|14|下|right_data|frzRight_data|L|0|2 (4, 2)|

### 16ikey
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|gor_data|frzGor_data|Z (W)|2|0|
|1|上|space_data|frzSpace_data|X (E)|2|0|
|2|上|iyo_data|frzIyo_data|C (R)|2|0|
|3|上|left_data|frzLeft_data|←|3|1|
|4|上|down_data|frzDown_data|↓|3|1|
|5|上|up_data|frzUp_data|↑|3|1|
|6|上|right_data|frzRight_data|→|3|1|
|7|下|sleft_data|sfrzLeft_data|A|1|2|
|8|下|sdown_data|sfrzDown_data|S|0|2|
|9|下|sup_data|sfrzUp_data|D|1|2|
|10|下|sright_data|sfrzRight_data|F|0|2|
|11|下|aspace_data|afrzSpace_data|Space|2|3|
|12|下|aleft_data|afrzLeft_data|J|0|2|
|13|下|adown_data|afrzDown_data|K|1|2|
|14|下|aup_data|afrzUp_data|L|0|2|
|15|下|aright_data|afrzRight_data|+|1|2|

### 17key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|aleft_data|afrzLeft_data|A|0 (1)|0|
|1|上|bleft_data|bfrzLeft_data|Z|1 (0)|0|
|2|上|adown_data|afrzDown_data|S|0 (1)|0|
|3|上|bdown_data|bfrzDown_data|X|1 (0)|0|
|4|上|aup_data|afrzUp_data|D|0 (1)|0|
|5|上|bup_data|bfrzUp_data|C|1 (0)|0|
|6|上|aright_data|afrzRight_data|F|0 (1)|0|
|7|上|bright_data|bfrzRight_data|V|1 (0)|0|
|8|上|space_data|frzSpace_data|Space|2|1|
|9|上|cleft_data|cfrzLeft_data|N|3 (0)|2 (0)|
|10|上|dleft_data|dfrzLeft_data|J|4 (1)|2 (0)|
|11|上|cdown_data|cfrzDown_data|M|3 (0)|2 (0)|
|12|上|ddown_data|dfrzDown_data|K|4 (1)|2 (0)|
|13|上|cup_data|cfrzUp_data|&lt;|3 (0)|2 (0)|
|14|上|dup_data|dfrzUp_data|L|4 (1)|2 (0)|
|15|上|cright_data|cfrzRight_data|&gt;|3 (0)|2 (0)|
|16|上|dright_data|dfrzRight_data|+|4 (1)|2 (0)|

### 23key
|No|位置<br>Position|矢印<br>データ名<br>Arrow<br>name|フリーズアロー<br>データ名<br>Freeze-arrow<br>name|キー割当<br>Key<br>assignment|色<br>グループ<br>Color<br>group|シャッフル<br>グループ<br>Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|上|aleft_data|afrzLeft_data|W|3|0|
|1|上|adown_data|afrzDown_data|E|3|0|
|2|上|aup_data|afrzUp_data|3 (4)|3|0|
|3|上|aright_data|afrzRight_data|R|3|0|
|4|上|bleft_data|bfrzLeft_data|U|4|1|
|5|上|bdown_data|bfrzDown_data|I|4|1|
|6|上|bup_data|bfrzUp_data|8 (9)|4|1|
|7|上|bright_data|bfrzRight_data|O|4|1|
|8|下|left_data|frzLeft_data|Z|0|2|
|9|下|leftdia_data|frzLdia_data|S|1|2|
|10|下|down_data|frzDown_data|X|0|2|
|11|下|space_data|frzSpace_data|D|1|2|
|12|下|up_data|frzUp_data|C|0|2|
|13|下|rightdia_data|frzRdia_data|F|1|2|
|14|下|right_data|frzRight_data|V|0|2|
|15|下|oni_data|foni_data|Space|2|3|
|16|下|sleft_data|sfrzLeft_data|N|0|4|
|17|下|sleftdia_data|sfrzLdia_data|J|1|4|
|18|下|sdown_data|sfrzDown_data|M|0|4|
|19|下|sspace_data|sfrzSpace_data|K|1|4|
|20|下|sup_data|sfrzUp_data|&lt;|0|4|
|21|下|srightdia_data|sfrzRdia_data|L|1|4|
|22|下|sright_data|sfrzRight_data|&gt;|0|4|
