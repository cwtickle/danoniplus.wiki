# タイトル表示
### 概要
- タイトル画面の各項目を表示する。

### フローチャート
- カスタムJs/スキンJsによる差し込み処理は水色で表記。
```mermaid
flowchart TD
    A([start])-->titleInit-->Z([end])

subgraph titleInit
    B["画面クリア・背景再描画<br>clearWindow"]-->C["背景矢印の表示"]-->D["backtitle_data(背景)用オブジェクトの作成"]-->E-->F["警告メッセージの初期表示<br>makeWarningWindow"];
    F-->G["ユーザカスタムイベント<br>g_customObj.title"]-->H["バージョン情報取得"]-->I["ボタン作成・配置"]-->J["コメントエリア作成"]-->K["masktitle_data(マスク)用オブジェクトの作成"]-->L["キー操作イベントの作成<br>setShortcutEvent"]-->M["ユーザスキン設定<br>g_skinJsObj.title"]
end;

subgraph E["タイトル・曲名文字の描画"]
    a1["曲名文字のグラデーション取得<br>makeColorGradation"]-->b1["曲名文字のフォントサイズ取得<br>getFontSize"]-->c1["曲名文字のアニメーション設定"];
end;

style G fill:#00ffff;
style M fill:#00ffff;
```