# aws-samples/amazon-dynamodb-monitoring

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-dynamodb-monitoring
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:14:34+00:00

## Project purpose

Amazon DynamoDB Monitoring Tools including a sample cloudformation template for monitoring various types of DynamoDB tables, indices, global tables, streams, and related lambda functions.

## Why this project is used

Amazon DynamoDB Monitoring Tools including a sample cloudformation template for monitoring various types of DynamoDB tables, indices, global tables, streams, and related lambda functions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, retrying
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deploy_cf.sh, deploy_lambda.sh, dynamodb_alarms_cf/deploy.sh, dynamodb_alarms_cf/undeploy.sh

## Setup and usage

- Getting Started: These instructions will get you a copy of the project up and running in your AWS account. See deployment for notes on how to deploy the project on a live system.
- Getting Started: The cloudformation template will deploy a DynamoDB on-demand table, a DynamoDB provisioned throughput table, a GSI on each table, a set of reference cloudwatch alarms for monitoring the resources as well as an SNS topic for receiving these cloudwatch alarm notifications.
- Getting Started: There also is a lambda function which is responsible for gathering and publishing custom cloudwatch metrics.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-dynamodb-monitoring/blob/master/README.md
- README SHA: 9307cc42fcc20d9117149dafbb1d679b38fe37cf
- Manifests: Dockerfile, dynamodb_metrics_lambda/requirements.txt
- Sampled source files: deploy_cf.sh, deploy_lambda.sh, dynamodb_alarms_cf/deploy.sh, dynamodb_alarms_cf/undeploy.sh
- Git tree state: captured
- Evidence fingerprint: 5fe4ac7cd53a82abe68551eda7e5b0784a3ca6465da05a001402c7e2cbb16cc1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
