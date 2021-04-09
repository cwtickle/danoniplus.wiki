# リリースノート / Release Note (v15)
[**<- v16**](ReleaseNote-v16) | **v15** | [**v14 ->**](ReleaseNote-v14)

## [Warning] 更新終了後の不具合情報
- [更新を終了したバージョンの不具合情報#v15](DeprecatedVersionBugs#v15) を参照

## v15.7.5 ([2020/10/16](https://github.com/cwtickle/danoniplus/releases/tag/v15.7.5))
- 🐞 矢印塗りつぶし有、ステップゾーンをOFFにした場合に
矢印塗りつぶし部分が残る問題を修正 ( PR #866 )

## v15.7.4 ([2020/10/09](https://github.com/cwtickle/danoniplus/releases/tag/v15.7.4))
- 🐞 tuningのみ指定があった場合に制作者リンクが出ない問題を修正 ( PR #850 )
- 🐞 ツール値出力時、時間表示がおかしくなることがある問題を修正 ( PR #858 )

## v15.7.2 ([2020/08/24](https://github.com/cwtickle/danoniplus/releases/tag/v15.7.2))
- 🐞 リトライ時に稀に早回しになる不具合を修正、キーリピートを無効化 ( PR #810 )
- 🐞 キー変換処理が抜けていた部分を修正 ( PR #811 )

## v15.7.1 ([2020/08/22](https://github.com/cwtickle/danoniplus/releases/tag/v15.7.1))
- 🛠️ Applicationキーがキーコンフィグ画面、メイン画面で反応しないよう変更 ( PR #806 )

## v15.7.0 ([2020/08/01](https://github.com/cwtickle/danoniplus/releases/tag/v15.7.0))
- 🛠️ Winキー+Shiftキーでキーコンが反応しないように処理を見直し ( Issue #776, PR #777 )
- 🛠️ ゲージ詳細表示部分にIDを割り当て ( Issue #778, PR #780 )
- 🛠️ 外部リンクにrel属性を追加 ( Issue #781, PR #782 )
- 🛠️ タイトル画面にオンマウス説明文を追加 ( Issue #765, PR #784 )

## v15.6.0 ([2020/07/11](https://github.com/cwtickle/danoniplus/releases/tag/v15.6.0))
- ⭐ 7, 11, 11L, 11Wkeyにおいて12keyモードを実装 ( Issue #769, PR #770 )
- 🛠️ キーコンフィグのConfigTypeの挙動を改善 ( Issue #767, PR #771 )

## v15.5.0 ([2020/07/02](https://github.com/cwtickle/danoniplus/releases/tag/v15.5.0))
- ⭐ 歌詞表示でフォントサイズが変更できる構文を追加 ( PR #757 )
- 🛠️ バージョン比較用のリンクをSecurity Policyに変更 ( Issue #759, PR #760 )
- 🛠️ コードの整理 ( Issue #758, PR #761 )

## v15.4.0 ([2020/06/28](https://github.com/cwtickle/danoniplus/releases/tag/v15.4.0))
- ⭐ Reverse時の歌詞の自動反転制御設定を追加 ( Issue #754, PR #755 )

## v15.3.0 ([2020/06/27](https://github.com/cwtickle/danoniplus/releases/tag/v15.3.0))
- ⭐ Reverse時に条件付きで歌詞を上下逆の位置に表示するよう変更 ( Issue #747, PR #752 )
- 🐞 CustomGauge使用時にクリア失敗時のリザルトモーションが使用できない問題を修正 ( Issue #749, PR #751 )
- 🐞 主要画像をpngに設定したときの参照誤りを修正 ( Issue #746, PR #750 )

## v15.2.2 ([2020/06/21](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.2))
- 🛠️ プレイ中に他のキーイベントが呼ばれないようにするよう変更 ( #741 )

## v15.2.1 ([2020/06/18](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.1))
- 🐞 通常キーであらかじめデフォルトセットされているキーコンフィグパターンと
異なるキーを割り当てた際、初回保存時のみそのキーがリセットされる問題を修正 ( #738 )

## v15.2.0 ([2020/06/13](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0))
- ⭐ 作品コメント文をタイトル画面に表示する機能を実装 ( PR #734 )
- ⭐ 作品を動的に切り替えられる機能を実装 ( PR #735 )
- ⭐ Background:OFF時にjdgYを初期化する設定を追加 ( Issue #714, PR #733 )
- ⭐ 譜面分割、譜面番号固定をタグ指定だけでなくクエリでも指定できるように変更 ( PR #735 )
- ⭐ 曲名・アーティスト名表示の動的設定機能を実装 ( PR #735 )

## v15.1.3 ([2020/05/26](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.3))
- 🐞 フリーズアローヒット時の矢印色が変化しない問題を修正 ( #731 )

## v15.1.2 ([2020/05/24](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.2))
- 🐞 特殊キーの後に通常キーの譜面があると譜面選択できない問題を修正 ( #729 )

## v15.1.1 ([2020/05/23](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.1))
- 🐞 MaxComboが初期化されない問題を修正 ( #727 )

## v15.1.0 ([2020/05/21](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.0))
- ⭐ 譜面効果データでフレーム・深度等に数式が使えるよう変更 ( #718, #720 )
- ⭐ setVal関数に数式に変換するオプションを追加 ( #718 )
- 🛠️ 色変化、ゲージ、メイン部分のコード整理 ( #715 )
- 🛠️ 主要画像をpng形式からsvg形式へ変更 ( #723 )
- 🛠️ タイトル文字のサイズを見直し ( #725 )

## v15.0.1 ([2020/05/17](https://github.com/cwtickle/danoniplus/releases/tag/v15.0.1))
- 🐞 フリーズアロー始点判定有効時の矢印分がライフ増減値に反映されない問題を修正 ( #716 )

## v15.0.0 ([2020/05/13](https://github.com/cwtickle/danoniplus/releases/tag/v15.0.0))
- ⭐ AutoPlay設定に対して一部キーをアシストする設定を追加 ( Issue #662, PR #705 )
- 🛠️ 外部リンクに対してオンマウスでURLを表示 ( PR #708 )
- 🛠️ ロード画面の譜面読込前にカスタム関数を追加 ( PR #709 )
- 🛠️ AutoPlay「ON」を「ALL」に名称変更 ( PR #705 )
