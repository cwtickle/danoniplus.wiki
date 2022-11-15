# 更新を終了したバージョンの不具合情報
- 可能であれば、[アップグレードガイド](MigrationGuide)を参考にサポートバージョンへの更新を推奨しますが、  
作品の変更状況によっては、それができない場合があります。  
その場合でも対処ができるように、情報を記載しておきます。
    - If possible, we recommend updating to the supported version with the help of [the upgrade guide](MigrationGuide), but this may not be possible depending on the status of changes in the work.
We will include the information so that you can deal with the situation even in that case.
- 更新終了時の最終バージョンでの不具合情報です。  
それ以前のバージョンでは、別の不具合が残っている可能性があります。  
    - This is information about defects in the last version at the end of the update.  
Earlier versions may still have other defects.

## v26
- Motionオプションを使用し、フリーズアローについてタイミングをずらして押したとき、そのズレの中にストップが含まれていると、処理が止まる可能性がある ⇒ ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )
    - When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop.

## v25
- Motionオプションを使用し、フリーズアローについてタイミングをずらして押したとき、そのズレの中にストップが含まれていると、処理が止まる可能性がある ⇒ ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )
    - When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop.
- 譜面データの値が極端に小さい場合、baseFrameの値がずれてしまう ⇒ ( [v28.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1348) )
    - If the chart data value is extremely small, the baseFrame value will be out of sync.
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.

## v23
- Motionオプションを使用し、フリーズアローについてタイミングをずらして押したとき、そのズレの中にストップが含まれていると、処理が止まる可能性がある ⇒ ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )
    - When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop.
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
    - Duplicate ID names may not be able to change the design from *the custom js* side.

## v22
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
    - Duplicate ID names may not be able to change the design from *the custom js* side.
- 9Akeyでキーパターン移動中に9Bkeyを通過すると9Akey(Pattern: 1)の配色がおかしくなる ⇒ ( [v24.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v24.5.1) ) ※実装方法が異なるため、同様の修正が困難
    - When passing through *9Bkeys* while moving key pattern with *9Akeys*, the color scheme of *9Akeys (Pattern: 1)* becomes wrong.

## v21
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
    - Duplicate ID names may not be able to change the design from *the custom js* side.

## v20
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
    - Duplicate ID names may not be able to change the design from *the custom js* side.
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
    - When starting directly from the *Display* screen, when returning to the *Key Configuration* screen after playing, the key pattern does not change to *Self* when data saving is enabled.
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
    - Some arrows may not be displayed when arrow data is not in ascending order.
- Reverseのショートカットキー(Rキー)について、拡張スクロールがある場合でもバックグラウンドで動いてしまう ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
    - Regarding the *reverse* shortcut key "R key", it works in the background even when there is extended scrolling.
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
    - When *Scroll* is disabled, the left key of *Reverse* and some of the label buttons cannot be pressed.
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
    - When the *freeze-arrow* is pressed again, the termination is misaligned.
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
    - When the *freeze-arrow* is released, the overall position shifts.
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
    - When starting to press *freeze-arrow* early during *Boost* and *Brake*, the end position is shifted.
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
    - If you start pressing *freeze-arrow* late, it will be judged *N.G.* even if you press all the way to the end, only if the next *freeze-arrow* exists immediately after the end.

## v19
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
    - The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged.

## v18
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )

## v17
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )

## v16
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )

## v15
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v17.5.7...v17.5.8) )
- カスタムjs, スキンjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- Display:Colorのボタンが無効化されていた場合に  
ColorTypeの挙動により、Display:Colorの切り替えができてしまう ⇒ ( [v18.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/892) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )

## v14
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )

## v13
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v17.5.7...v17.5.8) )
- カスタムjs, スキンjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v16.4.3...v16.4.4) )
- 一部変数が初期化されていないため、strictモードが有効化できない ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/855) )
- ツール値出力時、譜面未定義の時間表示がおかしくなる ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/858) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )

