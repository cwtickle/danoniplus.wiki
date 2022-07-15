# 作品データのWeb公開方法
- Dancing☆Onigiri (CW Edition) で制作したダンおに作品は  
ネットワークに繋がなくても遊ぶことが可能です。  
ただし、他の人に遊んでもらう場合はファイルをWebに公開する必要があります。

<img src="./wiki/upload1.png" width="25%">

- 楽曲を公開する場合は事前に楽曲公開元のガイドラインに沿っているかを確認します。  
ガイドラインが無い場合は、個別に利用許可依頼を送って公開して問題が無いかを確認します。  
(通常、非商用の利用でゲームのBGMとして利用するケースに当たります)

## 準備するもの
### レンタルサーバー
- 無料で利用できるものをいくつか列挙します。この限りではありません。
1. [**Dancing Onigiri.net**](https://dan-oni.net/) [無料レンタルサーバー]
    - 提供元：霜村ペペさん  
＜容量：個別相談 / 利用料：無料 / CGI：利用不可 / PHP：利用不可＞
    - その名の通り、作品ページ限定で利用できるサーバーです。  
Amazon AWSを利用したサーバーのため動作は安定しています。  
あくまで個人スペースの貸し出しのため、融通は利きますが節度は守りましょう。  
1. [**StarServer Free**](https://www.star.ne.jp/free/) [無料レンタルサーバー(PHP・MySQLサーバー)]
    - 提供元：ネットオウル株式会社  
＜容量：2～4GB / 利用料：無料 / CGI：利用不可 / PHP：利用可(条件あり)＞
    - 広告表示が基本無し、PHPも条件付きで利用できるサーバーです。  
初期容量が最低2GBで、PHPを利用しない場合は4GBに増やすことも可能です。  
サイトへのアクセスについても比較的安定している印象です。  
※**3か月ごとに延長申請**が必要です。延長しない場合、サイトが一時停止されます（再開は可能）。  
1. [**XFREE**](https://www.xfree.ne.jp/) [無料レンタルサーバー(PHP・MySQLサーバー)]
    - 提供元：エックスサーバー株式会社  
＜容量：1GB / 利用料：無料 / CGI：利用不可 / PHP：利用可＞  
    - 多くの容量とPHPを必要とする場合におススメのサーバーです。  
有償のレンタルサーバ「XSERVER」を扱っているところが提供しており、安定しています。  
パソコンからのアクセスの場合、広告が出ないことも良い点です。  
※**3か月ごとに延長申請**が必要です。延長しない場合、サイトが一時停止されます（再開は可能）。  

#### レンタルサーバの申し込み方法など
- 以下の外部リンクを参照ください。  
  - [無料で使える！Star Server Free の魅力と使い方（登録編）](https://enisys-llc.com/engsprt/tips/star-server-free/)
  - [XFREE（エックスフリー）HTML無料レンタルサーバーの使い方](https://pckatada.jp/xfree-html%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9/)

### ファイル転送ソフト
- 利用頻度がありそうなものを掲載しています。これもいずれかがあれば大丈夫です。
1. [WinSCP](https://forest.watch.impress.co.jp/library/software/winscp/) ※窓の杜へリンク
2. [FFFTP](https://forest.watch.impress.co.jp/library/software/ffftp/) ※窓の杜へリンク

### ダンおにフォルダ一式
- [danoniplus]フォルダ配下のものが対象です。  
初回はフォルダ配下全てのファイルを基本的にサーバに上げる必要がありますが、  
2回目以降は「ページファイル(html)」と「楽曲ファイル(mp3, wav, ogg)」  
（、ファイルを分けている場合は譜面ファイル（txt））で大丈夫です。

## 公開手順
- ここではファイル転送ソフトに「WinSCP」を使った場合の手順を示します。  
「FFFTP」などの場合も基本的には同じです。

### 0. WinSCPのインストール（初回のみ）
- インストーラが起動したら、  
[許諾] -> [標準的なインストール] -> [コマンダー] -> [インストール]の順に選択します。  
特別な設定は行いません。画像は下記などのページをご覧ください（外部サイト）。
https://techacademy.jp/magazine/2567

### 1. WinSCPの設定（初回のみ）
- レンタルサーバーのサイトより、事前に「FTPホスト名」「FTPユーザ名」「FTPパスワード」を確認して、  
WinSCPの設定に追加します（他のファイル転送ソフトでも同じです）。
<img src="./wiki/upload2.png" width="70%">

### 2. WinSCPからサーバーへログイン
<img src="./wiki/upload3.png" width="70%">

### 3. ファイルアップロード
- 左側がパソコン、右側がサーバー側を表します。  
基本的には左側にあるファイル・フォルダーを、  
右側へドラッグ＆ドロップ（マウスで選択したまま移動し、移動先で離す）すればWebへ反映されます。
- フォルダの移動はエクスプローラーの使い方とほぼ同じです。

<img src="./wiki/upload4.png" width="90%">

- Dancing☆Onigiri (CW Edition) の場合、  
フォルダー階層が下記のようにパソコン上と同じ状態になっている必要があります。

<img src="./wiki/upload5.png" width="80%">

### 4. サーバー上に作品が反映されたことを確認
- 最後にサイトにアクセスして、作品が表示できるかを確認します。

<img src="./wiki/upload6.png" width="80%">

## 補足. バージョンアップの場合
- [本体のバージョンアップ方法](HowToUpdate) の手順で更新します。
- ローカルで動作するにもかかわらず、サーバーにアップロードすると動作しない（画面が真っ黒になる）ことがあります。  
この場合、キャッシュが残っていることが多いです。スーパーリロード(Ctrl+F5)を試してください。

## 補足. WebページのみWordPressを使う場合
- WordPress上のページに公開したい場合は、適用中のテーマにjsファイルの読み込み処理を追加します。
- 適用中のテーマに設定を追加するため、テーマを変更した場合は再設定が必要です。
- 上記の 3.ファイルアップロード の作品ページ以外はアップロードが終わっている前提です。

### 1. 全体の設定（初回のみ、テーマ変更時は再設定が必要）
- WordPressにログインし、「外観」→「テーマファイルエディター」を選択します。
<img src="https://user-images.githubusercontent.com/44026291/179139626-ff21d22e-cd6e-4925-afd9-55edfd1a9bbe.png" width="90%">


- テーマのための関数 (functions.php) を選択します。
<img src="https://user-images.githubusercontent.com/44026291/179140310-3bb7586a-14eb-43ca-87f0-e6fa183b83dd.png" width="90%">


- 以下のように danoni_main.js を読み込む文を追加して、「ファイルの更新」を押します（xxxの場所は自身のサイトを指定）。
```php
wp_enqueue_script('Main-Script','https://xxxx/danoni/js/danoni_main.js');
```
<img src="https://user-images.githubusercontent.com/44026291/179141381-eb9eefe9-0d14-4aaa-b8fc-64d9a86aabcf.png" width="90%">

### 2. 個別ページ作成
- 投稿 -> 新規追加からページを作成します。
<img src="https://user-images.githubusercontent.com/44026291/179142352-e2c8ed1a-103f-4080-a326-b19b784e6f68.png" width="90%">

- 「+」ボタンを押して、「カスタムHTML」を選択してください。
<img src="https://user-images.githubusercontent.com/44026291/179142870-0f543926-1d85-426a-bc5b-bd06f99a023e.png" width="50%">

- 編集画面上に下記をコピー＆ペーストします。
```html
<!--more-->

<figure class="wp-block-table"><table><tbody><tr><td>

<!--作品挿入箇所-->

</td></tr></tbody></table></figure>
```

- 譜面本体を、`<!--作品挿入箇所-->`の部分に貼り付けます。
<img src="https://user-images.githubusercontent.com/44026291/179143608-c6dcab5a-778f-44bc-9fe7-5a6dac419834.png" width="80%">

- プレビューもしくは公開するとページが表示されます。
<img src="https://user-images.githubusercontent.com/44026291/179143879-688a9dd0-cac7-4bee-9736-fe4bb3ed48d0.png" width="80%">
