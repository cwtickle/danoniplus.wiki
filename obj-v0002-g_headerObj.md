[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_headerObj

### 概要
- 初期化時に作成されるオブジェクト。`headerConvert ()`関数にて作成される。  
譜面データのうち、譜面ヘッダーの情報を取り出して(厳密にはg_rootObjから)、必要な変換、補完処理を掛けて格納している。  
```javascript
g_headerObj.keyX = value;
```

### プロパティ
- customFont (string)
- musicTitles (array)
- musicTitlesForView (array)
- artistNames (array)
- musicNos (array)
- artistName (string)
- artistUrl (string)
- minSpeed (float)
- maxSpeed (float)
- keyRetry (number)
- keyRetryDef (number)
- keyTitleBack (number)
- keyTitleBackDef (number)
- frzAttempt (number)
- tuning (string)
- creatorUrl (string)
- tuningInit (string)
- keyLabels (array)
- difLabels (array)
- initSpeeds (array)
- lifeBorders (array)
- lifeRecoverys (array)
- lifeDamages (array)
- lifeInits (array)
- creatorNames (array)
- keyLists (array)
- difSelectorUse (boolean)
- defaultColorgrd (boolean)
- colorCdPaddingUse (boolean)
- maxLifeVal (float)