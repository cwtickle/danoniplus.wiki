[← 譜面ヘッダー仕様に戻る](dos_header)
## skinType
### 使い方
```
|skinType=skyblue|
|skinType=skyblue,background|
|skinType=skyblue,(..)background|
```
### 説明
適用するスキン名を指定します。カンマ区切りで、最大2つまで指定が可能です。  
未指定の場合、`default`スキンが適用されます。  
1つ目は共通スキン、2つ目は作品個別スキンのような使い方が可能です。

### 補足  
両方で同じスタイルが指定された場合は、以下の優先度で適用されます。  
なお、`!important`指定した場合はこの限りではありません。

2つ目のスキン ＞ 1つ目のスキン ＞ ページ直指定 ＞ danoni_main.css

### バージョン履歴

|Version|変更内容|
|----|----|
|[v10.0.0](../releases/tag/v10.0.0)|初回実装|