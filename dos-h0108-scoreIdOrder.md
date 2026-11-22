**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0108-scoreIdOrder) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [クレジット関連、共通設定](dos_header#-クレジット関連共通設定)

| [<- dummyId](./dos-h0042-dummyId) | **scoreIdOrder** | [difColor ->](./dos-h0104-difColor) |

## scoreIdOrder
- 譜面の表示順の設定

### 使い方
```
|difData=
7,Normal,3.5
7,Hard,3.5
7,Another,3.5
7,Expired,3.5
7,Easy,3.5
|
|scoreIdOrder=1$2$3$Skip$0.5|
```

### 説明
譜面選択画面（選曲モードでは同じ曲内）に表示する譜面の並び順を指定します。  
譜面番号（scoreId）は変えずに、表示順だけを変更できます。  
譜面を後から追加しても、既存の譜面の譜面番号（URLの `scoreId` など）を維持したまま、任意の位置に表示させることができます。

`difData` と同じ並びで、譜面ごとの表示順を数値で指定します。  
`$` もしくは改行で区切ります。小数も指定できます。

- 数値が小さいほど先に表示されます。
- 未指定の譜面は、自身の譜面番号（1始まり）が指定されたものとして扱います。
- 同じ数値の場合は、譜面番号の小さい方が先に表示されます。
- 数字を含まない文字列を指定した場合、無効な譜面として扱われ、譜面の選択肢に表示されません。
- 指定しない場合は、これまでどおり譜面番号順に表示されます。

上記の使い方の例では、4番目の譜面（Expired）は無効、5譜面目の譜面（Easy）の表示順を 0.5 としているため、
Easy → Normal → Hard → Another の順に表示されます。

途中の譜面を飛ばして指定する場合は、空欄にします。下記は3番目の譜面のみ表示順を変更する例です。
```
|scoreIdOrder=$$1.5|
```

また、URLパラメーターの `scoreId` を指定してアクセスした場合は、その譜面番号の譜面がそのまま選択されます。  
`scoreId` を指定しなかった場合は、並び替え後の先頭の譜面が初期選択されます。

### 注意事項
- 変更されるのは表示順のみです。譜面番号は変わらないため、`dosNo` や `customGauge2`、`speed2_data` など、譜面番号に紐づく他のヘッダーの指定は変更不要です。
- 譜面ファイルを分割している場合（`dosDivide`）は、1ファイル目に記述してください。
- 選曲モードで並び替えできるのは、同じ曲内の譜面の順番のみです。曲の並び順は変更できません。
- 選曲モードで同じ曲として扱われる譜面（`musicNo` / `musicGroup` による）の中で並び替えが適用されます。曲のタイトルやBGMなどは、並べ替え後の先頭の譜面を基準に表示されることがあります。

### 関連項目
- [difData](./dos-h0021-difData) [:pencil:](./dos-h0021-difData/_edit) 譜面情報
- [musicGroup](./dos-h0102-musicGroup) [:pencil:](./dos-h0102-musicGroup/_edit) 選曲モード時の楽曲グループ設定
- [URLパラメーター](./AboutGameSystem) 譜面を指定するURLパラメーター（`scoreId`, `dif`）

### 更新履歴

|Version|変更内容|
|----|----|
|[v53.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v53.3.1)|・初回実装|

| [<- dummyId](./dos-h0042-dummyId) | **scoreIdOrder** | [difColor ->](./dos-h0104-difColor) |