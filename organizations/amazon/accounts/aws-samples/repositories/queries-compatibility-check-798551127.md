# aws-samples/queries-compatibility-check

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/queries-compatibility-check](https://github.com/aws-samples/queries-compatibility-check)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/queries-compatibility-check/blob/main/README.md)
- README blob SHA: 5084a4692c2c646239924cb74319ed5858a10a5e
- README bytes captured: 5421
- README truncated at capture limit: False
- Repository ID: 798551127
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:01:05+00:00

### Short excerpt (up to 300 words)

> cd infrastructure/query_validation/lambda_function/ mkdir -p cd infrastructure/query_validation/lambda_function/ mkdir -p 本项目在进行Aurora MySQL 5.7到8.0的业务SQL语句的语法兼容性检查时，将使用VPC traffic

### README headings

- queries-compatibility-check
- 架构图
- 部署文档
- 前提条件
- 部署步骤
- Install requirements for lambda layer
- Go back to folder queries-compatibility-check/
- Go back to folder queries-compatibility-check/
- Example: cdk deploy -c env=dt \
- -c vpc=vpc-0b217a017fa41dedb
- -c private_subnets=subnet-0dadd45276ef33efc,subnet-01ab09023c8403e03\
- -c public_subnets=subnet-090b3b480c87e8c56
- -c keypair=dt-deploy
- 接口使用说明
- 启动检查任务接口：POST
- Legal
- dnspython (https://www.dnspython.org/)
- pymysql (https://pypi.org/project/pymysql/)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install requirements for lambda layer

> cd infrastructure/query_validation/lambda_function/ mkdir -p

### Technology and requirements: Install requirements for lambda layer

> cd infrastructure/query_validation/lambda_function/ mkdir -p

### Limitations and security: queries-compatibility-check

> 本项目在进行Aurora MySQL 5.7到8.0的业务SQL语句的语法兼容性检查时，将使用VPC traffic

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 109,671 |
| Shell | 3,051 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- agent/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2025-02-24T02:01:44Z
- Last pushed: 2026-04-13T18:26:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/queries-compatibility-check)
- [README](https://github.com/aws-samples/queries-compatibility-check/blob/main/README.md)
- [Issues](https://github.com/aws-samples/queries-compatibility-check/issues)
- [Releases](https://github.com/aws-samples/queries-compatibility-check/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
