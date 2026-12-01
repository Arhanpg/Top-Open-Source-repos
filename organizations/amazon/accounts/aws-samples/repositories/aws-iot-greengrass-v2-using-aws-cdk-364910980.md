# aws-samples/aws-iot-greengrass-v2-using-aws-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-greengrass-v2-using-aws-cdk](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk/blob/main/README.md)
- README blob SHA: 7b42614e192020a541e838d57702d5701c48441c
- README bytes captured: 13551
- README truncated at capture limit: False
- Repository ID: 364910980
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

aws greengrass version2 based realtime data ingestion - all resources are created by aws cdk

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T18:24:03+00:00

### Short excerpt (up to 300 words)

> sh ./script/setup_initial.sh config/app-config-demo.json Thing Installer: provide Greengrass First of all, AWS

### README headings

- AWS IoT Greengrass OnBoarding and Data Logging using AWS CDK
- Solution Architecture
- CDK-Project Build & Deploy
- **Prerequisites**
- ***Configure AWS Credential***
- ***Check cdk project's default launch config***
- ***Set up deploy config***
- ***Install dependecies & Bootstrap***
- ***Pack IoT Greengrass components***
- ***Deploy stacks(1st provisioning: without Firehose to ES)***
- ***Deploy stacks(2nd provisioning: with Firehose to ES)***
- ***Destroy stacks***
- ***CDK Useful commands***
- How to install thing
- Generate `install-gg-config-[ProjectPrefix].json`
- Transfer a config file into target device and execute a script in target devices
- Install Greengrass
- 1. Update a unique thing name in ***install-gg-config-[ProjectPrefix].json***
- 2. Run the following commands
- Check greengrass system-service
- Check greengass log
- How to uninstall greengrass in the device
- trouble shooting
- How to check realtime data in Kibana
- How to update data-collector lambda

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: ***Install dependecies & Bootstrap***

> sh ./script/setup_initial.sh config/app-config-demo.json

### Architecture and design: Solution Architecture

> Thing Installer: provide Greengrass

### Technology and requirements: **Prerequisites**

> First of all, AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 55,009 |
| Python | 12,781 |
| Shell | 5,930 |
| JavaScript | 1,363 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-codebuild, @aws-cdk/aws-codecommit, @aws-cdk/aws-codepipeline, @aws-cdk/aws-codepipeline-actions, @aws-cdk/aws-dynamodb, @aws-cdk/aws-elasticsearch, @aws-cdk/aws-greengrassv2, @aws-cdk/aws-iot, @aws-cdk/aws-kinesisfirehose, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-s3, @aws-cdk/aws-s3-deployment, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/core, @aws-cdk/custom-resources, @types/jest, @types/node
- codes/component/logger_sample/src/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 20
- Forks at capture: 10
- Last updated: 2025-10-22T20:27:09Z
- Last pushed: 2024-08-15T09:35:26Z
- Topics: cdk, elasticsearch, greengrass, iot

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk)
- [README](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk/issues)
- [Releases](https://github.com/aws-samples/aws-iot-greengrass-v2-using-aws-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
