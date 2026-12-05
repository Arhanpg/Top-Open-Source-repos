# aws-samples/industrial-platform-starter-kit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/industrial-platform-starter-kit](https://github.com/aws-samples/industrial-platform-starter-kit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/industrial-platform-starter-kit/blob/main/README.md)
- README blob SHA: b94e95d7d51d8a36ee6e1833addeaf62b703843d
- README bytes captured: 6334
- README truncated at capture limit: False
- Repository ID: 679728813
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

設備データ・日報データなど生産現場データを活用するためのデータ基盤を作成するスターターキット

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:56:47+00:00

### Short excerpt (up to 300 words)

> English doc coming soon. 生産現場のデータ活用をしようにも、「PoC で止まってしまい運用まで辿り着かない」「どう AWS 上で実現したら良いかわからない」「予算がタイトなためスモールスタートしたい」というケースはありませんか？このプロジェクトは、そんなお悩みを解決することを目的に作成された、産業用のデータプラットフォームを作成するサンプルプロジェクトです。お手持ちの設備データや画像データ、テキストデータ、RDB に蓄積されたデータを S3 へ収集し、活用できる状態にします。停電復旧後やネットワーク障害後のデータ再送処理は、エッジデバイス上にインストールされたAWS IoT Greengrassがカバーします。従量課金のため、予算がタイトなケースにおいても適用可能です。デプロイはAWS CDKにより自動化されているため、すぐに開始することができます。

### README headings

- 産業用データプラットフォーム　スターターキット
- 想定するユースケース
- 収集対象となるデータ
- アーキテクチャ
- 概要
- 詳細
- はじめかた
- 付録

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: 産業用データプラットフォーム　スターターキット

> English doc coming soon. 生産現場のデータ活用をしようにも、「PoC で止まってしまい運用まで辿り着かない」「どう AWS 上で実現したら良いかわからない」「予算がタイトなためスモールスタートしたい」というケースはありませんか？このプロジェクトは、そんなお悩みを解決することを目的に作成された、産業用のデータプラットフォームを作成するサンプルプロジェクトです。お手持ちの設備データや画像データ、テキストデータ、RDB に蓄積されたデータを S3 へ収集し、活用できる状態にします。停電復旧後やネットワーク障害後のデータ再送処理は、エッジデバイス上にインストールされたAWS IoT Greengrassがカバーします。従量課金のため、予算がタイトなケースにおいても適用可能です。デプロイはAWS CDKにより自動化されているため、すぐに開始することができます。

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 80,242 |
| Python | 77,353 |
| JavaScript | 3,959 |
| PowerShell | 1,511 |
| Shell | 1,189 |
| Liquid | 1,003 |
| Dockerfile | 167 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-glue-alpha, @aws-cdk/aws-lambda-python-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- components/file-watcher/requirements.txt (capture: captured) — dependency clues: awsiotsdk, cerberus, stream-manager, watchdog
- components/opc-archiver/requirements.txt (capture: captured) — dependency clues: awsiotsdk, cerberus, stream-manager, watchdog
- components/rdb-exporter/requirements.txt (capture: captured) — dependency clues: asyncio, awsiotsdk, cerberus, requests
- cdk/lambda/dummy_data_ingestor/requirements.txt (capture: captured) — dependency clues: psycopg2-binary, python-ulid
- cdk/lambda/gdk-publish/package.json (capture: captured) — dependency clues: @aws-sdk/client-codebuild, @aws-sdk/client-greengrassv2, @types/aws-lambda, @types/node, esbuild

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2025-12-11T10:47:26Z
- Last pushed: 2024-05-21T07:35:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/industrial-platform-starter-kit)
- [README](https://github.com/aws-samples/industrial-platform-starter-kit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/industrial-platform-starter-kit/issues)
- [Releases](https://github.com/aws-samples/industrial-platform-starter-kit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
