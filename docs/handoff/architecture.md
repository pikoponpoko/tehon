# 構成とデータ

## 全体

- Vite + TypeScript（UI は主に素の JS: `src/main.js`）の静的サイト。サーバーなしでブラウザから Dropbox API に直接接続する。
- Cloudflare Workers「tehon」が `dist` を静的配信し、`worker.js` が `/api/*` と `/share` だけを処理する。
- PWA（`public/manifest.webmanifest`、`public/sw.js`）。スマホはホーム画面にインストール可能。Android は共有メニュー（share_target）から保存できる。iPhone は共有非対応。
- 未接続時は初期画面が空。デモデータは `?demo` のときだけ。

## Dropbox

- App folder 型・OAuth 2 PKCE（App key のみ、シークレットなし）。App key `x7ap0g0pau1irkc` は `src/config.ts` に記載（`VITE_DROPBOX_APP_KEY` で上書き可）。
- スコープ: `files.metadata.read`、`files.content.read`、`files.content.write`。
- ライブラリの実体は Dropbox の `/アプリ/Tehon/`。トップレベルのフォルダ（`reference`、`idea` など）が「ライブラリ」として扱われる。
- アクセストークンは暗号化して IndexedDB `tehon` に保存。
- 外部での変更は `list_folder/longpoll` で検知して読み直す（PR #79）。画面に戻ったときも読み直す（PR #74）。

## Dropbox 内の管理データ（`/.tehon/`）

| パス | 内容 |
|---|---|
| `/.tehon/devices/<端末ID>.json` | 端末ごとの管理データ。全端末分を `updatedAt` でマージ。端末ごとに別ファイルなので同時編集でも競合しない |
| `/.tehon/devices/ext-<ID>.json` | ブラウザ拡張が書く分（同じ形式） |
| `/.tehon/eagle-manifest.json` | Eagle から移行したタグ等（パスがキー） |
| `/.tehon/eagle-sources.json` | Eagle の参照元 URL（`{パス: url}`） |
| `/.tehon/ogp/<URLハッシュ>.jpg` | URL カードのサムネイル（640px JPEG）キャッシュ |
| `/.tehon/inbox/<名前>.json` | 受け取り箱。Claude などが画像 URL と保存先だけを書き、Tehon が開かれたときに取り込んで JSON を削除する（PR #75） |

### 端末ファイルの形

```jsonc
{
  "items":   { "<fileId>": { "tags": [], "trashed": false, "favorite": false, "updatedAt": 0 } }, // 形を変えない（Soku Conte）
  "folders": { "<パス>": { "archived": true, "updatedAt": 0 } },          // アーカイブ（PR #62）
  "links":   { "<itemId>": { "folders": ["/x"], "updatedAt": 0 } },       // 複数フォルダにリンク表示（PR #72）
  "sources": { "<fileId>": { "url": "https://…", "updatedAt": 0 } },      // 参照元 URL（PR #70）
  "status":  { "<id>": { "s": "wip", "updatedAt": 0 } },                  // ステータス（PR #73）
  "statuses": { "list": [], "updatedAt": 0 }                              // ステータスの定義
}
```

- ゴミ箱に入れた日時（`trashedAt`）は、Dropbox モードでは items のエントリの `updatedAt` を使う（形を変えないため）。
- 受け取り箱の形式: `{"items":[{"url":"画像またはog:imageのあるページ","folder":"…","name":"任意","source":"出典ページ","tags":[]}]}`。取得できなかったものは URL 項目として残す。

## 端末内の保存

| 名前 | 種類 | 内容 |
|---|---|---|
| `tehon-cache2` | IndexedDB | サムネイル（ArrayBuffer）、テキスト冒頭 400 字、動画の静止画（`poster:<id>`）。rev が一致する間は再取得しない |
| `tehon` | IndexedDB | 暗号化したアクセストークン |
| `tehon-dbx-cache` | localStorage | 前回の Dropbox 一覧。起動時に即表示（PR #18） |
| `tehon-local-v1` / `tehon-local-arch` / `tehon-local-statuses` | localStorage | 未接続（ローカル）モードのデータ |
| `tehon-fold` | localStorage | サイドバーの折り畳み状態 |
| `tehon-bar` | localStorage | 上部ツールバーを畳んだ状態 |
| `tehon-lang` | localStorage | 言語（auto/ja/en） |
| `tehon-wheel` | localStorage | ビューアのホイール（nav/zoom） |
| `tehon-folder-q` | sessionStorage | `?folder=` をサインインをまたいで保持 |
| `tehon-app-v1` / `tehon-share` | Cache Storage | SW のアプリキャッシュ／共有の受け渡し |

## 起動の速さ

- 起動時に保存済みのサムネイル・テキスト・動画静止画を描画前にまとめて読む（最大 500ms、PR #30）。
- サムネイル取得は描画した全カードを画面上から順にキューに入れ、10 件×6 並列（IntersectionObserver は使わない）。
- 未対応の案: ビューア初回表示（一時リンク取得→原寸取得）の短縮。

## Worker（`worker.js`）

- `/api/ogp?url=`: 他サイトの HTML を読み og:image などを返す（ブラウザからは CORS で読めないため）。取れないサイト（Instagram 等）は文字カードのまま。
- `/share`: Android 共有の POST は SW が受ける。SW がまだ動いていないときにサーバーへ届いた分は保持できないため、`/` へリダイレクトしてアプリを開くだけ。
