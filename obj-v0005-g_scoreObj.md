[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

## g_scoreObj

### 概要
- 譜面に関連するオブジェクト。  
初期化時は作成されず、譜面データに依存するプロパティが格納される。  
```javascript
g_scoreObj.arrowData = [];
g_scoreObj.frzData = []
```

### 生成タイミング
- タイトル画面開始時、ロード画面時の一時変数、プレイ開始前、結果画面表示時。

### プロパティ
#### タイトル画面
- titleFrameNum
- backTitleFrameNum
- maskTitleFrameNum
- backTitleLoopCount
- maskTitleLoopCount

#### ロード画面
- arrowData
- frzData
- dummyArrowData
- dummyFrzData
- speedData
- boostData
- colorData
- acolorData
- shadowColorData
- ashadowColorData
- arrowCssMotionData
- frzCssMotionData
- dummyArrowCssMotion
- dummyFrzCssMotion
- wordData
- wordMaxDepth
- maskData
- maskMaxDepth
- backData
- backMaxDepth

#### メイン画面
- frameNum
- baseFrame
- fadeOutFrame
- fadeOutTerm
- fullFrame
- nominalFrameNum

#### 結果画面
- resultFrameNum
- backResultFrameNum
- maskResultFrameNum
- backResultLoopCount
- maskResultLoopCount