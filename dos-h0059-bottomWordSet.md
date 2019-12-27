[← 譜面ヘッダー仕様に戻る](dos_header)
## bottomWordSet

### 使い方
```
|bottomWordSet=true|
```
### 説明
下側の歌詞表示位置を、ステップゾーン位置に連動させるかを設定します。    

デフォルトは`false`(連動しない)です。

|値|既定|内容|
|----|----|----|
|false|*|下側ステップゾーン位置と連動しない|
|true||下側ステップゾーン位置と連動する|

### 関連項目
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) ステップゾーンのY座標位置
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) ステップゾーン(下)のY座標現位置からの差分

### 更新履歴

|Version|変更内容|
|----|----|
|[v11.1.1](../releases/tag/v11.1.1)|初回実装|