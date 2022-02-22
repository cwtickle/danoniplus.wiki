[← 共通設定ファイル仕様に戻る](dos_setting)

| 制作者クレジット | [カスタムファイル設定 -> ](dos-s0002-customFile)

## 制作者クレジット
### 譜面製作者名 (g_presetObj.tuning)
⇒ 指定があった場合に優先される譜面ヘッダー：[tuning](dos-h0017-tuning)
- デフォルトの制作者名に指定する値を設定します。  
下記の譜面製作者URLと合わせて設定しておくと、譜面ヘッダー：[tuning](dos-h0017-tuning)を省略できます。
```javascript
g_presetObj.tuning = `name`;
```

### 譜面製作者URL (g_presetObj.tuningUrl)
⇒ 指定があった場合に優先される譜面ヘッダー：[tuning](dos-h0017-tuning)
- デフォルトの制作者名URLを設定します。 
```javascript
g_presetObj.tuningUrl = `https://www.google.co.jp/`;
```

## 更新履歴

|Version|変更内容|
|----|----|
|[v26.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.0)|・変数名変更<br>　・g_presetTuning -> g_presetObj.tuning<br>　・g_presetTuningUrl -> g_presetObj.tuningUrl|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|・初期実装|
