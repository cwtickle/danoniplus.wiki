[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_stateObj

### 概要
- 各種設定の状態を管理するオブジェクト。初期化時に作成される。  
- 設定画面やDisplay画面で表示される設定の変更と連動して、g_stateObjも変化する。
```javascript
g_stateObj.speed = 7;
g_stateObj.motion = `Brake`;
```

### 生成タイミング
- 初期に生成される。  
ただし、設定を変更するとそれに応じて値が変わる。
