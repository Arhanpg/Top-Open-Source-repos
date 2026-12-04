# aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod/blob/main/README.md)
- README blob SHA: 126cde6c25afe7ce1cdcfca95ada498165462154
- README bytes captured: 4569
- README truncated at capture limit: False
- Repository ID: 404332287
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Step Function to run a Glue Job to pull data into a staging table, push it onto prod and then clear staging.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:21:46+00:00

### Short excerpt (up to 300 words)

> Use pip 21 for

### README headings

- CloudFormation Template: Glue Job to Pull Data from Staging to Prod
- Quick Start
- Common Commands
- Update Stack
- Delete Stack
- Validate Stack
- Troubleshooting
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> Use pip 21 for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,479 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyMySQL, boto3
- lambdas/deleteProdTableData/requirements.txt (capture: captured) — dependency clues: pymysql
- lambdas/deleteStagingTableData/requirements.txt (capture: captured) — dependency clues: pymysql
- lambdas/updateProdFromStagingTable/requirements.txt (capture: captured) — dependency clues: pymysql

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 3
- Forks at capture: 6
- Last updated: 2026-01-22T01:58:55Z
- Last pushed: 2024-05-21T19:45:32Z
- Topics: cloudformation

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod)
- [README](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod/issues)
- [Releases](https://github.com/aws-samples/cloudformation-glue-job-to-pull-data-from-staging-to-prod/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
