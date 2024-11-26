

# 基準ディレクトリ仕様
- 基準となるディレクトリ（フォルダ）は設定により異なります。主なものを以下にまとめました。
- なお、カレントディレクトリ指定`(..)`を入れれば、基本的に作品htmlのあるディレクトリに統一されます。  
※背景/マスクモーションで、`syncBackPath=false (デフォルト)`のときは使用できません。

|譜面ヘッダー/エフェクト名|基準ディレクトリ|
|----|----|
|customJs|(danoni_main.jsのあるディレクトリ)../js/|
|customCss|(danoni_main.jsのあるディレクトリ)../css/|
|skinType|(danoni_main.jsのあるディレクトリ)../skin/|
|settingType|(danoni_main.jsのあるディレクトリ)../js/|
|背景/マスクモーション|syncBachPath=false -> 作品htmlのあるディレクトリ<br>syncBachPath=true -> (danoni_main.jsのあるディレクトリ)../js/|

## 関連項目
- [**customJs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) カスタムjsファイルの指定
- [customCss](dos-h0086-customcss) [:pencil:](dos-h0086-customcss/_edit) カスタムcssファイルの指定
- [**settingType**](dos-h0056-settingType) [:pencil:](dos-h0056-settingType/_edit) 共通設定名
- [**skinType**](dos-h0054-skinType) [:pencil:](dos-h0054-skinType/_edit) スキン設定
- [背景・マスクモーション (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

## 更新履歴
