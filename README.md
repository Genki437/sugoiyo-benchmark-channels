# 日本すごいよチャンネル ベンチマークチャンネル

日本すごいよチャンネルが参考にする競合・ベンチマークチャンネルの一覧ページ。

- 見るURL: https://genki437.github.io/sugoiyo-benchmark-channels/
- 中身の正本: `data.json`（チャンネル一覧）と `thumb_types.json`（伸びたサムネの型。ページの「伸びたサムネの型」タブ、`#thumbs`）。`index.html` はこの2つを読んで表示するだけ。

## 書き換え方（人でも、どのAIでも）

1. `data.json` を直す（チャンネルの追加・削除・数字の更新・メモの追記）。
2. commit して `main` に push する。1〜2分で上のURLに反映される。

GitHub の画面で `data.json` を開き、鉛筆ボタンで直して「Commit changes」でもよい。

## data.json の書式（1チャンネル = 1件）

| キー | 中身 | 例 |
|---|---|---|
| `name` | チャンネル名 | `"最高の老後"` |
| `url` | チャンネルのURL | `"https://www.youtube.com/@..."` |
| `subs` | 登録者数（数字） | `38100` |
| `avg` | 平均再生数（数字） | `341811` |
| `dur` | 平均の尺 | `"20.8分"` |
| `freq` | 投稿頻度 | `"週1.4本"` |
| `rev350` | 推定月収（円、RPM350で計算） | `720195` |
| `status` | `active`(稼働中) / `stopped`(投稿停止) / `short`(ショート専用) / `changed`(ジャンル変更) / `new`(開設直後) | `"active"` |
| `pinned` | 元気さん指定なら `true`（先頭に固定） | `true` |
| `format` | どんな型のチャンネルか（1行） | `"シニア向け・日本の技術／製品の逆転物語。"` |
| `why` | なぜ参考にするか | |
| `verdict` | 月100万円の見込みなどの判定メモ（空でよい） | `""` |
| `top` | 伸びた動画（`views`・`title`・`url`）の配列。3本程度 | |

数字は観測した日を `why` などに書いておくと後で比べやすい。

## thumb_types.json の書式（伸びたサムネの型）

`summary`（要点の文の配列）、`note`（数字の取得日など）、`types`（型の配列）。型1件は `key`・`name`・`desc`（作り）・`material`（使える題材）・`hide`（隠すもの）・`videos`。動画1件は `url`・`title`・`channel`・`views`・`subs`・`ratio`（再生数÷登録者数）・`why`（伸びた理由）。
元の分析は日本すごいよのリポジトリの `docs/knowledge/references/thumb_survey/`。型を足したら、そちらの thumbnail-title スキルの「サムネの型カタログ」にも反映する。
