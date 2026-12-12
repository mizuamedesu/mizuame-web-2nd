[サイト](https://mizuame.works/)

## 開発

`npm ci` で依存をインストールし、`npm run dev` で起動します。
`npm run build` は記事のリンクカード用データを取得してから、サイトを `dist/` に出力します。

## 手動で実行する処理

どちらも GitHub Actions から実行できます。ローカルでは Node.js 24 で以下のコマンドを使います。

- `node localize-images.js` は記事内の外部画像を `public/blog-content-img/` に保存し、Markdown の画像パスを書き換えます。
- `npm run generate-thumbnails` は `public/slides/` の PDF からサムネイルとページ数を生成します。初回のみ `npm install --prefix scripts --no-save pdf-to-img@7.0.2` を実行します。
