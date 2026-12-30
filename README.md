# schedule-calendar

家族の予定を1つの画面で見て、その場で書きこめるカレンダーのWebアプリです。自宅で使うために作り、同じコードから家族用と個人用の2つを動かしています。

*A calendar web app for sharing family plans on one screen. The same code runs two separate calendars, one for the family and one personal. → [English README](README.en.md)*

## できること

- 日付を押して、予定を足す・直す・消す。予定は色を選んで色分けできる
- 誰かが書きこむと、ほかの端末の画面にもすぐ出る
- 日本の祝日を自動で表示する
- スマホでは、左右になぞると前後の月へ移る

## 使い方

AWS のアカウントと、[AWS CDK](https://docs.aws.amazon.com/cdk/) を使える環境が要ります。

1. [デプロイ手順](README_DEPLOY.md)のとおりに、AWS に置く
2. 出てきた接続先とキーを `.env.local` に書く（見本は `.env.local.sample`）
3. 手元で動かす

```bash
npm ci
npm run dev
```

## 開発における工夫など

- **サーバーを持たない:** 画面は S3 と CloudFront、予定は AppSync と DynamoDB に置き、使った分だけの料金で動く
- **データを混ぜない:** 家族用と個人用は、保存先も接続先も別々に作る。片方だけ消すこともできる
- **環境もコードで持つ:** AWS の設定は AWS CDK（TypeScript）で書き、同じ形をいつでも作り直せる

## 開発

React と TypeScript、Vite で書いています。Node.js 22.12 以上を使います。

```bash
npm run build   # 型の検査とビルド
```

| 場所 | 中身 |
|---|---|
| `src/components/` | カレンダーと、予定を書く画面 |
| `src/hooks/`・`src/lib/` | 予定の読み書きと、変更の受け取り |
| `infra/` | AWS の設定と、予定を読み書きする API |

`main` へのマージで、GitHub Actions が2つとも本番に公開します。

## 詳しい文書

- [開発の手引き](docs/development.md)：構成と、予定の扱い方
- [`README_DEPLOY.md`](README_DEPLOY.md)：AWS に置く手順
- [`CLAUDE.md`](CLAUDE.md)：Claude が守る決まり
