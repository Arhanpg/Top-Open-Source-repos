# aws-samples/video-search-rust-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/video-search-rust-demo](https://github.com/aws-samples/video-search-rust-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/video-search-rust-demo/blob/main/README.md)
- README blob SHA: 23d601e94deb0de2a8ac8d38881f744d20a45387
- README bytes captured: 3336
- README truncated at capture limit: False
- Repository ID: 567528302
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repo is a sample video search app using AWS services.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:01:56+00:00

### Short excerpt (up to 300 words)

> Transcribing Video and generate $ npm i aws-cdk Rust 1.56.0 or higher See CONTRIBUTING for more

### README headings

- Video Search
- Features
- Requirements
- Screenshots
- Architecture
- Transcribe
- Generate Subtitle (VTT)
- Code Pipeline
- Demo App
- CDK
- install cdk
- bootstrap cdk
- if you want to use aws credential profile
- Deploy
- FFmpeg
- The binary must to commit and push codecommit repository
- build infra packages
- it depends rust packages, So you have to prepare rust environment.
- on packages/infra
- aws credential setup required.
- or use profile
- After deploying the stack, then the CodeCommit repo will be created.
- If you want to deploy this app, you have to push this repo to the CodeCommit repo.
- If you use
- Usage
- Search Engine
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Transcribing Video and generate

### Getting started and usage: install cdk

> $ npm i aws-cdk

### Technology and requirements: Requirements

> Rust 1.56.0 or higher

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 53,910 |
| TypeScript | 49,194 |
| HTML | 19,467 |
| Makefile | 1,182 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-cognito-identitypool-alpha, @aws/pdk, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @zkochan/js-yaml, aws-cdk-lib, cdk-nag, eslint, eslint-config-prettier, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, npm-check-updates, nx, prettier, projen, syncpack, ts-node
- packages/app/Cargo.toml (capture: captured) — dependency clues: actix-web, anyhow, askama, aws-config, aws-sdk-dynamodb, aws-sdk-lambda, aws-sdk-sqs, dotenv, env_logger, lambda-web, serde, serde_dynamo, serde_json, time
- packages/app/Makefile (capture: captured)
- packages/infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-cdk/aws-cognito-identitypool-alpha, @aws-prototyping-sdk/identity, @aws/pdk, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, eslint, eslint-config-prettier, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier
- packages/lambda/Cargo.toml (capture: captured) — dependency clues: anyhow, aws-config, aws-sdk-dynamodb, aws-sdk-lambda, aws-sdk-s3, aws-sdk-sns, aws-sdk-sqs, aws-sdk-transcribe, aws-sdk-translate, aws_lambda_events, chrono, dotenv, itertools, lambda_runtime, lindera-tantivy, remove_dir_all, serde, serde_dynamo, serde_json, tantivy
- packages/lambda/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 26
- Forks at capture: 5
- Last updated: 2026-05-01T16:33:44Z
- Last pushed: 2026-06-25T00:06:24Z
- Topics: aws, cdk, rust, serverless, video-search

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/video-search-rust-demo)
- [README](https://github.com/aws-samples/video-search-rust-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/video-search-rust-demo/issues)
- [Releases](https://github.com/aws-samples/video-search-rust-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
