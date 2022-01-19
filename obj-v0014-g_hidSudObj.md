[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_hidSudObj

### 概要
- Appearanceフィルタに関する各種情報を管理するオブジェクト。   
 
```javascript
const g_hidSudObj = {
    filterPos: 10,

    'Visible': 1,
    'Hidden': 0,
    'Hidden+': 0,
    'Sudden': 1,
    'Sudden+': 1,
    'Hid&Sud+': 1,

    filterPosDefault: {
        'Visible': 0,
        'Hidden': 50,
        'Sudden': 40,
    },
    pgDown: {
        'Hidden+': { OFF: `PageDown`, ON: `PageUp`, },
        'Sudden+': { OFF: `PageUp`, ON: `PageDown`, },
        'Hid&Sud+': { OFF: `PageUp`, ON: `PageDown`, },
    },
    pgUp: {
        'Hidden+': { OFF: `PageUp`, ON: `PageDown`, },
        'Sudden+': { OFF: `PageDown`, ON: `PageUp`, },
        'Hid&Sud+': { OFF: `PageDown`, ON: `PageUp`, },
    },
    std: {
        'Hidden+': { OFF: 0, ON: 1, },
        'Sudden+': { OFF: 1, ON: 0, },
        'Hid&Sud+': { OFF: 1, ON: 0, },
    },
};
```

### 生成タイミング
- 初回起動時

### プロパティ
- filterPos (number) - Appearanceフィルタの適用割合
- pgDown (object) - Appearanceフィルタを下げる場合の対応キー
- pgUp (object) - Appearanceフィルタを上げる場合の対応キー
- std (object) - Appearanceフィルタのパーセント表示の表示箇所
- filterPosDefault (object) - Appearanceフィルタの初期位置 (Visible, Hidden, Sudden時)
- (Visible, Hidden, Hidden+, Sudden, Sudden+, Hid&Sud+) (number)