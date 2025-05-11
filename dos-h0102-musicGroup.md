**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0102-musicGroup) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [クレジット関連、共通設定](dos_header#-クレジット関連共通設定)

| [<- musicNo](./dos-h0012-musicNo) | **musicGroup** | [musicFolder ->](./dos-h0013-musicFolder) |

## musicGroup
- 選曲モード時の楽曲グループ設定

### 使い方
```
|musicUrl=
0365_Destiny.mp3
0365_Destiny_precious.mp3
0252_JEWELS_brightness.mp3
0043_R176.mp3
0200_CarelessPrince.mp3
|
|musicGroup=0,0,2,3,4|
```

### 説明
選曲モード時に、複数の楽曲を1つの楽曲としてまとめたいときに使用します。  
1番目のmusicUrlの楽曲Noを0、2番目のmusicUrlの楽曲Noを1, ...のようにしたときに、それぞれの楽曲Noを集約したい先に変更することで集約が可能になります。

下記の例では、2番目のmusicUrlを1番目に集約します。
```
|musicGroup=0,0,2,3,4|
```
また、マイナス値を使用することで相対位置指定が可能です。下記の設定も同じ意味です。
```
|musicGroup=0,-1,2,3,4|
```
適用先が同じであれば、下記のように省略が可能です。下記の設定も同じ意味です。
```
|musicGroup=,-1|
```

### 関連項目
- [packageName](dos-h0101-packageName) [:pencil:](dos-h0101-packageName/_edit) 選曲モード及びパッケージ名の設定
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) 楽曲ファイル名

### 更新履歴

|Version|変更内容|
|----|----|
|[v41.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.1.0)|・初回実装|

| [<- musicNo](./dos-h0012-musicNo) | **musicGroup** | [musicFolder ->](./dos-h0013-musicFolder) |
