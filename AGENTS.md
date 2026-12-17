# AGENTS.md — Tehon

Dropbox を保存先にするリファレンス管理アプリ（Eagle に近い使い勝手）。ブラウザ版（PWA）が本体で、Electron のデスクトップ版（Windows・Mac）と Chrome 拡張があります。

このファイルは作業前に必ず読む要点です。詳細は [docs/handoff/](docs/handoff/README.md) にあります。

## 最初に読むもの

1. このファイル
2. [docs/handoff/user-rules.md](docs/handoff/user-rules.md) … ユーザーの開発ルール・UI 文言ルール（必ず守る）
3. [docs/handoff/pitfalls.md](docs/handoff/pitfalls.md) … 触ると壊れる箇所
4. [docs/handoff/todo.md](docs/handoff/todo.md) … 未完了・未確認の作業
5. 必要に応じて [architecture.md](docs/handoff/architecture.md)・[features.md](docs/handoff/features.md)・[deploy-and-release.md](docs/handoff/deploy-and-release.md)

## 応答と進め方（要約）

- ユーザーへの回答は常に日本語。
- ユーザーの許可なしにメール・メッセージ・DM を送らない。
- GitHub Actions は使わない（`desktop.yml` は手動実行のみ。デスクトップ版はユーザーの Windows PC でビルドする）。
- ブラウザ版を優先して更新する。デスクトップ版は安定してから。
- 見た目・UI 文言の変更は、プレビュー画像（実機に近い条件、日本語は Noto Sans JP など日本語字形）を見せて OK をもらってから main にマージする。
- それ以外の変更は、`npm run build` が通れば確認なしで main にマージしてよい。
- 更新のたびにお試し版のリンクを出す: https://tehon.pikoponpoko.workers.dev/ （カスタムドメイン https://tehon.pikopon.net/ ）。PWA のため新しい版は「2回目に開いたとき」に反映されるので、2回開くよう添える。
- 「OK」「y」は「マージしてよい・本番公開してよい」の意味。

## コマンド

```sh
npm install
npm run dev               # http://localhost:5173/（Dropbox の Redirect URI に登録済みのポート。変えない）
npm run build             # tsc --noEmit && vite build（マージ前に必ず通す）
npm run extension:store   # dist-extension/tehon-store.zip（ストア提出用）
cd desktop && npm install && npm start   # デスクトップ版（先に npm run build）
```

テストスイートはありません。`npm run build` の成功と、Playwright などでの実画面確認で検証します。

## 構成

| パス | 内容 |
|---|---|
| `src/main.js` | UI 全体（一覧・ビューア・サイドバー・設定・選択バー・カンバン等） |
| `src/dropbox.ts` | Dropbox API、端末ファイル（`/.tehon/devices/*.json`）の読み書き・マージ |
| `src/i18n.js` | 英語表示。`L("日本語")` で包み、`EN` に英訳を足す |
| `src/formats.js` | 対応形式（PDF/PSD/CLIP/RAW/フォント/音声/3D 等） |
| `src/themes.json` | 配色テーマ（プリプロ名人から生成、`scripts/import-themes.mjs`） |
| `src/eagle.ts` | Eagle 取り込み（移行済み・削除候補） |
| `worker.js` | Cloudflare Worker（`/api/ogp`、`/share`） |
| `public/sw.js` | Service Worker（PWA・Android 共有の受け口） |
| `public/_headers` | CSP などのセキュリティヘッダー |
| `desktop/` | Electron（`http://localhost:47615/` で dist を配信） |
| `extension/` | Chrome/Edge MV3 拡張（ビルド不要） |

## 絶対に守ること（詳細は pitfalls.md）

- `/.tehon/devices/*.json` の `items[fileId] = { tags, trashed, updatedAt, favorite }` の形を変えない（別アプリ Soku Conte が読む）。新しい情報はトップレベルに新しいキーを足す。
- Dropbox のファイル・フォルダの移動は `files/move_v2` / `move_batch_v2` だけを使う。コピー＋削除はしない（ID が変わる）。
- 原本ファイルは変更しない（例外は txt・md の編集のみ）。
- `public/sw.js` のキャッシュ名を変えたら `src/main.js` の「更新」ボタンのキャッシュ名も合わせる。
- 新しい UI 文言は `L()` で包み、`src/i18n.js` に英訳を足す。
- 配色はテーマのパレット変数だけを使う。ドロップシャドウ・ぼかしを勝手に足さない。
