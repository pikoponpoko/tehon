# リポジトリ外にあるもの

## ユーザーの Windows PC（KAZUKI_G-GEAR）

- `C:\Users\pikop\tehon-ig-sync`: Instagram の保存済み投稿を Tehon の `reference` に取り込むスクリプトと、取り込み済みの記録。
  - 2026-11-20 に保存済み 339 投稿（1033 点）を取り込み、reference 全体を 18 フォルダに再分類し、雰囲気・線・画材・地域のタグを付けた。
  - 毎朝の自動取り込みはユーザーが不要と判断し、登録していない。再実行するときはこのフォルダの記録を見て重複を避ける。
- デスクトップ版（Windows）のビルドもこの PC で行う（[deploy-and-release.md](deploy-and-release.md)）。

## ユーザーの Dropbox

- `/アプリ/Tehon/`: ライブラリ本体（`reference`、`idea`、`アニメーション作家のねこちゃん` など）。管理データは `/.tehon/`（[architecture.md](architecture.md)）。
- 2026-10-30 に Eagle のライブラリから移行済み（フォルダ構成は Eagle のまま、タグは `eagle-manifest.json`）。元の Eagle ライブラリは `/Eagle/*.library`。

## 関連するユーザーのアプリ

| アプリ | 関係 |
|---|---|
| Soku Conte | 同じ Dropbox アプリで Tehon のフォルダ・タグを読む。約束は [pitfalls.md](pitfalls.md) |
| プリプロ名人（pikoponpoko/prepro-meijin） | 配色テーマの元（`docs/color-themes.json`、`js/theme.js`） |
| 尺取名人 | テーマ選択 UI（タイル一覧）の手本 |
| Tegaki | maskable アイコンの大きさを Tehon と同じ 87% にそろえる予定（未対応） |

## Claude のプロジェクト共有フォルダにあった資料

Claude（claude.ai のプロジェクト）の共有フォルダに置いていたもの。必要なものはこのリポジトリにコピー済みです。

- ストア掲載文 `store-listing.md` → [docs/handoff/store-listing.md](store-listing.md)
- ストア画像（スクリーンショット 4 枚、プロモーション 440×280・1400×560、ストアアイコン 128）→ `docs/handoff/store-assets/`
- 拡張の zip（`tehon-store-0.1.x.zip` 等）→ リポジトリから `npm run extension:store` で作り直せるのでコピーしていない
- 各機能のプレビュー画像（アーカイブ、重複、カンバン、リンク、選択バー、参照元 URL、取り消し、ビューアのボタンなど）→ 確認済みのもの。コピーしていない
- 試作版: https://claude.ai/artifact/BJM8TGu3tjNQL4fPpQbKSB 、技術調査: https://claude.ai/artifact/61Q7TZ2fbnEHMdSXgYegWV （claude.ai にサインインして閲覧）
