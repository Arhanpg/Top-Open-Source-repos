# aws-samples/isolated-sagemaker-environment-with-cdk-sample

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/isolated-sagemaker-environment-with-cdk-sample](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample/blob/main/README.md)
- README blob SHA: e9a9b88b0017a12bc2ec61f50df4b1cdfd6cb410
- README bytes captured: 2028
- README truncated at capture limit: False
- Repository ID: 699609810
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T13:24:22+00:00

### Short excerpt (up to 300 words)

> SageMaker Studio において、個々のユーザが独立した環境で学習ジョブを実行するための環境作成CDKのサンプルです。それぞれのユーザが使えるS3バケットや環境は分離され独立しているため、データの共有は行われません。 環境は下記のように作成されます SageMaker Studioおよび学習ジョブからのインターネットへの疎通禁止 CodeArtifact による pypi へのpipによるアクセス 最小権限を与えられた、SageMaker Studioドメインの UserProfile 各Userは、SageMaker Studio で学習ジョブを実行する最低限の権限としています。許可されていることのサマリは下記です 各UserProfile(Role)ごとに用意されたS3バケットへの読み書き 学習ジョブの実行によるモデルの作成と、そのS3への保存。 自分が実行した学習ジョブの停止 SageMakerStudio でのApp作成 (JupyterNotebookの実行のためのKernelGateway作成のため) 許可されていないことは例えば下記があります 推論エンドポイントの作成 SageMakerのデフォルトバケットへの読み書き

### README headings

- What's this
- how to deploy
- Operation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: What's this

> SageMaker Studio において、個々のユーザが独立した環境で学習ジョブを実行するための環境作成CDKのサンプルです。それぞれのユーザが使えるS3バケットや環境は分離され独立しているため、データの共有は行われません。 環境は下記のように作成されます SageMaker Studioおよび学習ジョブからのインターネットへの疎通禁止 CodeArtifact による pypi へのpipによるアクセス 最小権限を与えられた、SageMaker Studioドメインの UserProfile 各Userは、SageMaker Studio で学習ジョブを実行する最低限の権限としています。許可されていることのサマリは下記です 各UserProfile(Role)ごとに用意されたS3バケットへの読み書き 学習ジョブの実行によるモデルの作成と、そのS3への保存。 自分が実行した学習ジョブの停止 SageMakerStudio でのApp作成 (JupyterNotebookの実行のためのKernelGateway作成のため) 許可されていないことは例えば下記があります 推論エンドポイントの作成 SageMakerのデフォルトバケットへの読み書き

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 15,981 |
| TypeScript | 14,468 |
| JavaScript | 499 |
| Python | 427 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2023-10-03T01:21:09Z
- Last pushed: 2023-10-03T01:19:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample)
- [README](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample/blob/main/README.md)
- [Issues](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample/issues)
- [Releases](https://github.com/aws-samples/isolated-sagemaker-environment-with-cdk-sample/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
