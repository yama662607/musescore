# MuseScore スキル開発の引き継ぎ

## 目的

既存の MuseScore Studio 楽譜をエージェントが編集し、どこを変えたか、元の楽譜の情報をどこまで保持できたか、利用者が判断できるようにする。操作の実行は MuseScore の機能や API に任せ、対象範囲の特定と保存後の検証をスキルに記録する。

## 確認済みの結果

公式配布の macOS 版 MuseScore Studio 4.7.8（ビルド 261202124）をディスクイメージから起動し、一時プロファイルと小さな試験譜で調べた。以下はこの版での結果。バージョンが変わったら、対象バイナリの `--help` と試験譜で確認する。 [公式リリース](https://github.com/musescore/MuseScore/releases/tag/v4.7.8)

| 操作 | 実測結果 |
| --- | --- |
| 標準 CLI | MusicXML から MSCZ への変換、MSCZ から PDF への書き出し、`--transpose` による全体移調が成功した。 |
| `--score-elements` | 要素を JSON で取得できた。試験譜では音名・音価・拍位置・0 始まりの小節・譜表・声部のインデックスを比較できた。 |
| `-p / --plugin` | ハンドブックに記載があるが、4.7.8 の実行ファイルで `-p` は `Unknown option` になった。 |
| `--extension` と JavaScript マクロ | 譜面タイトルを追加した MSCZ を保存し、再読込して PDF で表示を確認した。2 小節・2 譜表のピアノ譜では第2小節の下段譜を1オクターブ下げ、再読込後の JSON が報告した16要素のうち `F3 → F2` の1件だけが変化した。変更後の MSCZ から PDF も出力できた。 |
| 拡張経由の MSCZ 保存 | ピアノ試験譜の出力から `audiosettings.json` と `viewsettings.json` が欠落した。同じ入力の通常 CLI 変換による MSCZ 保存では両ファイルが含まれていた。 |

範囲編集の試験では、JavaScript マクロから `api.engraving.curScore` と `newCursor()` を使い、4/4 拍子の試験譜で下段譜・第1声部・第2小節先頭（tick 1920）の音高を12半音下げた。この tick は試験譜固有の値。公式ソースにあるサンプルは開発用 URI のため、配布版で読み込ませる際は一時プロファイル内の拡張として配置し、`/dev/` を含まない URI を使った。 [公式マクロ例](https://github.com/musescore/MuseScore/blob/v4.7.8/share/extensions/batch_example/processing.js) · [拡張の読み込み](https://github.com/musescore/MuseScore/blob/v4.7.8/src/framework/extensions/internal/extensionsloader.cpp#L38-L72)

コマンドと保存処理の根拠は公式ハンドブックと該当版のソースを参照する。拡張を実行して書き出す経路と、通常のネイティブ保存の経路は実装が異なる。 [CLIハンドブック](https://handbook.musescore.org/appendix/command-line-usage) · [引数の実装](https://github.com/musescore/MuseScore/blob/v4.7.8/src/app/internal/commandlineparser.cpp#L88-L128) · [保存経路の実装](https://github.com/musescore/MuseScore/blob/v4.7.8/src/converter/internal/convertercontroller.cpp#L208-L227)

## 実装方針と検証順

1. **通常の保存経路を検証する。** MuseScore Studio で試験譜のコピーを開き、QML プラグインで音符を1個変えて、通常の別名保存を行う。保存後に同じ版で開き直し、意図した音符の差分に加えて、音声・表示設定の値と、リンクされたパートへの反映を確認する。この経路は前回の調査で未検証。 [公式プラグインガイド](https://handbook.musescore.org/customization/plugins)
2. **既製の編集ツールを評価する。** 第三者製の `mcp-score` は、MuseScore Studio 4.4.2 以降で、開いている譜面の範囲読み取り、音符追加、範囲移調、Undo などを提供する。macOS 向けの統合テストが公開されている。このMacでの接続、通常保存、使用予定の操作の適合性は未検証。既製の操作で足りるかを確認し、足りない部分に小さな QML プラグインを検討する。 [操作一覧](https://github.com/tskovlund/mcp-score/blob/main/docs/reference.md) · [統合テスト](https://github.com/tskovlund/mcp-score/blob/main/.github/workflows/integration.yml)
3. **必要な楽譜機能を含む試験譜で検証する。** 最小のピアノ譜から始め、弱起、複数声部、範囲境界のタイ、譜表をまたぐ音符、リンクされたパートなどを、実際の編集内容に合わせて足す。検証には CLI の要素比較、PDF またはアプリでの目視比較、設定ファイルの内容比較を使う。要素 JSON の比較だけで、譜面全体や設定の保持を判定すると見落としが出る。

全体移調や書き出しには標準 CLI を使える。部分編集で `--extension` を採用する場合は、必要なプロジェクト設定が保持される保存方法を先に確認する。内部 XML や MusicXML は調査や比較に使える。MusicXML を経由して既存譜を作り直す場合は、レイアウト設定や未対応機能の影響を別途確かめる。 [全体移調の実装](https://github.com/musescore/MuseScore/blob/v4.7.8/src/converter/internal/converterutils.cpp#L174-L185) · [MusicXMLの入出力](https://handbook.musescore.org/file-management/working-with-musicxml-files)

## 楽譜ファイルの置き場所

複数の手持ちの原本はローカルの `scores/` に、そこから生成する作業コピー・PDF・JSON は `outputs/` に置ける。両ディレクトリは Git の追跡対象外。公開リポジトリで再現に用いる試験譜は、自作の最小例や再配布できるものを選び、公開対象が決まった時点で追加する。
