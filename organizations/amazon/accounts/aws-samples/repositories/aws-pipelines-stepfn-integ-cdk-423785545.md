# aws-samples/aws-pipelines-stepfn-integ-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-pipelines-stepfn-integ-cdk](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk/blob/main/README.md)
- README blob SHA: 87793395e9f410db1ceb5b4b0520500662dc4c4d
- README bytes captured: 4713
- README truncated at capture limit: False
- Repository ID: 423785545
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:24:38+00:00

### Short excerpt (up to 300 words)

> npm i ### Generic CDK Pipeline npm i

### README headings

- CDK Pipeline integration with AWS Step Functions
- Architecture
- Steps to deploy the CDK Pipeline
- Configure aws named-profiles for dev and prod environments
- Add following snippet to cdk.json
- bootstrap dev(account=111111111111, region=us-west-2) environment for provisioning the pipeline:
- bootstrap prod(account=222222222222, region=us-west-2) environment for deploying CDK applications into using a pipeline in account 111111111111:
- Clone repository
- Install NodeJS dependencies
- Create AWS CodeCommit repository
- Note the repository url from the command output
- Create pipeline
- Re-initialize current git repository and push the code to the CodeCommit repository
- Set remote origin, use the CodeCommit repository url from the stack outputs of CdkPipelineStack
- Commit and Push code
- Provide the HTTPS credentials for the CodeCommit repository IAM user
- The pipeline should start executing. Monitor pipeline execution from the AWS Console for CodePipeline
- Add Integration Test stage - uncomment 'Integration Test stage' in the lib/cdk-pipeline.ts
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install NodeJS dependencies

> npm i

### Architecture and design: Architecture

> ### Generic CDK Pipeline

### Technology and requirements: Install NodeJS dependencies

> npm i

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 18,972 |
| Python | 3,877 |
| JavaScript | 1,176 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-cloudwatch, @aws-cdk/aws-cloudwatch-actions, @aws-cdk/aws-codebuild, @aws-cdk/aws-codecommit, @aws-cdk/aws-codepipeline-actions, @aws-cdk/aws-kinesis, @aws-cdk/aws-kinesisanalytics, @aws-cdk/aws-kinesisfirehose, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-s3, @aws-cdk/aws-s3-deployment, @aws-cdk/aws-stepfunctions, @aws-cdk/aws-stepfunctions-tasks, @aws-cdk/core, @aws-cdk/pipelines, @types/jest, @types/node, @types/uuid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-02-04T22:09:21Z
- Last pushed: 2021-11-13T17:51:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk)
- [README](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk/issues)
- [Releases](https://github.com/aws-samples/aws-pipelines-stepfn-integ-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
