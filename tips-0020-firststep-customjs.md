[← Tips Indexに戻る](./tips-index)

# カスタムJS事始め
## カスタムJS (スキンJS)とは
- カスタムJS (danoni_custom.js) とは、Dancing☆Onigiri (CW Edition)における拡張スクリプトファイルです。
- 既存の画面に処理を割り込ませて使います。
- JavaScriptを使って記述します。標準の他、CW Edition本体で定義している共通関数群が使用できます。
- 従来の譜面ヘッダーでは定義が難しい機能でも実装が可能です。（一部制約あり）

### 利用例
- [キリズマ](https://cw7.sakura.ne.jp/danoni/2022/0282K_noapusa.html) ( [GitHubリポジトリ](https://github.com/cwtickle/kirizma-cw) )
- [Punching◇Panels](https://cw7.sakura.ne.jp/danoni/2022/0341P_ChanceTime.html) ( [GitHubリポジトリ](https://github.com/cwtickle/punching-panels) )
- [ボタン配置を変えたり非表示にしている例](https://cw7.sakura.ne.jp/danoni/2020/0001_Positive3rdShort_ev.html)
- [スコアドラムロール (プレイ画面右下)](https://cw7.sakura.ne.jp/danoni/2013/0237_Cllema.html)

### メリット
- 本体ソースを変えることなく記述が可能
- 既存機能にない機能の実装が可能
- 画面外（ページ背景）との連動も可能

### デメリット
- 本体ソースのバージョンアップにより、動作しなくなる可能性あり  
※主にメジャーバージョンアップを行った場合。想定される主な影響については[アップグレードガイド](./MigrationGuide)を確認する必要があります。

## 準備するもの
- JavaScriptを記述するので、対応するテキストエディターがあるとよいです。
- [Visual Studio Code](https://code.visualstudio.com/) がおすすめです。

## 基本的な使い方
- jsファイルを新たに作成し、「js」フォルダに格納します。
- 譜面ヘッダーに次を指定します。
```
|customjs=作成したファイル名.js|
```
- 差し込みたい箇所を[g_customJsObjのプロパティ](./AboutCustomFunction#g_customjsobj)から探します。
- タイトル画面で呼び出したい場合は「title (タイトル画面（初期）表示後)」なので、下記のように記述します。

```javascript
g_customJsObj.title.push(() => {
    // ここに処理を記述
});
```

### 具体例1：設定画面のタイトルにモーションをつける

- 下記は、既存のラベルに対してアニメーションをつける例です。
- 既存ラベルのidは画面要素別に定義されており、ブラウザで確認できるほかに[ID一覧](./IdReferenceIndex)で確認することができます。

```javascript
g_customJsObj.option.push(() => {

    // タイトルを示すid: lblTitleに対して追加のモーションを設定
    // 1.5秒のアニメーションで上から下へ移動するアニメーションをつける
    // 本来は「upToDown」という名前のCSSアニメーションを別途準備する必要があるが、既存でついているためそのまま使える
    const lblTitle = document.getElementById(`lblTitle`);
    lblTitle.style.animationDuration = `1.5s`;
    lblTitle.style.animationName = `upToDown`;

});
```

### 具体例2: カスタムラベルを作る
- [createDivCss2Label](./fnc-c0002-createDivCss2Label) 関数を使ってラベルが作成できます。
- 下記は、タイトル画面に任意のラベルを作成して表示する例です。

```javascript
g_customJsObj.title.push(() => {

    // id: local_lblName という名前のラベルを作成
    // 第二引数はラベルに表示する文字、第三引数はラベルの位置・サイズの情報を表す
    // ここでは x: 0px, y: 350px, 横幅: 画面横サイズ(g_sWidth), 縦: 30pxのラベルを作る
    const label = createDivCss2Label(`local_lblName`, `ラベルテスト用。ここに書いた文字が表示されます`, {
        x: 0, y: 350, w: g_sWidth, h: 30, siz: 14, align: C_ALIGN_LEFT, color: `#cccccc`, 
    });

    // 追加したいオブジェクトに対して上に格納した変数を追加するとラベルが表示される
    divRoot.appendChild(label);
});
```

## ページ作成者
- ティックル
