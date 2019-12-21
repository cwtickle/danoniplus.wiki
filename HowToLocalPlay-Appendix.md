# ローカルでのプレイ方法(補足)
## 1. Xampp(Apache)のDocumentRootを変えずに設定する方法 (Windows)
- シンボリックリンクを使用します。  
ダンおにフォルダーが`C:\danoniplus`の場合、コマンドプロンプト もしくは PowerShell(管理者)にて下記のように指定します。
```Batchfile
mklink /D C:\danoniplus C:\xampp\apache\htdocs\danoniplus
```
※ C:\xampp\apache\htdocs にドキュメントルートがあることが前提です。(Xamppの既定値)

これにより、httpd.confを変更しなくても `http://localhost/danoniplus/`にアクセスすればダンおに用フォルダーへアクセスできます。

参考：
https://dev.classmethod.jp/etc/make_windows_symbolic_link/

## 2. フォルダーに全角（漢字・カタカナ・ひらがな等）が含まれている場合
- 直接フォルダー名を手打ちするとアクセスに失敗する可能性があります。
いずれかを試してみてください。

1. フォルダー名、ファイル名を全て半角英数字（ハイフン、アンダースコアは可）に置き換える（推奨）。
    - 実際にサーバーにアップロードするときは半角英数字にすることが多いため、名称を揃えることができるメリットがあります。
2. フォルダー名やファイル名を手打ちせず、Apacheを起動した状態で一旦`http://localhost`へアクセスする。
    - この場合、ダンおにフォルダーの一覧が下記のように表示されます。  
![82-1xampp](./wiki/82-1xampp.png)  
フォルダーから対象のファイルへたどって、プレイできることを確認してください。  