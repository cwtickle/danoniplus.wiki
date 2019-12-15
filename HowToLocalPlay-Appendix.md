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