# schedule-calendar の開発の手引き

構成、予定の扱い方、開発と公開の手順をまとめた手引き。紹介は [README](../README.md) にある。

家族向けのシンプルなカレンダー・ダッシュボードです。日本の祝日や家族の予定がひと目で分かり、UI から予定の追加・編集・削除ができます。

同一コードベースから **2 つの独立したスタック**（家族共有用 / 個人用）を AWS 上にデプロイできる構成になっています。データはスタックごとに完全分離されます。

## 技術スタック

- **Frontend**: React (Vite), TypeScript, Tailwind CSS
- **Backend**: AWS AppSync (GraphQL), Amazon DynamoDB
- **日付処理**: date-fns, @holiday-jp/holiday_jp
- **Infrastructure**: AWS CDK v2 (TypeScript) - S3 + CloudFront + AppSync + DynamoDB
- **CI/CD**: GitHub Actions

## ディレクトリ構成

```text
├── src/
│   ├── components/
│   │   ├── CalendarGrid.tsx      # グリッド表示（日付クリックでモーダルを開く）
│   │   ├── CalendarHeader.tsx    # 年月表示 + ナビゲーション
│   │   └── EventModal.tsx        # 予定の追加・編集・削除モーダル
│   ├── data/
│   │   └── types.ts             # CalendarEvent 型定義
│   ├── hooks/
│   │   ├── useCalendar.ts       # 月ナビゲーション付きカスタムフック
│   │   └── useCalendarEvents.ts # AppSync CRUD + リアルタイム購読
│   ├── lib/
│   │   └── appsync.ts           # GraphQL クライアント + WebSocket 購読
│   └── utils/
│       └── calendar.ts          # 日付計算 + 祝日判定ロジック
├── infra/
│   ├── graphql/
│   │   └── schema.graphql       # GraphQL スキーマ
│   ├── resolvers/               # AppSync JS リゾルバー
│   │   ├── listEvents.js
│   │   ├── createEvent.js
│   │   ├── updateEvent.js
│   │   ├── deleteEvent.js
│   │   └── subscriptionPassthrough.js
│   ├── bin/infra.ts             # CDK エントリーポイント（Family / Personal の 2 スタック）
│   └── lib/calendar-stack.ts    # S3 + CloudFront + DynamoDB + AppSync スタック定義
├── .github/workflows/
│   └── deploy.yml               # GitHub Actions CI/CD
├── .env.local.sample            # 環境変数テンプレート
└── README_DEPLOY.md             # デプロイ手順書
```

## 予定の管理方法

カレンダーの日付セルをクリックするとモーダルが開きます。

- **追加**: 「＋ 予定を追加」ボタン → タイトル入力 + カラー選択 → 保存
- **編集**: 予定名の右の「編集」ボタン → 変更 → 保存
- **削除**: 編集フォームの「削除」ボタン

予定はリアルタイムで同期されます（家族の誰かが更新すると他の端末にも即反映）。

## ローカル開発

```bash
# 初回セットアップ
cp .env.local.sample .env.local
# .env.local の値を cdk deploy の出力に合わせて編集

npm install
npm run dev
```

## デプロイ

詳細は [README_DEPLOY.md](../README_DEPLOY.md) を参照。

`main` ブランチへの push で GitHub Actions が以下を自動実行します:

1. フロントエンドを家族用・個人用 2 種類ビルド (`dist-family/` / `dist-personal/`)
2. `FamilyCalendarStack` と `PersonalCalendarStack` の両方を CDK でデプロイ

それぞれが独立した S3/CloudFront/DynamoDB/AppSync を持つので、家族用と個人用のデータは完全に分離されます。

## カレンダーの特徴

- 日本のカレンダー慣習（日曜始まり、曜日: 日月火水木金土）
- 土曜: 青、日曜・祝日: 赤の色分け
- 当日セルのハイライト（黄色背景）
- holiday-jp による祝日自動判定・祝日名表示
- 予定ラベルの色付き表示（7色プリセット）
- 楽観的更新で操作が即時反映
- ヘッダーの年/月セレクトで任意の月にジャンプ（年は今年±1＋表示中の年）
- モバイルは左右スワイプで前後月に切り替え
- モバイル表示ではビューポート高（`100dvh`）に応じてセル高を自動調整
