# Tehon 引き継ぎ資料

2026-12-17 時点。Claude（claude.ai のプロジェクト）で進めていた開発を Google Antigravity に引き継ぐための資料です。プロジェクトのメモリ、PR #1〜#93 の内容、リポジトリの現状から作成しました。

| ファイル | 内容 |
|---|---|
| [user-rules.md](user-rules.md) | ユーザーの開発ルール、UI 文言・マニュアル文言のルール |
| [pitfalls.md](pitfalls.md) | 触ると壊れる箇所・守るべき約束 |
| [todo.md](todo.md) | 未完了・未確認の作業、今後の案 |
| [architecture.md](architecture.md) | データの保存場所と形式、キャッシュ、起動の仕組み |
| [features.md](features.md) | 機能ごとの仕様と決定事項（PR 番号つき） |
| [deploy-and-release.md](deploy-and-release.md) | Cloudflare・Dropbox アプリ・デスクトップ版・Chrome 拡張の公開手順 |
| [external-resources.md](external-resources.md) | リポジトリ外にあるもの（Windows PC のスクリプト、関連アプリ、資料） |
| [store-listing.md](store-listing.md) | Chrome ウェブストアの掲載文・権限の説明 |
| `store-assets/` | ストア用のスクリーンショット・プロモーション画像・アイコン |

## 現状

- 最新の main: PR #93（README の推敲）。オープン中の PR は #59（外部の方からの MIT License 提案、ユーザー判断待ち）のみ。
- ブラウザ版: https://tehon.pikoponpoko.workers.dev/ ・ https://tehon.pikopon.net/ （main への push で自動デプロイ）
- デスクトップ版: v0.1.2（Windows のみ。Mac は v0.1.1 まで）https://github.com/pikoponpoko/tehon/releases/latest
- Chrome 拡張: ストア公開済み（ID `pibcngpbpbihokommgadkihphepkdnho`）。リポジトリは v0.1.5
- Dropbox アプリ「Tehon」: 開発版のまま運用
