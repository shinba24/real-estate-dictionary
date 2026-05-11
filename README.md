# real-estate-dictionary

不動産・不動産投資を楽しく学べる学習アプリです。

## プロジェクト概要

- **不動産初心者向け**: 不動産の基本用語や仕組みを学べる
- **不動産中級者向け**: 不動産情報を効率よく得られる
- **ゲーム要素**: 簡単な不動産投資シミュレーションで楽しく学べる

## ターゲットユーザー

- 不動産を学び始めたばかりの人
- ある程度知識があり、投資シミュレーションをしてみたい人

## 技術スタック（予定）

- [Next.js](https://nextjs.org/)（App Router） + TypeScript
- [React](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Supabase](https://supabase.com/)（認証・データベース・ストレージ）
- [Vercel](https://vercel.com/)（デプロイ先）

## 主要機能（予定）

- 不動産用語辞典
- 不動産投資シミュレーター（ゲーム要素あり）
- 学習進捗トラッキング

## 開発方針

- 小さな単位でPRを出しながら進める
- まずは必要最低限の機能だけ動くMVPを作り、後から機能を追加していく

## ローカル開発の始め方

事前に [Node.js](https://nodejs.org/)（推奨: v20 以上）をインストールしておいてください。

1. 依存パッケージをインストール

   ```bash
   npm install
   ```

2. 開発サーバーを起動

   ```bash
   npm run dev
   ```

3. ブラウザで [http://localhost:3000](http://localhost:3000) を開きます。

### その他のコマンド

| コマンド | 内容 |
| --- | --- |
| `npm run build` | 本番ビルドを作成 |
| `npm run start` | ビルド済みアプリを起動 |
| `npm run lint` | ESLint を実行 |
