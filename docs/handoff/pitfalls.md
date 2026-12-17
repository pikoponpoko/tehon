# 触ると壊れる箇所・守るべき約束

## 1. Soku Conte との約束（2026-11-03 ユーザーのルール）

ユーザーの別アプリ Soku Conte が同じ Dropbox アプリ（App key `x7ap0g0pau1irkc`）で接続し、Tehon のデータを読みます。`作品名/背景/BG01_公園` のようなフォルダを作り、Dropbox のフォルダ ID で記憶して、フォルダ内の画像と「フォルダ名のタグが付いた画像」を読みます。

1. 端末ファイル `/.tehon/devices/*.json` の `items[fileId] = { tags, trashed, updatedAt }`（Tehon は `favorite` も書く）の形を変えない。どうしても変える場合はユーザーに伝え、Soku Conte 側も直す。トップレベルに新しいキーを足すのは問題ない（`folders`・`links`・`sources`・`status`・`statuses` はこの方法で追加済み）。
2. ファイル・フォルダの移動は Dropbox の move（`files/move_v2` / `files/move_batch_v2`）だけを使う。コピー＋削除はしない（ID が変わり Soku Conte が見失う）。
3. `?folder=id:xxx` / `?folder=/path` でフォルダを開く機能（PR #66）は Soku Conte からのリンクに使われる。

`src/dropbox.ts` の端末データ処理や、移動・名前変更の機能を変えるときは必ずこの 2 点を確認する。

## 2. 原本ファイルを変更しない

- タグ・お気に入り・ゴミ箱・ステータスなどは端末ファイルにだけ書く。Dropbox の原本は動かさない・消さない。
- 例外: txt・md の編集（読み込み後に他端末で更新されていたら上書きせず知らせる。Shift_JIS と 2MB 超は閲覧のみ）。重複削除（PR #77）は `files/delete_batch` で実際に削除し、取り消しは `files/restore`。
- 「ゴミ箱から削除」は items から外すだけで、Dropbox の削除は呼ばない（既存の仕様）。
- Dropbox モードでは「移動」を非表示（本物の Dropbox 移動が未実装のため）。実装するなら move_v2 で。

## 3. Service Worker と「更新」ボタン

- `public/sw.js` のキャッシュ名 `tehon-app-v1` と、`src/main.js` の「更新」ボタンが使うキャッシュ名（`caches.open("tehon-app-v1")`）は一致させる。片方だけ変えると更新が反映されない。
- `index.html` はキャッシュから出して裏で更新するため、新しい版は 2 回目の起動で反映される。
- 「更新」ボタン（PR #42）: 起動 3 秒後・復帰時・30 分ごとに公開中の `index.html` のスクリプト名を確認し、違えば SW キャッシュに入れてツールバーに「更新」を出す。押すと reload。
- Android の共有（share_target）: SW が `/share` を受けてキャッシュ `tehon-share` に置き、アプリが `?share` で「追加」ダイアログを出す。activate 時の古いキャッシュ削除で `tehon-share` を消さないこと。
- `/privacy` は SW がアプリ画面に差し替えない（PR #58）。ストアのプライバシーポリシー URL が壊れるため除外を外さない。

## 4. Cloudflare Worker

- `wrangler.toml` の `name = "tehon"` はリポジトリに接続した Worker 名と一致させる。
- `run_worker_first = ["/api/*", "/share"]`。`/api/ogp?url=` は他サイトの og:image を中継（SVG は拒否）。URL サムネイル・受け取り箱（inbox）の画像取得もこれを使う。
- CSP は `public/_headers`。YouTube・Vimeo 埋め込みのため `frame-src` が必要。iframe だけ `referrerpolicy=strict-origin-when-cross-origin`（`no-referrer` だと YouTube が再生を拒否）。Dropbox の変更検知に `notify.dropboxapi.com`（longpoll）が必要。

## 5. Dropbox の Redirect URI

`redirectUri = location.origin + "/"`。末尾の `/` まで完全一致が必要。

- `https://tehon.pikoponpoko.workers.dev/`、`https://tehon.pikopon.net/`
- `http://localhost:5173/`（開発。Vite のポートを変えない）
- `http://localhost:47615/`（デスクトップ版。ポート固定。変えると localStorage と Redirect URI が変わる）
- `https://aabpfpgbpdpopcfckkcdhcfciihlpkji.chromiumapp.org/`（拡張の手動読み込み版。`extension/manifest.json` の `key` で ID 固定）
- `https://pibcngpbpbihokommgadkihphepkdnho.chromiumapp.org/`（ストア版。登録済みか未確認 → todo.md）

## 6. i18n

- `src/i18n.js` の `L()` は日本語の文言そのものがキー。日本語を少しでも変えたら `EN` のキーも合わせて変える。
- ブラウザ言語が日本語以外なら英語。設定「言語」で 自動/日本語/English。
- 新しい UI 文言は必ず `L()` で包み、英訳を足す。

## 7. 配色

- 配色はユーザーの別アプリ「プリプロ名人」（pikoponpoko/prepro-meijin）のテーマを流用。定義の正はプリプロ名人の `js/theme.js` で、`docs/color-themes.json` から `scripts/import-themes.mjs` で `src/themes.json` を生成する。テーマを足すときはプリプロ名人側で足して作り直す。
- 色はパレット由来の CSS 変数だけを使う。テーマ選択 UI は「尺取名人」のタイル一覧に合わせる（文字の縁取りなし）。

## 8. Safari・表示まわりの過去の落とし穴

- サムネイルは IndexedDB `tehon-cache2` に ArrayBuffer で保存。Blob 保存は Safari で読めなくなった（PR #25）。
- サムネイル取得に IntersectionObserver を使わない。Safari が段組みの右列の位置を誤る（PR #27）。
- ウォーターフォールは CSS columns ではなく自前の列（`.mcol`）。columns は読み込み中に列の境目が動き、カードが消えて見えた（PR #28）。新しい順に左→右、カードは列を移らない。
- ピンチ後の指離しをダブルタップと誤判定しない（PR #39）。2 本指操作後の指離しはタップに数えない。縮小の下限は全体表示（PR #40）。
- 長押しで Android Chrome の画像・動画メニューを出さない（PR #89: `contextmenu` 抑止、`-webkit-touch-callout:none`、`-webkit-user-drag:none`）。マウスの右クリックは従来どおり。

## 9. Eagle 取り込み

- `VITE_EAGLE_IMPORT=1` のビルドと `npm run dev`、または `#eagle` のときだけ有効。本番に出さない。移行は 2026-10-30 に完了済みで、`src/eagle.ts` と `#eagle` 入口は削除候補。
- `/.tehon/eagle-manifest.json`（パスキー、files 856・urls 78）と `/.tehon/eagle-sources.json`（参照元 URL 227 件）はアプリが読み込み時に反映する。端末ファイルのデータが優先。これらは消さない。
