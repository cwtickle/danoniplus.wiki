[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_headerObj

### 概要
- 初期化時に作成されるオブジェクト。`headerConvert ()`関数にて作成される。  
譜面データのうち、譜面ヘッダーの情報を取り出して(厳密にはg_rootObjから)、必要な変換、補完処理を掛けて格納している。  
```javascript
g_headerObj.keyX = value;
```