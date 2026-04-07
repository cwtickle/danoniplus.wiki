**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0101-packageName) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](dos_header) &gt; [クレジット関連、共通設定](dos_header#-クレジット関連共通設定)

| [<- difData](./dos-h0002-difData) | **packageName** | [dosNo ->](./dos-h0098-dosNo) |

## packageName
- 選曲モード及びパッケージ名の設定

### 使い方
```
|packageName=パッケージ名|
|packageName=パッケージ名,ON|   // 選曲モード中の音源再生を有効にする（ver46.6.0以降）
```
### 説明
作品を単一の作品ではなく、複数の楽曲からなるパッケージ（選曲）として利用する場合にその名前を設定します。
この項目を設定すると、自動的に作品が選曲モードとして扱われます。  
また、ver46.6.0からは選曲モード中のデフォルトで音源再生が行われないため、有効にしたい場合は末尾に「,ON」を入れる必要があります。

#### 選曲モード概要
- 下記のようなスプラッシュ画面が表示された後、右の選曲モードに変わります。
- 上下キーで選曲し、Enterで選択した楽曲の設定画面へ移行します。（ボタンでの操作も可能）

<img src="https://github.com/user-attachments/assets/e7dc8f34-242e-476b-9226-4f9f7885a500" width="50%"><img src="https://github.com/user-attachments/assets/ae6a7c44-e36e-4da6-a6cb-5fc98d10b655" width="50%">

- scoreIdがURLクエリに指定された場合のみ、選曲単品モードとなり通常と同様の画面が表示されます。
元に戻したい場合は、メッセージにあるリンクをクリックすれば、元の選曲画面へ戻る仕様です。

<img src="https://github.com/user-attachments/assets/07721ae2-d45a-4c53-ae1a-552d9383b60b" width="50%">

### 関連項目
- [**musicTitle**](./dos-h0001-musicTitle) [:pencil:](./dos-h0001-musicTitle/_edit) 楽曲／楽曲クレジット
- [**difData**](./dos-h0002-difData) [:pencil:](./dos-h0002-difData/_edit) 譜面情報 
- [dosNo](./dos-h0098-dosNo) [:pencil:](./dos-h0098-dosNo/_edit) 譜面に割り当てる譜面ファイル番号及び譜面番号の設定
- [**musicUrl**](./dos-h0011-musicUrl) [:pencil:](./dos-h0011-musicUrl/_edit) 楽曲ファイル名
- [musicNo](./dos-h0012-musicNo) [:pencil:](./dos-h0012-musicNo/_edit) 楽曲ファイルと譜面の対応付け

### 更新履歴

|Version|変更内容|
|----|----|
|[v46.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.6.0)|・BGM有効化機能を実装|
|[v41.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.0.0)|・初回実装|

| [<- difData](./dos-h0002-difData) | **packageName** | [dosNo ->](./dos-h0098-dosNo) |