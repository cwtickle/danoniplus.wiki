[<- Menu Title (English)](Sidebar-En)
# Charts Header Specification 
- Please see [Migration overview for ParaFla! Users](forParaFlaUser-En) for notes.  
- Required items are marked with (*) and shared items with ParaFla source are marked with (★).  

## 🎶 Music &amp; chart information
- [musicTitle](dos-h0001-musicTitle) (*, ★) [:pencil:](dos-h0001-musicTitle/_edit) Music and Artist Information
- [difData](dos-h0002-difData) (*, ★) [:pencil:](dos-h0002-difData/_edit) Chart Information 
- [musicUrl](dos-h0011-musicUrl) (*) [:pencil:](dos-h0011-musicUrl/_edit) Music file name
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) Associating music files with charts
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) Music file directory location
- [dummyId](dos-h0042-dummyId) [:pencil:](dos-h0042-dummyId/_edit) Dummy chart specification

## ⏳ Play time control &amp; music position adjustment
- [startFrame](dos-h0005-startFrame) (★) [:pencil:](dos-h0005-startFrame/_edit) start frame number
- [blankFrame](dos-h0006-blankFrame) [:pencil:](dos-h0006-blankFrame/_edit) The number of blank frames before the music starts
- [endFrame](dos-h0007-endFrame) [:pencil:](dos-h0007-endFrame/_edit) End frame number
- [fadeFrame](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) Fade out start frame number
- [adjustment](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) Initial adjustment of chart position
- [playbackRate](dos-h0010-playbackRate) [:pencil:](dos-h0010-playbackRate/_edit) Music playback speed (mainly for test play)

## 🛠 Initial settings
- [minSpeed](dos-h0015-minSpeed) [:pencil:](dos-h0015-minSpeed/_edit) Minimum speed of sequences that can be set
- [maxSpeed](dos-h0016-maxSpeed) [:pencil:](dos-h0016-maxSpeed/_edit) Maximum speed of sequences that can be set
- [settingUse](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) Use of setting items
- [transKeyUse](dos-h0024-transKeyUse) [:pencil:](dos-h0024-transKeyUse/_edit) Use of different key mode
- [customFont](dos-h0020-customFont) [:pencil:](dos-h0020-customFont/_edit) General screen font
- [colorDataType](dos-h0046-colorDataType) [:pencil:](dos-h0046-colorDataType/_edit) Past compatible settings for color change of sequences
- [colorCdPaddingUse](dos-h0047-colorCdPaddingUse) [:pencil:](dos-h0047-colorCdPaddingUse/_edit) Zero padding setting for initial sequences color

## ⏯ Initial settings during play
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [setColor](dos-h0003-setColor) (*, ★) [:pencil:](dos-h0003-setColor/_edit) Arrow (sequences) color
- [frzColor](dos-h0004-frzColor) (*, ★) [:pencil:](dos-h0004-frzColor/_edit) Freeze arrow (sequences) color
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) Settings for filling the inside of the arrow of sequences and it's color
- [maxLifeVal](dos-h0045-maxLifeVal) [:pencil:](dos-h0045-maxLifeVal/_edit) The number of life limit
- [gaugeX](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) Gauge setting details
- [frzStartjdgUse](dos-h0037-frzStartjdgUse) [:pencil:](dos-h0037-frzStartjdgUse/_edit) Whether to make judgements at the start of the freeze arrow
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) Number of frames allowed at freeze arrow hit
- [finishView](dos-h0023-finishView) [:pencil:](dos-h0023-finishView/_edit) Full combo production
- [keyRetry](dos-h0039-keyRetry) [:pencil:](dos-h0039-keyRetry/_edit) Key code of shortcut key to retry
- [keyTitleBack](dos-h0040-keyTitleBack) [:pencil:](dos-h0040-keyTitleBack/_edit) Key code of shortcut key for title back

## ⚓️ Initial settings of title &amp; result screen
- [masktitleButton](dos-h0043-masktitleButton) [:pencil:](dos-h0043-masktitleButton/_edit) Enable or disable setting of buttons on title screen
- [maskresultButton](dos-h0044-maskresultButton) [:pencil:](dos-h0044-maskresultButton/_edit) Valid or invalid setting of buttons on the result screen
- [resultMotionSet](dos-h0048-resultMotionSet) [:pencil:](dos-h0048-resultMotionSet/_edit) Result effect ON / OFF setting

## 🏙 Import custom data
- [customjs](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify customjs file
- [preloadImages](dos-h0021-preloadImages) [:pencil:](dos-h0021-preloadImages/_edit) Preload settings for image files

## 🍂 Use of default design
- [customTitleUse](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) Music title character of title
- [customTitleArrowUse](dos-h0026-customTitleArrowUse) [:pencil:](dos-h0026-customTitleArrowUse/_edit) Title background arrow
- [customBackUse](dos-h0027-customBackUse) [:pencil:](dos-h0027-customBackUse/_edit) Background (except play screen)
- [customBackMainUse](dos-h0028-customBackMainUse) [:pencil:](dos-h0028-customBackMainUse/_edit) Background (play screen)
- [customReadyUse](dos-h0029-customReadyUse) [:pencil:](dos-h0029-customReadyUse/_edit) Production at the start of play

## 🌟 Title text effect (default design) 
- [titlesize](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Font size
- [titlefont](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font name
- [titlegrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Text gradation
- [titlepos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) X, Y coordinate position
- [titlelineheight](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing for multiple lines

## 📋 Credit related
- [tuning](dos-h0017-tuning) (★) [:pencil:](dos-h0017-tuning/_edit) Producer credit
- [hashTag](dos-h0018-hashTag) [:pencil:](dos-h0018-hashTag/_edit) Hashtag
- [releaseDate](dos-h0036-releaseDate) [:pencil:](dos-h0036-releaseDate/_edit) Work release date
