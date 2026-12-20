# aws-solutions/quota-monitor-for-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/quota-monitor-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T22:57:07+00:00

## Project purpose

**Quota Monitor for AWS has been archived and will not be receiving any additional features or updates. We encourage customers to explore using AWS Service Quotas for proactive usage monitoring and automated management of your service quotas. Service Quotas Automatic Management provides a fully AWS-managed alternative that covers the most common quota monitoring and alerting needs without requiring customer-managed infrastructure.**

## Why this project is used

This solution leverages AWS Trusted Advisor and Service Quotas to monitor AWS resource usage and raise alerts.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-servicecatalogappregistry-alpha, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-events, @aws-sdk/client-dynamodb, @aws-sdk/client-dynamodb-streams, @aws-sdk/client-ec2, @aws-sdk/client-organizations, @aws-sdk/client-service-quotas, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @aws-sdk/client-support, @aws-sdk/lib-dynamodb, @types/jest, @types/node, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-sdk-client-mock, aws-sdk-client-mock-jest, cdk-nag, constructs, eslint, eslint-config-prettier, eslint-plugin-prettier, jest, prettier, ts-jest, ts-node, typescript, winston
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/lambda/utilsLayer/lib/index.ts, deployment/cdk-solution-helper/index.js, source/lambda/services/cwPoller/index.ts, source/lambda/services/deploymentManager/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/quota-monitor-for-aws/blob/main/README.md
- README SHA: f74c73b34b04516c55d57b4bfeb73a98ab8c30c7
- Manifests: package.json, deployment/cdk-solution-helper/package.json, source/resources/package.json, source/lambda/utilsLayer/package.json, source/lambda/services/cwPoller/package.json, source/lambda/services/deploymentManager/package.json
- Sampled source files: source/lambda/utilsLayer/lib/index.ts, deployment/cdk-solution-helper/index.js, source/lambda/services/cwPoller/index.ts, source/lambda/services/deploymentManager/index.ts
- Git tree state: captured
- Evidence fingerprint: d43fa0828fd279577799f3a4503849ff9eb117bde145cc0f9a01088657a99e1c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