## v12
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- 重複するID名があり、デザインをカスタムjs側から変更することができない場合がある ⇒ ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v17.5.7...v17.5.8) )
- カスタムjs, スキンjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v16.4.3...v16.4.4) )
- 一部変数が初期化されていないため、strictモードが有効化できない ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/855) )
- ツール値出力時、譜面未定義の時間表示がおかしくなる ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/858) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- CustomGauge使用時にクリア失敗時のリザルトモーションが使用できない ⇒ ( [v15.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/751) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )

## v11
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v17.5.7...v17.5.8) )
- カスタムjs, スキンjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v16.4.3...v16.4.4) )
- 一部変数が初期化されていないため、strictモードが有効化できない ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/855) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- CustomGauge使用時にクリア失敗時のリザルトモーションが使用できない ⇒ ( [v15.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/751) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、シャキン以下の判定関数に  
差分フレーム数としてマイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )

## v10
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Scroll無効時、Reverseの左キーとラベルボタンの一部が押せない ⇒ ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v17.5.7...v17.5.8) )
- カスタムjs, スキンjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v16.4.3...v16.4.4) )
- 一部変数が初期化されていないため、strictモードが有効化できない ⇒ ( [v17.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/855) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- CustomGauge使用時にクリア失敗時のリザルトモーションが使用できない ⇒ ( [v15.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/751) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、シャキン以下の判定関数に  
差分フレーム数としてマイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )
- キーコンフィグ画面で代替キーの無効化ができない ⇒ ( [v13.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v13.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/647) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/628) )
- ダミー矢印のヒット位置が前の通常矢印のヒット結果に引きずられる ⇒ ( [v12.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v12.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/623) )
- スコアを独自計算している場合、ハイスコア差分が計算されない ⇒ ( [v12.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v12.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/616) )

## v9
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )

## v8
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- カスタムjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 速度データ(speed_change)が空の場合、データがあると判断されてしまい  
speed_changeが優先されてしまう ⇒ ( [v18.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/884) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.21...v9.4.22) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、判定関数に差分フレーム数として  
マイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- ロード画面でブロックすべきキーコントロールがブロックされない ⇒ ( [v11.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/581) )
- 譜面名未指定のときにリザルトコピー時のクレジットがundefinedになる ⇒ ( [v11.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/583) )
- MacOS, iOS (Safari)においてエンコードした音楽データが再生できない ⇒ ( [v9.4.15](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.15) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.14...v9.4.15) )

## v7
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- カスタムjsが多重読込され変数エラーが発生する可能性がある ⇒ ( [v18.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/917) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.21...v9.4.22) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、判定関数に差分フレーム数として  
マイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)においてWeb Audio APIが動作しない ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )

## v6
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.21...v9.4.22) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと  
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる ⇒ ( [v15.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/738) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、判定関数に差分フレーム数として  
マイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)においてWeb Audio APIが動作しない ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )

