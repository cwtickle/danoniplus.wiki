[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_btnAddFunc / g_cxtAddFunc

### 概要
- ボタンの処理拡張を管理するオブジェクト。
- `g_btnAddFunc`はボタン左クリック時、`g_cxtAddFunc`はボタン右クリック時の処理拡張を表す。
- `g_btnAddFunc.[ボタンid名]` もしくは `g_cxtAddFunc.[ボタンid名]`の形式で指定する。  
ボタンの既定処理が行われた後、これらの変数が指定されていれば実行される。
- ボタンの既定処理をやめたい場合、これと合わせて[**g_btnDeleteFlg** / **g_cxtDeleteFlg**](obj-v0019-g_btnDeleteFlg)を使用する。

```javascript
function customTitleInit() {
    g_btnAddFunc.btnStart = evt => {
        evt.target.style.background = `#9999ff`; // evt.targetでボタン本体に対する処理を記述できる
        commentInit(); // g_btnAddFunc.(ボタンID) に関数を定義することでその処理を後から挿入
    };

    g_cxtAddFunc.btnStart = evt => {
        commentInit(); // g_cxtAddFunc.(ボタンID) に関数を定義することでその処理を後から挿入
    };
}
```

### 生成タイミング
- 初回起動時

### プロパティ
- (固定で指定されているものは初期では無し)

### 関連項目
- [createCss2Button](fnc-c0004-createCss2Button)
- [commonKeyDown](fnc-c0007-commonKeyDown)
- [**g_btnDeleteFlg** / **g_cxtDeleteFlg**](obj-v0019-g_btnDeleteFlg)