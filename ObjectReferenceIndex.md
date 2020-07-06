# オブジェクトリファレンス

## 主要オブジェクト
- g_rootObj 
- **g_headerObj** 
- **g_keyObj**
- g_detailObj
- g_scoreObj
- g_wordObj
- g_resultObj
- g_rankObj
- g_hidSudObj
- g_posObj
- g_diffObj
- g_imgObj 
- g_cssObj

## 画面定義関数
- initialControl ()
- titleInit ()
  - flowTitleTimeline ()
- optionInit ()
- keyConfigInit ()
- settingsDisplayInit ()
- mainInit ()
- flowTimeline ()
- resultInit ()
- flowResultTimeline ()

## 画面定義関数（補助）
- **loadDos** (_afterFunc, _scoreId, _cyclicFlg)
- **reloadDos** (_scoreId)
- initAfterDosLoaded ()
- loadCustomJs (_afterFunc)
- loadSettingJs ()
- loadMusic ()
- initWebAudioAPI (_url)
- setAudio (_url)
- makeWarningWindow (_text)
- musicAfterLoaded ()

## 主要関数
### 共通
- transCode (_setKey)
- blockCode (_setKey)
- **setVal** (_checkStr, _default, _type)
- checkArrayVal (_checkArray, _type, _minLength)
- **$id** (_id)
- toCapitalize (_str)
- preloadFile (_as, _href, _type, _crossOrigin)
- importCssFile (_href)
- getBasicFont ()
- getStrLength (_str)
- paddingLeft (_str, _length, _chr)
- copyTextToClipboard (_textVal)
- createDiv (_id, _x, _y, _width, _height)
- **createDivCssLabel** (_id, _x, _y, _width, _height, _fontsize)
- createDivCustomLabel (_id, _x, _y, _width, _height, _color, _text, _font)
- createImg (_id, _imgPath, _x, _y, _width, _height)
- **createColorObject** (_id, _color, _x, _y, _width, _height, _rotate, _styleName)
- **createSprite** (_parentObjName, _newObjName, _x, _y, _width, _height, _options)
- **deleteChildspriteAll** (_parentObjName)
- **createCssButton** (_obj, _func)
- getTitleDivLabel (_id, _titlename, _x, _y)
- **clearWindow** ()
- **loadScript** (_url, _callback, _requiredFlg, _charset)
- makeSpriteImage (_obj)
- makeSpriteText (_obj)
- checkDuplicatedObjects (_obj)
- makeSpriteData (_data, _calcFrame)
- getQueryParamVal (_name)
- loadLocalStorage ()
- getScoreDetailData (_scoreId)
- storeBaseData (_scoreId, _scoreObj, _keyCtrlPtn)
- **calcLevel** (_scoreObj)
- drawDefaultBackImage (_key)
- **checkImage** (_str)
- getSpriteJumpFrame (_frames)
- drawSpriteData (_frame, _spriteName, _depthName)
- drawMainSpriteData (_frame, _depthName)
- **makeColorGradation** (_colorStr, _options)
- drawTitleResultMotion (_spriteName)

### タイトル画面
- **dosConvert** (_dos)
- getMusicNameSimple (_musicName)
- getMusicNameMultiLine (_musicName)
- **headerConvert** (_dosObj)
  - setColorList (_data, _colorInit, _colorInitLength, options)
  - getFilePath (_fileName, _directory)
- transTimerToFrame (_str)
- getGaugeSetting (_dosObj, _name, _headerObj)
- **keysConvert** (_dosObj)
  - newKeySingleParam (_key, _name, _type)

### 設定画面
- **setSpriteList** (_settingList)
- createOptionWindow (_sprite)
  - resetDifWindow ()
  - makeDifList (_difList, _difCover, _targetKey)
  - createScoreDetail (_name, _graphUseFlg)
  - setScoreDetail ()
  - drawSpeedGraph ()
  - drawDensityGraph ()
  - makeScoreDatailLabel (_name, _label, _value, _pos, _labelname)
  - drawBaseLine (_context, _resolution)
  - drawLine (_context, _y, _lineType, _fixed)
  - makeDifInfo (_scoreId)
  - setReverse ()
  - setGauge (_scrollNum)
  - gaugeChange (_gaugeNum)
  - gaugeFormat (_mode, _border, _rcv, _dmg, _init, _lifeValFlg)
  - **setDifficulty** (_initFlg)
- **createGeneralSetting** (_obj, _settingName, _options)
- createLblSetting (_settingName, _adjY, _settingLabel)
- setSetting (_scrollNum, _settingName, _unitName)
- makeDisabledLabel (_id, _heightPos, _defaultStr)
- **getKeyCtrl** (_localStorage, _extraKeyName)
- makeSettingLblCssButton (_id, _name, _heightPos, _func)
- makeDifLblCssButton (_id, _name, _heightPos, _func)
- makeMiniCssButton (_id, _directionFlg, _heightPos, _func)

### 設定画面（Display）
- createSettingsDisplayWindow (_sprite)
  - makeDisplayButton (_name, _heightPos, _widthPos)
    - makeDisabledDisplayLabel (_id, _heightPos, _widthPos, _defaultStr, _flg)
- interlockingButton (_headerObj, _name, _current, _next, _buttonFlg)

