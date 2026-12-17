# 未完了・未確認の作業

2026-12-17 時点。上ほど優先度が高い（目安）。

## ユーザーの確認・作業が必要なもの

- [ ] **ストア版拡張の Redirect URI**: `https://pibcngpbpbihokommgadkihphepkdnho.chromiumapp.org/` を Dropbox App Console に登録したか未確認。未登録だとストア版から Dropbox に接続できない。
- [ ] **カスタムドメインの Redirect URI**: `https://tehon.pikopon.net/` を登録済みか未確認（README には記載済み）。
- [ ] **ストアの掲載内容の更新**: `store-listing.md` の Web アプリ URL とプライバシーポリシー URL は workers.dev のまま。README・privacy は tehon.pikopon.net に変更済み（PR #92）。ストア側をどちらにするか確認する。
- [ ] **拡張の再提出**: リポジトリは v0.1.5（PR #76〜#80 の修正入り）。ストアに v0.1.5 まで提出・承認済みか未確認。PR #66・#67（最近のフォルダ、ライブラリ選択）も含まれる。
- [ ] **PR #59（MIT License の提案）**: 外部の方からの提案 PR。採用するか close するかはユーザーの判断。
- [ ] **重複削除の実行**: 実ライブラリでの「重複」実行はユーザーがアプリで行う予定だった（idea のテキストメモが Eagle 由来で二重になっているものなど 42 組・48 件）。実施済みか未確認。

## 実地での動作確認が未了

- [ ] 拡張の動画録画を実際の Instagram で試していない。
- [ ] `/api/ogp` の実サイトでの取得（URL サムネイル）を十分に確認していない。
- [ ] 受け取り箱（PR #75）の Dropbox 接続での実地確認。

## 実装の残り・候補

- [ ] `src/eagle.ts` と `#eagle` 入口（`src/main.js` の `EAGLE`）の削除。移行は完了済み。`eagle-manifest.json`・`eagle-sources.json` の読み込みは残す。
- [ ] 英語化の残り: テーマ名、ブラウザ拡張の UI。
- [ ] Dropbox モードの「移動」: 現在は非表示。実装する場合は `files/move_v2` / `move_batch_v2` で（Soku Conte の約束）。
- [ ] 「ゴミ箱から削除」は items から外すだけで Dropbox のファイルは削除しない。仕様として残すか検討。
- [ ] カンバン: ステータスの並べ替え、タッチでのドラッグ。
- [ ] ビューアの初回表示（一時リンク取得→原寸取得）の短縮。
- [ ] Mac 版 v0.1.2 以降（頼まれたときだけ）。
- [ ] Dropbox の本番申請（連携ユーザーが 50 人に近づいたら）。

## リポジトリ外

- [ ] Tegaki（別アプリ）の maskable アイコンを Tehon と同じ絵の高さ 87% にそろえる。
