**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-e0004-animationData) | Japanese** 

[↑ 譜面エフェクト仕様に戻る](./dos_effect)

| [< 背景・マスクモーション](./dos-e0004-animationData) | **スキン変更** | [矢印・フリーズアローモーション >](./dos-e0005-motionData) |

## スキン変更 (style_data)
### 概要
- 画面内のスキンに関する部分の色やスタイルを変更します。

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/21473686-748a-4455-a1ce-2305eefdfb36" width="50%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/5fc00333-bfd3-4b3e-8e82-0c54d0b9b757" width="50%">

### 使い方／記述仕様
- 3つで1セット。改行区切りです。

#### 1. 通常
```
|style_data=
0,--background,-45deg:#993399:#000000:#993333
|
|styletitle_data=
100,--title-star,#9999ff
300,--background,#999999
500,--title-star,#ff9999
|
|styleresult_data=
0,--background,135deg:#339933:#000000:#999933
|
|stylefailedS_data=
0,--background,45deg:#339999:#000000:#999933
|
```

|番号|論理名|設定例|内容|
|----|----|----|----|
|1|Frame|200|変更するタイミングのフレーム数を指定します。|
|2|CSS-CustomProperty|--background|CSSのカスタムプロパティ名を指定します。|
|3|Style|-45deg:#993399:#000000:#993333|適用するスタイルを指定します。<br>グラデーション指定も使えます。|

#### 2. コメント文
```
|styletitle_data=
0,＜コメントを入力＞
|
```
|番号|論理名|設定例|内容|
|----|----|----|----|
|1|Frame|200|フレーム数指定。指定は任意です。|
|2|Comment|＜演出開始＞|コメント文を自由に入力できます。|

#### 3. 他設定の流用 (タイトル以外)
```
|styleCross_data=styleRev_data|
```

|番号|論理名|設定例|内容|
|----|----|----|----|
|1|Data Name|styleRev_data|コピー元のスキン変更のデータ名を指定します。|

### データ名の種類
- [背景・マスクモーション](./dos-e0004-animationData)と同じような指定が可能です。
- タイトル・メイン・リザルトで設定が分かれています。言語別も可能です。

#### 通常用

|画面|スキン変更<br>(言語未指定)|スキン変更<br>(日本語)|スキン変更<br>(英語)|
|----|----|----|----|
|タイトル|styletitle_data|styletitle**Ja**_data|styletitle**En**_data|
|メイン(通常)|style_data, <br>style2_data, <br>...|style**Ja**_data, <br>style**Ja**2_data, <br>...|style**En**_data, <br>style**En**2_data, <br>...|
|メイン(リバース)|styleRev_data, <br>styleRev2_data, <br>...|styleRev**Ja**_data, <br>styleRev**Ja**2_data, <br>...|styleRev**En**_data, <br>styleRev**En**2_data, <br>...|
|メイン(Cross, Split 他)|styleAlt_data, <br>styleAlt2_data, <br>...<br>styleCross_data, <br>styleFlat_data, <br>...|styleAlt**Ja**_data, <br>styleAlt**Ja**2_data, <br>...<br>styleCross**Ja**_data, <br>styleFlat**Ja**_data, <br>...|styleAlt**En**_data, <br>styleAlt**En**2_data, <br>...<br>styleCross**En**_data, <br>styleFlat**En**_data, <br>...|
|リザルト(クリア時)|styleresult_data<br>styleresult2_data<br>...|styleresult**Ja**_data<br>styleresult**Ja**2_data<br>...|styleresult**En**_data<br>styleresult**En**2_data<br>...|
|リザルト(途中終了時)|stylefailedS_data<br>stylefailedS2_data<br>...|stylefailedS**Ja**_data<br>stylefailedS**Ja**2_data<br>...|stylefailedS**En**_data<br>stylefailedS**En**2_data<br>...|
|リザルト(ノルマ失敗時)|stylefailedB_data<br>stylefailedB2_data<br>...|stylefailedB**Ja**_data<br>stylefailedB**Ja**2_data<br>...|stylefailedB**En**_data<br>stylefailedB**En**2_data<br>...|

#### 別キーモード用（未設定時は通常用を適用）

|画面|スキン変更<br>(言語未指定)|スキン変更<br>(日本語)|スキン変更<br>(英語)|
|----|----|----|----|
|メイン(通常)|style**A**_data, <br>style**A**2_data, <br>...|style**A**Ja_data, <br>style**A**Ja2_data, <br>...|style**A**En_data, <br>style**A**En2_data, <br>...|
|メイン(リバース)|styleRev**A**_data, <br>styleRev**A**2_data, <br>...|styleRev**A**Ja_data, <br>styleRev**A**Ja2_data, <br>...|styleRev**A**En_data, <br>styleRev**A**En2_data, <br>...|
|メイン(Cross, Split 他)|styleAlt**A**_data, <br>styleAlt**A**2_data, <br>...<br>styleCross**A**_data, <br>styleFlat**A**_data, <br>...|styleAlt**A**Ja_data, <br>styleAlt**A**Ja2_data, <br>...<br>styleCross**A**Ja_data, <br>styleFlat**A**Ja_data, <br>...|styleAlt**A**En_data, <br>styleAlt**A**En2_data, <br>...<br>styleCross**A**En_data, <br>styleFlat**A**En_data, <br>...|

- タイトル以外のモーションについては指定が無い場合、  
例えば 2譜面目のリザルト(ノルマ失敗時) については以下の順で適用されます。

|適用順|適用モーション|意味|
|----|----|----|
|1|stylefailedBJa2_data<br>stylefailedBEn2_data|リザルト(ノルマ失敗時)の２譜面目 ※言語指定あり|
|2|stylefailedBJa_data<br>stylefailedBEn_data|リザルト(ノルマ失敗時)の１譜面目 ※言語指定あり|
|3|stylefailedB2_data|リザルト(ノルマ失敗時)の２譜面目|
|4|stylefailedB_data|リザルト(ノルマ失敗時)の１譜面目|
|5|styleresultJa2_data<br>styleresultEn2_data|リザルト(クリア時)の２譜面目 ※言語指定あり|
|6|styleresultJa_data<br>styleresultEn_data|リザルト(クリア時)の１譜面目 ※言語指定あり|
|7|styleresult2_data|リザルト(クリア時)の２譜面目|
|8|styleresult_data|リザルト(クリア時)の１譜面目|

### 関連項目
- [グラデーション仕様](./dos-c0001-gradation)

### 更新履歴

|Version|変更内容|
|----|----|
|[v33.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.0.0)|・初回実装|

| [< 背景・マスクモーション](./dos-e0004-animationData) | **スキン変更** | [矢印・フリーズアローモーション >](./dos-e0005-motionData) |
