# aws-samples/cognito-custom-authentication

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cognito-custom-authentication](https://github.com/aws-samples/cognito-custom-authentication)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cognito-custom-authentication/blob/main/README.md)
- README blob SHA: 4fd0bc0979b75c9eaf893914254ad752a2409c0e
- README bytes captured: 24500
- README truncated at capture limit: False
- Repository ID: 350971076
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:49:28+00:00

### Short excerpt (up to 300 words)

> 本実装サンプルのデプロイには以下のツール、設定が必要となります。 AWS アカウント https://aws.amazon.com/resources/create-account/ See CONTRIBUTING for more

### README headings

- Cognito Custom Authentication
- 概要
- アーキテクチャ
- Cognito トリガー
- 認証シーケンス
- 補足事項
- スクリーンショット
- 構築手順
- 0. Prerequisites
- 1. `email-mfa-backend` ディレクトリで、`sam build --use-container` コマンドを実行し Lambda 関数をビルドします。
- 2. `sam deploy --guided` コマンドを実行し AWS リソースをデプロイします。
- 3. 作成されるリソースの一覧が表示されるので、確認ののち、`y` を入力します。
- 4. デプロイが成功すると、Cognito の Client ID および User Pool ID が表示されますので、これらを控えておきます。
- 5. 次にフロントエンドの設定に移ります。`email-mfa-frontend` ディレクトリに移動し、`4.` で出力された値をもとに `.env` ファイルを設定します。
- 6. フロントエンド アプリケーションのデプロイに関する設定を行います。`amplify init` コマンドを実行し、Amplify CLI が利用する S3 バケットなど、基盤となるリソースをデプロイします。
- 7. `amplify hosting add` コマンドを使い、アプリケーションをデプロイするためのホスティングサービスとして、Amplify Console を追加します。
- 8. `amplify publish` コマンドを実行し、Amplify Console へアプリケーションをデプロイします。
- 9. Cognito へユーザーを作成し、上記の URL よりサインインします。AWS CLI から行う場合、以下のコマンドを実行することでユーザーの作成が可能です。
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: 0. Prerequisites

> 本実装サンプルのデプロイには以下のツール、設定が必要となります。 AWS アカウント https://aws.amazon.com/resources/create-account/

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 12,532 |
| Vue | 3,676 |
| JavaScript | 2,380 |
| HTML | 555 |
| Shell | 140 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- email-mfa-frontend/package.json (capture: captured) — dependency clues: @aws-amplify/api, @types/jest, @vue/cli-plugin-babel, @vue/cli-plugin-eslint, @vue/cli-plugin-router, @vue/cli-plugin-unit-jest, @vue/cli-service, @vue/eslint-config-standard, @vue/test-utils, aws-amplify, aws-amplify-vue, babel-eslint, core-js, element-ui, eslint, eslint-plugin-import, eslint-plugin-jest, eslint-plugin-node, eslint-plugin-promise, eslint-plugin-standard
- email-mfa-backend/tests/requirements.txt (capture: captured) — dependency clues: pytest, pytest-env
- email-mfa-backend/functions/triggers/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 3
- Last updated: 2024-04-09T03:35:14Z
- Last pushed: 2022-11-16T07:17:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cognito-custom-authentication)
- [README](https://github.com/aws-samples/cognito-custom-authentication/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cognito-custom-authentication/issues)
- [Releases](https://github.com/aws-samples/cognito-custom-authentication/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
