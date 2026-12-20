# YMM4 ASF Support

**ゆっくりMovieMaker4（YMM4）でASFファイルをそのまま読み込む方法。プラグインも再エンコードも不要です。**

English guide below.

## 結論：設定に `asf` を追加するだけ

1. YMM4の「ファイル」→「設定」を開く。
2. 設定の「ファイル」を選ぶ。
3. 拡張子の一覧に次の項目を追加する。

| ファイルの種類 | 拡張子 |
| --- | --- |
| 動画 | `asf` |
| 音声 | `asf` |

先頭のドットは不要です。登録したら、エクスプローラーからASFファイルをタイムラインへドラッグ＆ドロップしてください。

**YMM4 v4.58.0.0でドラッグ＆ドロップできることを確認済み（2026年12月20日）。**

## 症状と検証

防犯カメラなどで生成されたASF（Advanced Systems Format）ファイルをYMM4にドロップしても、何も起きないことがあります。

| 操作 | 設定変更前 |
| --- | --- |
| ASFを直接ドラッグ＆ドロップ | 反応なし |
| 動画アイテムのファイル選択（通常のフィルター） | ASFが表示されない |
| 「すべてのファイル」を選んでASFを指定 | 読み込み可能 |
| コピーの拡張子をWMVに変更してドロップ | 読み込み可能 |

テストしたASFのストリームはH.264 Baseline映像とPCM unsigned 8-bitモノラル音声（16 kHz）です。すべてのASF内のコーデックに対応することを保証するものではありません。

## なぜ読み込めないのか

今回のケースではデコーダーの不足ではなく、ファイルを動画として扱うための拡張子リストにASFが登録されていないことが原因でした。

YMM4 v4.58.0.0のアセンブリを読み取り専用で調べたところ、`YukkuriMovieMaker.Plugin.dll` の `FileExtensions` が既定の拡張子を管理し、`GetFileType()` で拡張子に応じたファイル種別を返すことを確認しました。動画アイテムの追加処理とファイル選択フィルターもこの設定を利用しています。

既定の動画拡張子にはMP4、WMV、AVI、MKV、MOVなどが含まれますが、ASFは含まれていませんでした。

標準の設定画面で追加すれば、YMM4本体のDLLに手を加えずに受付判定を変更できます。アップデート後も設定が維持されることが期待されますが、今回の検証ではバージョン更新後の動作は未確認です。

## 調査の経緯：3文字にたどり着くまで

1. ファイル選択でASFを直接読み込めることを確認。
2. コピーをWMVにリネームするとドラッグ＆ドロップ可能であることを確認。
3. PowerShellで設定ファイル内の `.wmv` を検索。見つけたものは最近開いたファイルの履歴だった。
4. 本体の更新に影響しにくいプラグインを開発する方向で検討。
5. YMM4関連DLLを7本抽出し、約202 MBの.NET 11 SDKを用意。
6. Linux上で.NETのメタデータとILを調査し、拡張子の判定箇所を特定。
7. 標準の設定画面で拡張子を登録できることに気づく。
8. `asf` を追加したら解決。

**結論：プログラミングは必要ありませんでした。**

最初に設定画面と公式の更新履歴を確認していれば、ここまで遠回りする必要はなかったはずです。拡張子の受付と実際のデコード能力を分けて考えると、同種のトラブルにも応用できます。

## 注意事項

- これは非公式の手順・調査記事であり、プラグインの配布ページではありません。
- 元のASFはそのまま保管し、必要に応じてコピーを使って編集してください。
- ASFを登録しても読み込めない場合は、コーデックやファイル破損など別の原因が考えられます。
- YMM4本体、DLL、解析したバイナリ、SDK、実際の防犯カメラ映像は配布していません。

## English

### Import ASF into YMM4 without conversion

In YukkuriMovieMaker4, open **File → Settings → File** and add `asf` (without a leading dot) to the video and audio extension lists. Drag the original ASF file onto the timeline.

Tested on YMM4 v4.58.0.0. The sample used H.264 video and PCM U8 audio. ASF is a container, so compatibility may vary depending on the streams inside it.

The issue in this case was the default file-extension list, not the decoder. After inspecting seven DLLs with the .NET 11 SDK, the solution turned out to be a built-in setting. No plugin, binary patch or transcoding required.

## 参考

- [ゆっくりMovieMaker4 公式サイト](https://manjubox.net/ymm4/)
- [拡張子の設定機能が追加された更新履歴（v3.9.9.8）](https://manjubox.net/ymm4/release/3.9.9.8/)
- [検証したバージョン（v4.58.0.0）](https://manjubox.net/ymm4/release/4.58.0.0/)