## v5
- フリーズアローを強制削除した場合の判定関数の引数が判定対象の差分フレーム数になっていない ⇒ ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 遅めにフリーズアローを押し始めると、終端の直後に次のフリーズアローが存在する場合にのみ、最後まで押し切ってもイクナイ判定となってしまう ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- 矢印塗りつぶし有、ステップゾーンをOFFにした場合に矢印塗りつぶし部分が残る ⇒ ( [v17.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v17.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.21...v9.4.22) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- フリーズ始点判定有効時、判定関数に差分フレーム数として  
マイナス値が渡せていない ⇒ ( [v14.3.4](https://github.com/cwtickle/danoniplus/releases/tag/v14.3.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/684) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)においてエンコードした音楽データが再生できない ⇒ ( [v9.4.15](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.15) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.14...v9.4.15) )

## v4
- Display画面から直接開始した場合、プレイ後キーコンフィグ画面に戻るとキーパターンがデータセーブ有効時、Selfにならない ⇒ ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- リトライ時に稀に早回しになる ⇒ ( [v16.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v16.2.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/810) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- 特殊キーの後に通常キーの譜面があると譜面選択ができなくなる ⇒ ( [v15.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/729) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)においてWeb Audio APIが動作しない ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )

## v3
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 空の矢印データを含む譜面にS-Randomをかけるとフルコン演出が早まって表示される ⇒ ( [v21.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1044) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- tuningのみ指定があった場合に制作者リンクが出ない ⇒ ( [v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/850) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)が非対応 ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )
- 速度変化が同一フレームにあると正常に動作しなくなる ⇒ ( [v8.7.3](https://github.com/cwtickle/danoniplus/releases/tag/v8.7.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/477) )
- エスケープ文字の適用順序誤りにより、一部の文字が使用できない ⇒ ( [v8.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v8.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v8.7.1...v8.7.2) )
- メイン画面で曲中リトライキーを連打した場合に譜面がずれることがある ⇒ ( [v8.0.4](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/433) )
- ゲームオーバー時の200ミリ秒遅延により、  
ハイスコア表示がおかしくなることがある ⇒ ( [v8.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/428) )
- 速度変化が補正込みで負のフレームにあるときに動作しなくなる ⇒ ( [v8.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/426) )
- back_data, mask_dataで0フレームが指定された場合に動作しないことがある ⇒ ( [v7.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v7.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/388) )
- リザルト画面で、フェードアウト中にTitleBack/Retryすると  
フェードアウト状態が引き継がれてしまう ⇒ ( [v7.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/384) )
- フェードイン時に個別加速が掛からない ⇒ ( [v6.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v6.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/363) )
- フリーズアローのみの譜面が再生できない ⇒ ( [v5.12.2](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/343) )

## v2
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)が非対応 ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )
- 速度変化が同一フレームにあると正常に動作しなくなる ⇒ ( [v8.7.3](https://github.com/cwtickle/danoniplus/releases/tag/v8.7.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/477) )
- エスケープ文字の適用順序誤りにより、一部の文字が使用できない ⇒ ( [v8.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v8.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v8.7.1...v8.7.2) )
- メイン画面で曲中リトライキーを連打した場合に譜面がずれることがある ⇒ ( [v8.0.4](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/433) )
- ゲームオーバー時の200ミリ秒遅延により、  
ハイスコア表示がおかしくなることがある ⇒ ( [v8.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/428) )
- 速度変化が補正込みで負のフレームにあるときに動作しなくなる ⇒ ( [v8.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/426) )
- back_data, mask_dataで0フレームが指定された場合に動作しないことがある ⇒ ( [v7.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v7.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/388) )
- リザルト画面で、フェードアウト中にTitleBack/Retryすると  
フェードアウト状態が引き継がれてしまう ⇒ ( [v7.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/384) )
- フェードイン時に個別加速が掛からない ⇒ ( [v6.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v6.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/363) )
- フリーズアローのみの譜面が再生できない ⇒ ( [v5.12.2](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/343) )

## v1
- 矢印データが昇順で無いときに一部矢印が表示されないことがある ⇒ ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- フリーズアローを押し直したとき終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- フリーズアローを離したとき全体の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- Motion: Boost, Brake時、早めにフリーズアローを押し始めると終端の位置がずれる ⇒ ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- 同一レーン上に通常矢印とフリーズアローが短い間隔で存在するとき、  
通常矢印の判定が優先されてしまう ⇒ ( [v18.7.1](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.1), [v18.7.2](https://github.com/cwtickle/danoniplus/releases/tag/v18.7.2) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.26...v9.4.27) )
- 曲終了直後にリトライキーを押すとALL0のリザルトが表示される ⇒ ( [v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/908) )
- プレイ中にブラウザのショートカットが動作してしまう ⇒ ( [v15.2.2](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/741) )
- ローカルで直接htmlファイルを開いたときに矢印画像が表示されない ⇒ ( [v12.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.3.0) / [Fix](https://github.com/cwtickle/danoniplus/compare/v9.4.22...v9.4.23) )
- MacOS, iOS (Safari)が非対応 ⇒ ( [v10.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/527) )  
※v1ではWeb Audio APIを使用していないため、  
　フェードイン時に譜面がずれることがあります。(Web Audio APIはv2以降の対応)