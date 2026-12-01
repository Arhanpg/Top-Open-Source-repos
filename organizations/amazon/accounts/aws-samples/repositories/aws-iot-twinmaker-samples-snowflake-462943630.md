# aws-samples/aws-iot-twinmaker-samples-snowflake

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-twinmaker-samples-snowflake](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake/blob/main/README.md)
- README blob SHA: 5360e65259b92ff5aec88b8026b1b8bce44208ed
- README bytes captured: 10927
- README truncated at capture limit: False
- Repository ID: 462943630
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T19:26:18+00:00

### Short excerpt (up to 300 words)

> This project contains two

### README headings

- Overview
- Snowflake Sync Connector: Migrating Snowflake Assets to IoT TwinMaker
- Summary
- Prerequisite
- Execute as stand-alone script
- where IoTTwinMakerHome is the directory where you checked out the code.
- To export the snowflake models and assets from iot snowflake to S3
- Execute as step function
- Deploy the module using CDK
- Sample execution screenshots
- Snowflake Data Connector: Make IoT TwinMaker connect to Snowflake
- Summary
- Connectors
- Prerequisite
- Deploy to your account
- Use the SAM CLI to build and test locally
- Fetch, tail, and filter Lambda function logs
- Cleanup
- Resources
- Use in Component Types
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project contains two

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 72,572 |
| CSS | 7,242 |
| TypeScript | 5,934 |
| JavaScript | 1,177 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/modules/snowflake/data-connector/lambda_connectors/requirements.txt (capture: captured) — dependency clues: boto3, botocore, cryptography, snowflake-connector-python
- src/modules/snowflake/sync-connector/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-events, @aws-cdk/aws-events-targets, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-python, @aws-cdk/aws-stepfunctions, @aws-cdk/aws-stepfunctions-tasks, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, ts-jest, ts-node, typescript
- src/modules/snowflake/sync-connector/sync-connector-lambda/requirements.txt (capture: captured) — dependency clues: boto3, snowflake-connector-python

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-01-22T00:24:05Z
- Last pushed: 2023-09-21T17:58:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake)
- [README](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake/issues)
- [Releases](https://github.com/aws-samples/aws-iot-twinmaker-samples-snowflake/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
