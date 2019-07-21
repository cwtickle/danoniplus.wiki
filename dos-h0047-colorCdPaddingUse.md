[← 譜面ヘッダー仕様に戻る](dos_header)
## colorCdPaddingUse

### 使い方
```
|colorCdPaddingUse=true|
```
### 説明
初期矢印色・初期フリーズアロー色のカラーコードについて、  
ゼロパディングするかどうかの設定を行います。  
例えば、`0xff`を`#0000ff`、`0xffff`を`#00ffff`のように補完します。  

[ false : ゼロパディングしない、 true : ゼロパディングする ]  
デフォルトは`false`です。

### バージョン履歴
- [v7.4.0](../releases/tag/v7.4.0)
  - 初回実装