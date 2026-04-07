**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0105-difCustomLink) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](./dos_header) &gt; [楽曲・譜面情報](./dos_header#-楽曲譜面情報)

| [<- difColor](./dos-h0104-difColor) | **difCustomLink** || [startFrame ->](dos-h0005-startFrame) |

## difCustomLink
- 選曲画面の譜面からリンクできるURLの設定

### 使い方
```
|difCustomLink=
4,https://xxxx.ne.jp/danonitest/x003_musicSelectTest.html?scoreId=4
5,https://xxxx.ne.jp/danonitest/x003_musicSelectTest.html?scoreId=5
|
```
### 説明
選曲画面の譜面からリンクできるURLを設定できます。  
譜面番号（scoreId）とURLの組で、改行して使用します。  
すべての譜面について指定する必要はなく、飛び番での指定が可能です。

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/66cf48e4-b0f7-4f0e-8540-dfe5690ee3e1" />

### 関連項目
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) 譜面情報 

### 更新履歴

|Version|変更内容|
|----|----|
|[v46.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.6.0)|・初回実装|

| [<- difColor](./dos-h0104-difColor) | **difCustomLink** || [startFrame ->](dos-h0005-startFrame) |
