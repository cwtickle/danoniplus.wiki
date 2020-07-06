[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_rootObj

### 概要
- 初期化時に作成されるオブジェクト。`dosConvert ()`関数にて作成される。  
譜面データ内で`|keyX=value|`の形式で入力すると、以下が実行されたものと同じ状況になる。
```javascript
g_rootObj.keyX = value;
```