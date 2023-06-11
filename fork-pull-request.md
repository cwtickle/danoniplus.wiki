# Gitクライアントを使ったFork, Pull Requestの方法
- ここではGitクライアント「[fork](https://git-fork.com/)」を使った場合の例です。

## 1. Forkを作成
- GitHubの「cwtickle/danoniplus」のページに移動し、「fork」ボタンを押します。  
※これを書いた人がリポジトリのオーナーのため、この例ではボタンが押せませんが実際は押せます。  

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/e5069b36-6f02-46cf-acb5-e304c040663b" width="80%">

## 2. Forkされたリポジトリが作成されたことを確認
- このような画面になればFork作成完了です。（下記はgoeさんのリポジトリの例）

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/9261ff25-b540-4dbc-9ba1-8e923befb383" width="80%">

## 3. GitクライアントよりForkのCloneを作成
- GitクライアントのForkを使う場合は、「File」->「Clone」からクローン（リモートのファイルをローカルへコピー）できます。

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b3da8874-716b-4344-8406-2854d63e3b24" width="80%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/49d40f08-18b7-4390-a342-0b7c42ba2a63" width="60%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/04f3638d-3e60-4c54-bfcc-a83e033101e2" width="100%">

## 4. Fork元のリポジトリを取得
- この時点ではForkされたリポジトリしかトレースできないため、Fork元のリポジトリを追加します。

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/9bf837b7-0752-4c74-bba2-ef4623698486" width="50%">

- 名前を「upstream」に変更し、URLに「cwtickle/danoniplus」のトップページを追加します。
- 「Test Connection」を押し、「Connection succeeded」となれば接続はOKです。「Add Remote」を押します。
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/cec9d721-36c4-496a-b92f-a24e771c3553" width="60%">

- Remotesに「upstream」が追加されたことを確認したら、右クリックして「Fetch」します。
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/db51b7d5-29b7-45eb-86a8-e57acf52b4f7" width="60%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/1367363f-1f90-45ca-8383-603cfc87a9fe" width="50%">

- 「upstream」にブランチが増え、右半分の画面に「upstream/master」などが表示されれば、リポジトリ情報が取れています。
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/ea091638-394e-48be-94d1-7902b7635caa" width="100%">

