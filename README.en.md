# schedule-calendar

A calendar web app for seeing and editing family plans on one screen. I made it for use at home, and the same code runs two separate calendars: one for the family and one personal.

*[日本語の README](README.md)*

## Features

- Tap a date to add, edit, or delete an event, and give each one a color
- Changes appear on other devices right away
- Japanese public holidays are shown automatically
- On a phone, swipe left or right to change the month

The interface is in Japanese.

## Usage

You need an AWS account and an environment where you can use the [AWS CDK](https://docs.aws.amazon.com/cdk/).

1. Deploy to AWS by following the [deployment guide](README_DEPLOY.md) (in Japanese)
2. Put the endpoint and key it prints into `.env.local` (see `.env.local.sample`)
3. Run it locally

```bash
npm ci
npm run dev
```

## How it's built

- **No server to run:** the screen is served from S3 and CloudFront, and the events live in AppSync and DynamoDB, so you pay only for what you use
- **Data never mixes:** the family and personal calendars have separate storage and endpoints, and either one can be removed on its own
- **The environment is code:** the AWS setup is written with the AWS CDK in TypeScript, so it can be rebuilt at any time

## Development

Written in React and TypeScript with Vite. You need Node.js 22.12 or later.

```bash
npm run build   # type check and build
```

| Path | Contents |
|---|---|
| `src/components/` | The calendar and the event editor |
| `src/hooks/`, `src/lib/` | Reading and writing events, and receiving changes |
| `infra/` | The AWS setup and the API for events |

GitHub Actions publishes both calendars when changes are merged to `main`.

## Documentation (in Japanese)

- [Development guide](docs/development.md): how it is put together and how events work
- [`README_DEPLOY.md`](README_DEPLOY.md): how to deploy to AWS
- [`CLAUDE.md`](CLAUDE.md): the rules Claude follows
