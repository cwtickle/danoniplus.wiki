[<- Menu Title (English)](Sidebar-En)
# How to upgrade

## Check in advance
1. First, check the version of the device.
You can check the version on the title screen where "Dancing Onigiri" is launched.
(In this case, it is Ver3.9.0)
<img src="http://cw7.sakura.ne.jp/danoni/wiki/danoniVersion.png" width="400">

## Version upgrade method (when not using Git)
2. Go [Releases](https://github.com/cwtickle/danoniplus/releases). 

<img src="http://cw7.sakura.ne.jp/danoni/wiki/danoniReleaseA.png" width="600">

Check the red frame between the current version and the latest version (the part in the separate file is the update part).
Normally, there is no problem if you download only “danoni_main.js”.
As mentioned above, if other files are also targeted, download them together.  

3. Copy the contents of the [css] [js] folder directly under the [danoniplus] folder (the folder directly under the download) to the desktop.

4. Copy the file downloaded in step 2 to the [css] [js] folder.
* If the extension is ".css", put it in the [css] folder. If it is ".js", put it in the [js] folder.  

5. Start up "Dancing Onigiri" and upgrade is complete if the version number is new.
Play through the game and use it as is if there are no problems.

## Remarks
"danoni_custom.js", "danoni_custom2.js", and "danoni_setting.js" are user-customizable format files.
Usually, no replacement is required unless otherwise noted.
If you are customizing, note that the individually set source will be overwritten.

When this file is updated recently, the name is uploaded on Release as "danoni_custom-template.js".  

## How to check the difference between the current version and the latest version
- It can be confirmed from Release on GitHub.
For those who want to check source differences, there is usually no need to be aware of it.
If you check your current version and look at the corresponding Release, there is a link called “XX Commits”.
Click this to check the difference from the latest version.

- In addition, there are links to Pull Request and Issue in the part linked from the changes,
The reason for change and background are recorded.  
<img src="http://cw7.sakura.ne.jp/danoni/wiki/danoniReleaseB.png" width="600">

### Symbols displayed on Release
- In "Dancing Onigiri (CW Edition)", it is described so that the change contents can be understood by dividing as follows. 
- For changes, the relevant Pull Request or Issue numbers are linked.  

|名称|概要|
|----|----|
|:star: **New Features**|新機能について記述しています。|
|:hammer_and_wrench: **Improvements**|新機能ではないが、コードの構成を見直した場合に記述します。|
|:beetle: **Bug Fixes**|前バージョンの不具合を修正した場合に記述します。|
|:notebook_with_decorative_cover: **Documentation**|今回の機能変更に関連するWikiなどのリンク先を記述します。|
|:heart: **Contributors**|新機能の起案、不具合情報の提供、Pull Requestを行ったなど<br>今回のリリースにご協力いただいた方を掲載します。|
|:four_leaf_clover: **Remarks**|今回の変更に関する詳細や注意点があれば、記述します。|

### バージョンアップしてもうまく動作しないとき
- 上記の「現バージョンと最新バージョンとの差分を確認する方法」に記載の  
「v6.4.0 -> v6.5.0」もしくは「XX Commits」をクリックすると下記画面になります。  
このとき、「XX files changed」と書かれた部分に着目してください。  
<img src="http://cw7.sakura.ne.jp/danoni/wiki/danoniRelease4_2.png" width="600">

- 下にスクロールさせると、「XX changed files」というリンクがあるので  
クリックすると、最新バージョンまでに変更のあったファイルの一覧が表示されます。  
この一覧より、拡張子が「.js」「.css」に変更があったファイルで、  
ダウンロードしていないものがあれば最新の「Release」より、  
「Source code(zip)」一式をダウンロードして表示されたファイルを上書きしてください。  
(ただし、danoni_custom.jsは中身を確認したうえで上書きが必要か確認してください。)
<img src="http://cw7.sakura.ne.jp/danoni/wiki/danoniRelease5.png" width="600">