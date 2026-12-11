# aws-samples/sitewise-data-ingestion-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sitewise-data-ingestion-demo](https://github.com/aws-samples/sitewise-data-ingestion-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sitewise-data-ingestion-demo/blob/main/README.md)
- README blob SHA: 6a303441d3ecf220863482b8566d2938f3f832d9
- README bytes captured: 18177
- README truncated at capture limit: False
- Repository ID: 321833885
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project provides a demonstration of up to 10,000 industrial assets, each with four tags, that can flow data through AWS IoT SiteWise and into a data lake built across Amazon S3 and Amazon Timestream.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:31:47+00:00

### Short excerpt (up to 300 words)

> The below descriptions are To begin, you must A data generator utility

### README headings

- Sitewise and Data Ingestion Demo with CDK: Monitoring Up to 10,000 Industrial Assets with 40,000 Tags for Just Dollars Per Day
- Basic Usage
- Initialize app with existing WindFarm stacks
- Deploy stacks for AWS IoT SiteWise Asset Models and Assets,
- Deploy a stack for a data lake and data ingestion pipeline.
- Start generating data
- Architecture
- Example Run: 525 Turbines
- Getting Started
- Summary of Key Services Used
- Cloud Development Kit Application
- Available Cloudformation Stacks
- AssetModelStack
- WindFarmAssetModel
- TurbineAssetModel
- WindFarmStack
- DataLakeStack
- Utilities
- Data Generator
- WindFarm Stack Manager
- Add five additional WindFarmStacks
- Remove five WindFarmStacks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary of Key Services Used

> The below descriptions are

### Getting started and usage: Getting Started

> To begin, you must

### Architecture and design: Architecture

> A data generator utility

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 60,754 |
| JavaScript | 10,182 |
| Shell | 588 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-cloudformation, @aws-cdk/aws-iam, @aws-cdk/aws-iot, @aws-cdk/aws-iotsitewise, @aws-cdk/aws-kinesis, @aws-cdk/aws-kinesisfirehose, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-logs, @aws-cdk/aws-s3, @aws-cdk/aws-timestream, @aws-cdk/core, @aws-cdk/custom-resources, @types/aws-lambda, @types/jest, @types/lodash, @types/node, aws-cdk, jest
- misc/asset-map-builder/package.json (capture: captured) — dependency clues: aws-sdk, lodash, ora, typescript, uuid
- misc/cleanup/package.json (capture: captured) — dependency clues: aws-sdk, lodash, ora, typescript, uuid
- misc/data-generator/package.json (capture: captured) — dependency clues: aws-sdk, lodash, ora, typescript, uuid
- misc/windfarm-stack-manager/package.json (capture: captured) — dependency clues: aws-sdk, lodash, ora, typescript, uuid, yargs
- lib/lambda/functions/asset-mapper/package.json (capture: captured) — dependency clues: aws-sdk, lodash

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 22
- Forks at capture: 8
- Last updated: 2026-07-04T06:03:10Z
- Last pushed: 2023-10-17T02:59:45Z
- Topics: aws, iot, sitewise

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sitewise-data-ingestion-demo)
- [README](https://github.com/aws-samples/sitewise-data-ingestion-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sitewise-data-ingestion-demo/issues)
- [Releases](https://github.com/aws-samples/sitewise-data-ingestion-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
