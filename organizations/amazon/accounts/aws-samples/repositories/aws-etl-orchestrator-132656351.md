# aws-samples/aws-etl-orchestrator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-etl-orchestrator](https://github.com/aws-samples/aws-etl-orchestrator)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-etl-orchestrator/blob/master/README.md)
- README blob SHA: 368719ea4c5014d02b717f58aafde2db4295e355
- README bytes captured: 32600
- README truncated at capture limit: False
- Repository ID: 132656351
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless architecture for orchestrating ETL jobs in arbitrarily-complex workflows using AWS Step Functions and AWS Lambda. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T15:04:01+00:00

### Short excerpt (up to 300 words)

> Table of Contents ================= Let’s see how we For our example, we'll

### README headings

- Introduction
- The challenge of orchestrating an ETL workflow
- Example ETL workflow requirements
- The ETL orchestration architecture and events
- Modeling the ETL orchestration workflow in AWS Step Functions
- AWS CloudFormation templates
- Handling failed ETL jobs
- Preparing your development environment
- Configuring the project
- cloudformation/gluerunner-lambda-params.json
- Parameters:
- cloudformation/athenarunner-lambda-params.json
- Parameters:
- lambda/s3-deployment-descriptor.json
- Parameters:
- cloudformation/glue-resources-params.json
- Parameters:
- lambda/gluerunner/gluerunner-config.json
- Parameters:
- cloudformation/step-functions-resources-params.json
- Parameters:
- Build commands
- The `packagelambda` build command
- The `deploylambda` build command
- The `createstack` build command
- The `updatestack` build command
- The `deletestack` build command
- The `deploygluescripts` build command
- Putting it all together: Example usage of build commands
- AFTER PROJECT CONFIGURATION ###

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Table of Contents =================

### Architecture and design: The ETL orchestration architecture and events

> Let’s see how we

### Technology and requirements: Example ETL workflow requirements

> For our example, we'll

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 45,463 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/athenarunner/requirements.txt (capture: captured)
- lambda/gluerunner/requirements.txt (capture: captured)
- lambda/ons3objectcreated/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 347
- Forks at capture: 138
- Last updated: 2026-11-19T20:56:21Z
- Last pushed: 2024-03-29T11:39:00Z
- Topics: amazon-web-services, athena, aws, big-data, bigdata, elt, etl, extract, glue, lambda, load, orchestration, serverless, state-machine, stepfunctions, transform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-etl-orchestrator)
- [README](https://github.com/aws-samples/aws-etl-orchestrator/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-etl-orchestrator/issues)
- [Releases](https://github.com/aws-samples/aws-etl-orchestrator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
