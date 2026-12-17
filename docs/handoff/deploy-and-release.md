# 公開・リリース手順

## ブラウザ版（Cloudflare Workers「tehon」）

- リポジトリに接続した Worker `tehon`（Workers Builds）が、main への push ごとに `npm run build` → `npx wrangler deploy` で公開する。GitHub Actions は使っていない。
- 公開 URL: https://tehon.pikoponpoko.workers.dev/ 、カスタムドメイン https://tehon.pikopon.net/ （PR #92）。
- PR ごとのプレビュービルドはユーザーが 2026-10-31 にオフにした（Builds → Previews）。PR に Cloudflare のチェックは付かない。
- 手元からデプロイする場合は `npx wrangler login` → `npx wrangler deploy`。
- Eagle 取り込みを試す場合だけ、Worker の Build 変数に `VITE_EAGLE_IMPORT=1`（本番では設定しない）。

## Dropbox アプリ「Tehon」

- App Console: https://www.dropbox.com/developers/apps （Scoped access・App folder）。
- 開発版（Development）のまま運用する（ユーザーの決定）。Dropbox は連携ユーザー 50 人未満だと本番審査をしない。開発版でも Settings → Development users → Enable additional users で 500 人まで。50 人に到達したら 2 週間以内に本番申請が必要。審査用ページは未作成。
- Redirect URI の一覧は [pitfalls.md](pitfalls.md#5-dropbox-の-redirect-uri)。新しい公開先を増やしたら必ず追加する（ユーザーが App Console で行う）。

## デスクトップ版（`desktop/`、Electron）

- `desktop/main.cjs` が `dist` のコピー（`desktop/web/`、`copy-web.cjs`）を `http://localhost:47615/` で配信して表示する。ポートは固定。
- Dropbox サインインは既定のブラウザで開き、ローカルサーバーが `?code` を受けてウィンドウに渡す（Google ログインが埋め込みブラウザで拒否されるため）。
- Windows: NSIS oneClick、`appId` `com.pikoponpoko.tehon` が同じなので旧版は自動でアンインストールされる。コード署名なし（SmartScreen の警告が出る）。成果物 `desktop/release/Tehon-Setup-<version>.exe`。
- Mac: universal dmg、`identity: null` と `afterPack: adhoc-sign.cjs` で `codesign -s -`（electron-builder 26 は `-` 非対応のため）。公証なしなので初回は「このまま開く」が必要。成果物 `Tehon-<version>-mac.dmg`。
- 設定の「アップデートを確認」は最新の GitHub Release と比較し、新しければダウンロードページへのリンクを出す。

### リリース手順（現在の運用）

GitHub Actions は使わない（`.github/workflows/desktop.yml` は `workflow_dispatch` のみ残している）。Windows 版はユーザーの Windows PC で次のように作る。

1. `desktop/package.json`（と `desktop/package-lock.json`）の `version` を上げる PR を出してマージ（例: PR #81 で 0.1.1 → 0.1.2）。
2. Windows PC で main を取得してビルド。

```sh
npm ci
npm run build
cd desktop
npm ci
npm run dist
```

3. `desktop/release/Tehon-Setup-<version>.exe` を Release `v<version>` として公開。

```sh
gh release create v<version> desktop/release/Tehon-Setup-<version>.exe --target main --title "Tehon <version>" --notes ""
```

- Mac 版は頼まれたときだけ。Mac で `npm run dist:mac`（v0.1.2 は Windows のみで、Mac は v0.1.1 が最新）。
- リリース一覧: https://github.com/pikoponpoko/tehon/releases

## Chrome 拡張（`extension/`）

- ストア版: https://chromewebstore.google.com/detail/tehon/pibcngpbpbihokommgadkihphepkdnho （ID `pibcngpbpbihokommgadkihphepkdnho`、2026-11-05 承認・公開）。デベロッパー アカウントは非トレーダー（Non-trader）。
- 手動読み込み版は `extension/manifest.json` の `key` で ID `aabpfpgbpdpopcfckkcdhcfciihlpkji` に固定（秘密鍵は保存していない。.crx を作らないので不要）。
- ストア提出用 zip: `npm run extension:store` → `dist-extension/tehon-store.zip`（`key` を外す）。審査で求められたら `NO_RECORD=1 npm run extension:store` で録画機能を外す。
- 試用 zip（手動読み込み用）は `extension/` をそのまま zip にすればよい。
- 版を上げるときは `extension/manifest.json` の `version` を上げ、ストアに再提出する。
- 掲載文・権限の説明: [store-listing.md](store-listing.md)。画像: `store-assets/`。画像の作り直しは `sh scripts/extension-icons.sh`（ffmpeg が必要、`desktop/icon-mac.png` から生成）。
- プライバシーポリシー: `public/privacy.html`。ストアに書く URL は `/privacy`（`/privacy.html` は `/privacy` へリダイレクトされる）。
- 一度目の審査（2026-11-01）は「ポリシーのリンク先にポリシーがない」で却下された（ページ公開前だったため）。
