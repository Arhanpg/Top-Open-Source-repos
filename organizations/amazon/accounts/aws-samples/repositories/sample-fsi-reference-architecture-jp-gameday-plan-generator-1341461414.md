# aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator/blob/main/README.md)
- README blob SHA: 312ae4161c75d61d675f80725f7698b01a0f3288
- README bytes captured: 12199
- README truncated at capture limit: False
- Repository ID: 1341461414
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample web application that generates GameDay (incident-response exercise) plans and AWS FIS experiment templates from CloudFormation templates or architecture diagrams, enhanced by Amazon Bedrock, for improving the resilience of financial workloads in Japan on AWS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:34:51+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- GameDay Plan Generator
- 機能
- 動作要件
- セットアップ
- 実行方法
- 1. AWSデプロイ（本番 / 共有用）
- 2. ローカル Web GUI（開発 / お試し）
- または PORT=3001 npx tsx src/web/server.ts
- 3. CLI（バッチ / 自動化）
- 生成（AI強化はデフォルトで有効）
- AI強化を無効化（ルールベースのみ）
- オプション: 実施時間・参加者数・AIモデル・出力先
- デモモード
- AI強化（Bedrock連携）
- テスト
- プロジェクト構造
- ドキュメント
- Security
- 本格活用時のセキュリティ上の考慮点
- Security considerations for production use
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 547,198 |
| Dockerfile | 1,341 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @smithy/node-http-handler, @types/archiver, @types/express, @types/js-yaml, @types/multer, @types/node, archiver, commander, express, fast-check, handlebars, js-yaml, multer, tsx, typescript
- infra/package.json (capture: captured) — dependency clues: @aws-sdk/client-ssm, @types/aws-lambda, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, cognito-at-edge, constructs, esbuild, tsx, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-23T00:41:45Z
- Last pushed: 2026-11-12T00:40:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator)
- [README](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator/issues)
- [Releases](https://github.com/aws-samples/sample-fsi-reference-architecture-jp-gameday-plan-generator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
