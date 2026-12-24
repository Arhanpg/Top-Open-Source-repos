# aws-samples/amazon-cloudwatch-alarms-repeated-notification-cdk

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudwatch-alarms-repeated-notification-cdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:44:42+00:00

## Project purpose

Amazon CloudWatch Alarms is natively integrated with Amazon CloudWatch metrics. Many AWS services send metrics to CloudWatch, and AWS also offers many approaches that let you emit your applications’ metrics as custom metrics. CloudWatch Alarms let you monitor the metrics changes when crossing a static threshold or falling out of an anomaly detection band. Furthermore, it lets you monitor the calculated result of multiple alarms. Then, CloudWatch Alarms automatically initiate actions when its state changes between OK, ALARM, and INSUFFICIENT_DATA.

## Why this project is used

Amazon CloudWatch Alarms is natively integrated with Amazon CloudWatch metrics. Many AWS services send metrics to CloudWatch, and AWS also offers many approaches that let you emit your applications’ metrics as custom metrics. CloudWatch Alarms let you monitor the metrics changes when crossing a static threshold or falling out of an anomaly detection band. Furthermore, it lets you monitor the calculated result of multiple alarms. Then, CloudWatch Alarms automatically initiate actions when its state changes between OK, ALARM, and INSUFFICIENT_DATA.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-events, @aws-cdk/aws-events-targets, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-python, @aws-cdk/aws-logs, @aws-cdk/aws-resourcegroups, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/aws-stepfunctions, @aws-cdk/aws-stepfunctions-tasks, @aws-cdk/core, @types/node, aws-cdk, boto3, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/repeated_cloud_watch_alarm-stack.ts, lib/src/check_alarm_status_lambda/index.py, bin/repeated_cloud_watch_alarm.ts, jest.config.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudwatch-alarms-repeated-notification-cdk/blob/main/README.md
- README SHA: 89fb3eb62d4ff31504085f1afb0246d4e7b2cff7
- Manifests: package.json, lib/src/check_alarm_status_lambda/requirements.txt
- Sampled source files: lib/repeated_cloud_watch_alarm-stack.ts, lib/src/check_alarm_status_lambda/index.py, bin/repeated_cloud_watch_alarm.ts, jest.config.js
- Git tree state: captured
- Evidence fingerprint: 47ce1457e5cf574476d10d04d6f70f81a1e50e59e7f82a78b803e1607dce54a2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
