# ローカルでのプレイ方法
- Chrome 79より、ローカル上での画像読込に制限が入り、  
既定の状態ではプレイできなくなりました。

最初に以下A, Bどちらかの設定が必要です。

## A. ローカルサーバーを立てる
- 最終的にはこの方法になると思います。  
方法は追って掲載予定。


参考
https://qiita.com/massie_g/items/2913066e596dae197539

## B. Chromeの設定変更により回避する
### 1. Chrome の設定変更

Chromeの「設定」を開きます。  
詳細設定 > システム より、「Google Chrome を閉じた際にバックグラウンド アプリの処理を続行する
」の**チェックを外します。**  
※下記は Chrome 79の場合であり、後継バージョンの場合は表示が異なる場合があります。



![92local](https://cw7.sakura.ne.jp/danoni/wiki/92local_.png)

### 2. Chromeの終了

Chromeの画面を全て閉じます。

### 3. Chromeに起動オプションをつけたショートカットを作成

既存のChromeのショートカットをコピーします。  
![93local](https://cw7.sakura.ne.jp/danoni/wiki/93local.png)

コピーしたショートカットを右クリック -> プロパティ を選びます。  
「リンク先」の最後に、「 --allow-file-access-from-files」を追加します。  
![94local](https://cw7.sakura.ne.jp/danoni/wiki/94local.png)

「詳細設定」ボタンを押し、「管理者として実行」にチェックを入れて「OK」を押します。
![95local](https://cw7.sakura.ne.jp/danoni/wiki/95local.png)

作成したショートカットよりChromeを起動して、その中でダンおに用のHTMLファイルを開けば、  
ローカルでもプレイが可能になります。  
※この状態の場合、ドラッグ＆ドロップが利かないため、  
　面倒かもしれませんがフォルダーをコピーしてURLエリアへ貼り付けてください。

例）C:/danoni/sample/danoni1.html
