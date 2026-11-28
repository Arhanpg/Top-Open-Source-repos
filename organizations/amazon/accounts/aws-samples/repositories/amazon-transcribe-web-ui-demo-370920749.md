# aws-samples/amazon-transcribe-web-ui-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/amazon-transcribe-web-ui-demo](https://github.com/aws-samples/amazon-transcribe-web-ui-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/amazon-transcribe-web-ui-demo/blob/main/README.md)
- README blob SHA: 610517d26e7ef88bd15a31e58fbb12a1354d3837
- README bytes captured: 11356
- README truncated at capture limit: False
- Repository ID: 370920749
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This is a web application sample that uses Amazon Transcribe to convert uploaded audio files into text and send mail it via Amazon SES.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T18:11:07+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- 音声ファイルの文字起こしシステム
- 概要
- アーキテクチャ
- スクリーンショット
- 構築手順
- 0. 前提条件
- 1. API に対するアクセスを許可する IP レンジを設定します。
- cdk.json を編集
- 2. 文字起こしの結果を送信するメールの FROM アドレスを設定します。
- cdk.json を編集
- 3. CDK スタックを任意の環境にデプロイします。
- 4. Secrets Manager にシークレット情報を登録します。
- CLI から更新する場合
- 5. フロントエンドのアプリケーションが利用するモジュールライブラリをインストールします。
- 6. フロントエンドで利用する環境変数を設定します。
- transcribe-ui-frontend/frontend/.env.production を編集
- 7. フロントエンドのアプリケーションをビルドします。
- 8. フロントエンドに対するアクセスを許可する IP レンジを設定します。
- cdk.json を編集
- 9. CDK スタックを任意の環境にデプロイします。
- 10. デプロイ完了後、出力された URL にアクセスして動作確認します。
- 注意事項
- API 仕様
- `/transcribe`
- POST
- `/vocabularies`
- GET
- POST
- DELETE
- `/sign`

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 66,261 |
| JavaScript | 447 |
| HTML | 399 |
| CSS | 366 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- transcribe-ui-backend/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigateway, @aws-cdk/aws-apigatewayv2, @aws-cdk/aws-dynamodb, @aws-cdk/aws-events-targets, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-nodejs, @aws-cdk/aws-s3, @aws-cdk/aws-wafv2, @aws-cdk/core, @types/aws-lambda, @types/node, aws-cdk, aws-sdk, esbuild, iconv-lite, source-map-support, ts-jest, ts-node, typescript
- transcribe-ui-frontend/package.json (capture: captured) — dependency clues: @aws-cdk/aws-cloudfront, @aws-cdk/aws-iam, @aws-cdk/aws-s3, @aws-cdk/aws-s3-deployment, @aws-cdk/aws-waf, @aws-cdk/core, @types/node, aws-cdk, source-map-support, ts-jest, ts-node, typescript
- transcribe-ui-backend/lambda/package.json (capture: captured) — dependency clues: iconv-lite
- transcribe-ui-frontend/frontend/package.json (capture: captured) — dependency clues: @material-ui/icons, @types/evaporate, @types/js-md5, @types/react, @types/react-dom, @types/react-router-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-northstar, axios, axios-mock-server, core-js, eslint, eslint-config-google, eslint-config-prettier, eslint-plugin-react, eslint-plugin-react-hooks, evaporate, i18next, i18next-browser-languagedetector

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2023-01-27T23:12:25Z
- Last pushed: 2022-06-25T04:34:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/amazon-transcribe-web-ui-demo)
- [README](https://github.com/aws-samples/amazon-transcribe-web-ui-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/amazon-transcribe-web-ui-demo/issues)
- [Releases](https://github.com/aws-samples/amazon-transcribe-web-ui-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
