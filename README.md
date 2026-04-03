# Astro + Decap CMS + Netlify 学習用ブログ

最小構成で、次の 3 つを一緒に試せるようにしてあります。

- Astro で静的サイトを作る
- Decap CMS で Markdown 記事を更新する
- Netlify で公開する

## 画面

- `/blog/` 記事一覧ページ
- `/blog/[slug]/` 記事詳細ページ
- `/admin/` Decap CMS 管理画面

## ローカル起動

```bash
npm install
npm run dev
```

## ファイルの見どころ

- `src/content/blog/*.md`: 記事データ
- `src/content.config.ts`: 記事の型定義
- `src/pages/blog/index.astro`: 一覧ページ
- `src/pages/blog/[slug].astro`: 詳細ページ
- `public/admin/config.yml`: Decap CMS の設定
- `netlify.toml`: Netlify のビルド設定

## Netlify で使うとき

1. このプロジェクトを GitHub などに push
2. Netlify でリポジトリを接続
3. Netlify の Identity を有効化
4. Identity の Registration を `Invite only` にする
5. Identity の Services で `Git Gateway` を有効化
6. `/admin/` にアクセスして記事を編集

`public/admin/config.yml` の `branch` と `site_url` は、実際の環境に合わせて変えてください。
