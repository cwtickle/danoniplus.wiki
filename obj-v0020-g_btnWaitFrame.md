[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_btnWaitFrame
### 概要
- ボタン及びショートカットキーが有効化するまでのフレーム数を管理するオブジェクト。
- 画面別にプロパティを持つ。
- 画面別プロパティは割り当てキー毎に、以下の項目を持っている。
  - `b_frame` : ボタンが有効化するまでのフレーム数
  - `s_frame` : ショートカットキーが有効化するまでのフレーム数
  - `initial` : `true`にすると2回目以降はすぐに利用できるようになる。  
`g_initialFlg`を利用しており、タイトル画面及び設定画面でのみ使用できる。

### 生成タイミング
- 初回起動時

### プロパティ
```javascript
const g_btnWaitFrame = {
    initial: { b_frame: 0, s_frame: 0 },
    title: { b_frame: 0, s_frame: 0 },
    option: { b_frame: 0, s_frame: 0, initial: true },
    settingsDisplay: { b_frame: 0, s_frame: 0 },
    loading: { b_frame: 0, s_frame: 0 },
    main: { b_frame: 0, s_frame: 0 },
    keyConfig: { b_frame: 0, s_frame: 0 },
    result: { b_frame: 0, s_frame: 120 },
};
```

### 更新履歴

|Version|変更内容|
|----|----|
|[v20.2.0](../releases/tag/v20.2.0)|・初回実装|