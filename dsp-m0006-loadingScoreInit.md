[← オブジェクトリファレンスに戻る](ObjectReferenceIndex)  

# プレイ開始前設定
### 概要
- 楽曲データの読込、譜面データの分解などプレイ開始前の設定を行う。
- プレイ開始前に必ず実行される。

### 処理の流れ
1. 楽曲データのファイル名・ディレクトリ名を取得、Now Loading表示を行う ( **loadMusic** 関数 )
2. 楽曲の読込処理を行う ( **setAudio**, **initWebAudioAPI** 関数 )  
※**initWebAudioAPI**はhtmlファイル直接起動時は使用しない。詳細は[オーディオ仕様](Audio)を参照。
3. iOSのみ、楽曲読込終了後に「PLAY!」ボタンを表示し押した後に処理を再開させる ( **readyToStart** 関数 )
4. 譜面データの分解、速度変化・色変化などのデータ分解、ライフ設定などを行う ( **loadScoreInit** 関数 )
5. Firefoxのみ、画像ファイルが全て読込済みであることを確認してからプレイを開始 ( **loadScoreInit** 関数 )

以上の処理が完了後、プレイ画面描画を行う ( Maininit 関数 )

### フローチャート
- 点線はローカル時もしくはエラー時の遷移を表す。
```mermaid
flowchart TD
    loadMusic-->setAudio
    setAudio-->readyToStart-->initWebAudioAPIfromBase64-->musicAfterLoaded
    setAudio.->musicAfterLoaded
    musicAfterLoaded-->loadingScoreInit
    readyToStart-->loadMp3
    loadMp3-->initWebAudioAPIfromURL-->musicAfterLoaded
    loadMp3.->musicAfterLoaded
    loadingScoreInit-->mainInit

subgraph loadingScoreInit
    Q([start])-->|譜面ファイル読込| loadChartFile-->|譜面データ分割| scoreConvert-->|最終フレーム数取得| getLastFrame-->|最初の矢印データがあるフレーム数を取得| getFirstArrowFrame-->|"開始フレーム数の取得(フェードイン加味)"| getStartFrame-->|フレームごとの速度を取得| setSpeedOnFrame-->|Motionオプション適用時の矢印別の速度を取得| setMotionOnFrame-->|"最初のフレームで出現する矢印が、ステップゾーンに到達するまでのフレーム数を取得"|getFirstArrivalFrame
    getFirstArrivalFrame-->|"キーパターン(デフォルト)に対応する矢印番号を格納"| convertReplaceNums
    convertReplaceNums-->A{先頭フレームが基点位置より前}
    A-->|Yes| B[scoreConvert]-->C[setSpeedOnFrame]-->D[getFirstArrivalFrame]-->E[シャッフル/アシスト設定]
    A-->|No| E
    E-->|"ライフ回復・ダメージ量の算出"| calcLifeVals-->|"矢印・フリーズアローデータの格納"| pushArrows
    pushArrows-->|メインに入る前の最終初期化処理| getArrowSettings-->R([end])
end
```