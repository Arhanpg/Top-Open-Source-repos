# aws-samples/sample-sagemaker-agentic-analyst

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sagemaker-agentic-analyst](https://github.com/aws-samples/sample-sagemaker-agentic-analyst)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sagemaker-agentic-analyst/blob/main/README.md)
- README blob SHA: fcc529424bc11ee0d3dffc1cbe507495f3c73fd0
- README bytes captured: 8547
- README truncated at capture limit: False
- Repository ID: 1212029309
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A demo application that demonstrates how fine-grained access controls configured in SageMaker Unified Studio are transparently enforced on data access through AI agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:40:01+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Sample SageMaker Agentic Analyst
- 概要
- アーキテクチャ
- 前提条件
- セットアップ手順
- 運用上の制約
- S3アセットの作成方法
- サインアウト時の注意
- 初回ログインの必要性
- 外部S3バケットのデータレイクロケーション登録
- デモシナリオ
- データコンシューマー（営業分析）
- データプロデューサー（機密データアクセス）
- ドメイン管理者（セキュリティ監査）
- Subscription管理（エージェント経由）
- コスト
- ドキュメント
- 開発ガイド
- 設計ドキュメント（design/）
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 507,211 |
| Shell | 39,428 |
| Python | 5,899 |
| CSS | 3,947 |
| Dockerfile | 2,327 |
| JavaScript | 1,514 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: esbuild, lint-staged, oxfmt, oxlint, oxlint-tsgolint, simple-git-hooks
- apps/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/mixins-preview, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-cognito-identity-provider, @cdklabs/deploy-time-build, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, esbuild, jest, source-map-support, ts-jest, ts-node, typescript, zod
- apps/chat-agent/Dockerfile (capture: captured)
- apps/chat-agent/package.json (capture: captured) — dependency clues: @agentic-analyst/shared-types, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-sso-oidc, @aws/aurora-dsql-node-postgres-connector, @modelcontextprotocol/sdk, @strands-agents/sdk, @types/cors, @types/express, @types/node, cors, dotenv, express, typescript, zod
- apps/gateway-tools/package.json (capture: captured) — dependency clues: @agentic-analyst/datazone-auth, @agentic-analyst/shared-types, @aws-sdk/client-athena, @aws-sdk/client-cloudtrail, @aws-sdk/client-datazone, @aws-sdk/client-identitystore, @aws-sdk/client-s3, @aws-sdk/client-s3-control, @aws-sdk/client-sagemaker-runtime, @aws-sdk/client-sso-oidc, @types/aws-lambda, @types/node, typescript, vitest, zod
- apps/webapp/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 1
- Last updated: 2026-11-25T09:33:53Z
- Last pushed: 2026-12-04T23:07:35Z
- Topics: aws, aws-cdk, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sagemaker-agentic-analyst)
- [README](https://github.com/aws-samples/sample-sagemaker-agentic-analyst/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sagemaker-agentic-analyst/issues)
- [Releases](https://github.com/aws-samples/sample-sagemaker-agentic-analyst/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
