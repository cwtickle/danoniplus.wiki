**[English](https://github.com/cwtickle/danoniplus-docs/wiki/dos-h0104-difColor) | Japanese** 

[Home](./) &gt; [譜面ヘッダー仕様](./dos_header) &gt; [楽曲・譜面情報](./dos_header#-楽曲譜面情報)

| [<- scoreIdOrder](./dos-h0108-scoreIdOrder) | **difColor** | [difCustomLink ->](./dos-h0105-difCustomLink) |

## difColor
- 選曲画面で使用する難易度別の色の設定

### 使い方
```
|difColor=5/,10/#9999ff,15/#ff9999,20/#ffff00,25/#cc99ff|
```
### 説明
選曲画面で使用する難易度別の色を設定できます。  
カンマ区切りで1セットになっており、境界難易度/カラーコードの組で指定します。  
カラーコードを省略した場合は、背景に応じた色が自動適用されます（デフォルト値）。  

境界値は、「未満」を表します。  
上記の例では、難易度5未満であればデフォルト、難易度10未満であれば「#9999ff」、難易度15未満であれば「#ff9999」となります。

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/66cf48e4-b0f7-4f0e-8540-dfe5690ee3e1" />

### 補足
- ここで設定した内容は内部的には`g_headerObj.difColorList`に格納され、下記の形式で保存されます。
- カスタムJSにてこのデータを利用して他の画面への色付けが可能です。
```javascript
g_headerObj.difColorList = [
    {threshold: 5, color: ``},
    {threshold: 10, color: `#9999ff`},
    {threshold: 15, color: `#ff9999`},
    {threshold: 20, color: `#ffff00`},
    {threshold: 25, color: `#cc99ff`},
    {threshold: Infinity, color: ``},
];
```

### 関連項目
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) 譜面情報 

### 更新履歴

|Version|変更内容|
|----|----|
|[v46.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.6.0)|・初回実装|

| [<- scoreIdOrder](./dos-h0108-scoreIdOrder) | **difColor** | [difCustomLink ->](./dos-h0105-difCustomLink) |