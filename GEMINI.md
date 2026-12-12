# AIへの指示（Claude Code・Codex・Gemini など共通）

- このリポジトリは「日本すごいよチャンネル」のベンチマークチャンネル一覧ページ（GitHub Pages）。
- 内容を変えるときは `data.json`（チャンネル一覧）か `thumb_types.json`（伸びたサムネの型）だけを直す。書式は README.md の表に従い、JSON として正しいことを確かめる（例: `python3 -m json.tool data.json`）。
- 見た目を変えるときだけ `index.html` を直す。データを index.html に直接書き込まない。
- 直したら commit して `main` に push する（GitHub Pages に自動で反映される）。
- 公開ページなので、サロン（GOラボなど）の非公開情報・APIキー・個人情報は書かない。
- 応答は日本語で行う。
