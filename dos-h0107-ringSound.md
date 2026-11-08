**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0107-ringSound) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [クレジット関連、共通設定](dos_header#-クレジット関連共通設定)

| [<- musicGroup](./dos-h0102-musicGroup) | **ringSound** | [musicFolder ->](./dos-h0013-musicFolder) |

## ringSound
- リング音に当てる効果音の設定（デフォルト音に上書き）

### 使い方
```
|ringSound=1.mp3,2.mp3,(..)3.mp3|
|ringSound=,,,,5.wav|
```

### 説明
- デフォルトで用意している音を上書きして別の効果音を割り当てたいときに使用する設定です。
- カンマ区切りで指定します。
- 相対パス指定などmuslcUrlと同じような指定が可能です。

### 関連項目
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) 楽曲ファイル名

### 更新履歴

|Version|変更内容|
|----|----|
|[v52.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v52.2.1)|・初回実装|

| [<- musicGroup](./dos-h0102-musicGroup) | **ringSound** | [musicFolder ->](./dos-h0013-musicFolder) |
