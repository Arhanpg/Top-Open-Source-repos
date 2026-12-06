# aws-samples/opensearch-intelligent-search-jp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/opensearch-intelligent-search-jp](https://github.com/aws-samples/opensearch-intelligent-search-jp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/opensearch-intelligent-search-jp/blob/main/README.md)
- README blob SHA: 01b5fe9699848485820fe00156b7e45cbfc37d7f
- README bytes captured: 8773
- README truncated at capture limit: False
- Repository ID: 825754818
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample implementation of a generative AI–powered Japanese search system on OpenSearch, for developers who want to build and tune their own.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:51:29+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- opensearch-intelligent-search-jp
- アーキテクチャ
- デプロイ
- 前提条件
- デモアプリのデプロイ
- 1. 設定の確認
- 2. AWS リソースの作成 (cdk deploy)
- 3. サンプルデータ投入
- Option 1 (シェルスクリプトで実行)
- 4. フロント UI へアクセス
- Next Steps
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
| TypeScript | 47,524 |
| Python | 30,910 |
| JavaScript | 3,980 |
| Shell | 2,610 |
| CSS | 1,730 |
| Dockerfile | 495 |
| HTML | 381 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: eslint-config-prettier, prettier, prettier-plugin-organize-imports
- packages/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @aws-solutions-constructs/aws-cloudfront-s3, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, deploy-time-build, esbuild, jest, source-map-support, ts-jest, ts-node, typescript, upsert-slr
- packages/ui/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-cognito-identity, @aws-sdk/client-s3, @aws-sdk/credential-providers, @aws-sdk/s3-request-presigner, @radix-ui/react-select, @radix-ui/react-slot, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, aws-amplify, axios, class-variance-authority, clsx, eslint, eslint-plugin-react-hooks
- packages/cdk/ecs/ingest-data/Dockerfile (capture: captured)
- packages/cdk/ecs/ingest-data/requirements.txt (capture: captured) — dependency clues: boto3, docx2txt, langchain, opensearch-py, pypdf, python-pptx, unstructured
- packages/cdk/lambda/delete-opensearch-index/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, botocore, opensearch-py

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 31
- Forks at capture: 1
- Last updated: 2026-07-23T11:00:27Z
- Last pushed: 2026-04-09T08:47:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/opensearch-intelligent-search-jp)
- [README](https://github.com/aws-samples/opensearch-intelligent-search-jp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/opensearch-intelligent-search-jp/issues)
- [Releases](https://github.com/aws-samples/opensearch-intelligent-search-jp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
