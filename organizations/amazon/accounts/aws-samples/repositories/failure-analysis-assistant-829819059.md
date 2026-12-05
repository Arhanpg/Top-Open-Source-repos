# aws-samples/failure-analysis-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/failure-analysis-assistant](https://github.com/aws-samples/failure-analysis-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/failure-analysis-assistant/blob/main/README.md)
- README blob SHA: 5fbb8af8b1c7a6049e8a6756045fa9a52ed6f9d3
- README bytes captured: 27103
- README truncated at capture limit: False
- Repository ID: 829819059
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Failure Analysis Assistant (FA2) is a sample that supports failure analysis when a failure occurs using LLM in Amazon Bedrock. It was shown as an exhibition demo for AWS Summit Japan 2024.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:45:53+00:00

### Short excerpt (up to 300 words)

> 既存ワークロードの範囲は、既に実装されているという前提です。 本サンプルは、CloudWatch Logs にログが出力されていれば、お試しいただけます。 See CONTRIBUTING for more

### README headings

- Failure Analysis Assistant (FA2)
- Branches
- Architecture & Workflow
- ReACTエージェントの詳細な動作
- 前提条件
- How to Deploy
- Slack App の登録
- パラメータ設定
- パラメータの説明
- プロンプトの変更
- CDK デプロイ
- [オプション] ナレッジベースへのデータ同期
- Slack App の設定
- [オプション]障害分析支援機能を slash command で動かすための Slack App の設定
- テスト
- 障害分析支援
- リソースの削除
- 注意事項
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture & Workflow

> 既存ワークロードの範囲は、既に実装されているという前提です。 本サンプルは、CloudWatch Logs にログが出力されていれば、お試しいただけます。

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 322,233 |
| JavaScript | 354 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, eslint, globals, husky, lint-staged, prettier, source-map-support, ts-node, typescript, typescript-eslint
- lambda/lib/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-athena, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-dynamodb, @aws-sdk/client-guardduty, @aws-sdk/client-lambda, @aws-sdk/client-securityhub, @aws-sdk/client-xray, @aws-sdk/lib-dynamodb, @aws-sdk/types, @slack/types, @slack/web-api, @sparticuz/chromium, @types/aws-lambda, @types/lodash, @types/node, @types/tough-cookie
- lambda/functions/custom-resource-for-pgvector/package.json (capture: captured) — dependency clues: @aws-sdk/types, @types/aws-lambda, @types/node, @types/tough-cookie, postgrejs
- lambda/functions/fa2-lambda/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/parameters, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/uuid, aws-lambda, uuid
- lambda/functions/findings-report/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/parameters, @types/aws-lambda, @types/node, aws-lambda, p-limit
- lambda/functions/metrics-insight/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/parameters, @types/aws-lambda, @types/node, aws-lambda

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 38
- Forks at capture: 9
- Last updated: 2026-06-25T12:29:34Z
- Last pushed: 2026-04-08T05:09:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/failure-analysis-assistant)
- [README](https://github.com/aws-samples/failure-analysis-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/failure-analysis-assistant/issues)
- [Releases](https://github.com/aws-samples/failure-analysis-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
