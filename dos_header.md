# 譜面ヘッダー仕様
ParaFla版をベースとしているため、ほとんどの項目はそのまま使えます。  
また区切り文字として"|"を使用していますが、"&"も一応使えます。  
注意点は[ParaFlaユーザ向け使い方](https://github.com/cwtickle/danoniplus/wiki/forParaFlaUser)もご覧ください。  

必須項目には(*)がついています。  

## 楽曲・譜面情報
- [musicTitle](dos-h0001-musicTitle) (*)
- [difData](dos-h0002-difData) (*)
- [musicUrl](dos-h0011-musicUrl) (*)
- [musicNo](dos-h0012-musicNo)
- [musicFolder](dos-h0013-musicFolder)

## プレイ時間制御・譜面位置調整
- [startFrame](dos-h0005-startFrame)
- [blankFrame](dos-h0006-blankFrame)
- [endFrame](dos-h0007-endFrame)
- [fadeFrame](dos-h0008-fadeFrame)
- [adjustment](dos-h0009-adjustment)
- [playbackRate](dos-h0010-playbackRate)

## 設定時の初期設定
- [settingUse](dos-h0035-settingUse)
- [transKeyUse](dos-h0024-transKeyUse)
- [customFont](dos-h0020-customFont)

## プレイ時の初期設定
- [minSpeed](dos-h0015-minSpeed)
- [maxSpeed](dos-h0016-maxSpeed)
- [stepY](dos-h0014-speedY)
- [setColor](dos-h0003-setColor) (*)
- [frzColor](dos-h0004-frzColor) (*)
- [gaugeX](dos-h0022-gaugeX)
- [finishView](dos-h0023-finishView)

## カスタムデータの取込
- [customjs](dos-h0019-customjs)
- [preloadImages](dos-h0021-preloadImages)

## デフォルトデザインの利用有無
- [customTitleUse](dos-h0025-customTitleUse)
- [customTitleArrowUse](dos-h0026-customTitleArrowUse)
- [customBackUse](dos-h0027-customBackUse)
- [customBackMainUse](dos-h0028-customBackMainUse)
- [customReadyUse](dos-h0029-customReadyUse)

## タイトル曲名文字(デフォルトデザイン)のエフェクト
- [titlesize](dos-h0030-titlesize)
- [titlefont](dos-h0031-titlefont)
- [titlegrd](dos-h0032-titlegrd)
- [titlepos](dos-h0033-titlepos)
- [titlelineheight](dos-h0034-titlelineheight)

## クレジット関連
- [tuning](dos-h0017-tuning)
- [hashTag](dos-h0018-hashTag)
- [releaseDate](dos-h0036-releaseDate)
