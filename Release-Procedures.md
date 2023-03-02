# リリース手順 / Release Procedures

## 0. 準備するもの
- テキストエディター ( [Visual Source Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code) など )
- gitクライアント ( [fork](https://git-fork.com/), [GitKraken](https://www.gitkraken.com/) )

## 1. 変更ファイルに対してバージョン名と日付を更新し、developブランチにcommitする。
- /js/danoni_main.js
  - `Revised`, `g_version`, `g_revisedDate`の3か所を更新する。

<img src="https://user-images.githubusercontent.com/44026291/222408290-186b7819-a280-4244-9e3e-06572e56c987.png" width="60%">

- /js/lib/danoni_constants.js (変更した場合)
  - このファイルを変更した場合、`Revised` の日付及びバージョンを更新する。

<img src="https://user-images.githubusercontent.com/44026291/222408443-a4666fc8-3b04-4817-807a-b3184a871905.png" width="60%">

- /js/template/danoni_setting.js
  - このファイルを変更した場合、`Template Update` の日付を更新する。

<img src="https://user-images.githubusercontent.com/44026291/222408633-eaf346ef-19b7-44e7-8b40-31f9c3c84e0c.png" width="60%">

- SECURITY.md
  - バージョン変更に合わせ、リンク先のバージョン名を更新する。

<img src="https://user-images.githubusercontent.com/44026291/222410769-e5c68c36-f353-48c4-a5de-64bf4429b1e9.png" width="90%">

- package.json
  - バージョン変更に合わせ、"version"のバージョン名を更新する。

<img src="https://user-images.githubusercontent.com/44026291/222411025-87d35414-b62e-4680-983d-5390ab5f97b5.png" width="60%">

- ここでは表記していないが、`danoni_main.css`など他ファイルを更新した場合も日付・バージョン名を更新する。

## 2. developブランチからmasterブランチへPull Requestを送り、マージする
- Pull Request名は `[バージョン名] 変更内容の概要`の形式にする。
- このバージョンまでにマージされたPull Requestをリストにして記載する。  
ここでリスト化しておくと、リスト化したPull Request側でどのバージョンで反映したかが後で追えるので便利。
```
## :hammer: 変更内容 / Details of Changes
- #1416 
- #1417 
- #1418 
```
<img src="https://user-images.githubusercontent.com/44026291/222412563-74a2b2f4-44bc-46ff-8e5c-c1e656b6d6d7.png" width="60%">

## 3. masterとdevelopブランチを同期化し、masterへのマージコミットに対してタグを生成
- masterブランチだけマージコミット分が増えているので、developブランチにmasterブランチを逆マージする。
- Gitクライアントで`fork`を使っている場合、一度Fetchした上でマージコミットに対して「Merge into 'develop'」する。
<img src="https://user-images.githubusercontent.com/44026291/222414128-c6ed466f-5b25-4c6b-9ea7-5295cd392023.png" width="90%">

- その後、masterへのマージコミットに対して「New Tag」でタグを生成し、名前をバージョン名 (例: v30.3.0など) にして「Push」する。
<img src="https://user-images.githubusercontent.com/44026291/222414650-f4c6dc46-0444-48e2-8761-e4e3d0505627.png" width="50%">

