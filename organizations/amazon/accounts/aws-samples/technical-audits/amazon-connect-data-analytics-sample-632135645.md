# aws-samples/amazon-connect-data-analytics-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-data-analytics-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:22:12+00:00

## Project purpose

Amazon Connect Data Analytics Sample solution enables you to get started with enabling advanced, end-to-end reporting for Amazon Connect contact centre, by processing and querying a collection of data sources with different record structures. The sample solution leverage Amazon Connect with other AWS services to create a unified data repository, then drill down into the details by using Amazon Athena, and leverage Amazon QuickSight business intelligence service to easily create and publish analytical dashboards to your business owners. Amazon Connect Data Analytics Sample doesn't require any additional servers and/or databases, and keeps the operational cost as low as possible.

## Why this project is used

Amazon Connect Data Analytics Sample solution enables you to get started with enabling advanced, end-to-end reporting for Amazon Connect contact centre, by processing and querying a collection of data sources with different record structures. The sample solution leverage Amazon Connect with other AWS services to create a unified data repository, then drill down into the details by using Amazon Athena, and leverage Amazon QuickSight business intelligence service to easily create and publish analytical dashboards to your business owners. Amazon Connect Data Analytics Sample doesn't require any additional servers and/or databases, and keeps the operational cost as low as possible.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-athena, @aws-sdk/client-firehose, @aws-sdk/client-kinesis, @aws-sdk/client-s3, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, eslint, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk-stacks/lambdas/lib/CommonUtility.js, cdk-stacks/lambdas/lib/EFScoringUtil.js, cdk-stacks/lib/agent-events/ae-stack.ts, cdk-stacks/lib/cdk-backend-stack.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security mitigations: This project uses cdk-nag for security checks. You can run the following command to check for security issues:
- Security mitigations: We made a number of mitigations and people can adjust them to meet their own security requirements. Please search for
- Security mitigations: the following keywords in the code to find the mitigations: NagSuppressions.addResourceSuppressions
- Security mitigations: and NagSuppressions.addStackSuppressions.
- Known limitations: The Evaluation Forms stack does not handle deletes of submitted Evaluation Forms at the moment. Please take this into
- Known limitations: when implementing your reporting.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-data-analytics-sample/blob/main/README.md
- README SHA: 5539c537ce8efa899c9af26ca3168f1874c5f57a
- Manifests: cdk-stacks/package.json, cdk-stacks/lambdas/package.json
- Sampled source files: cdk-stacks/lambdas/lib/CommonUtility.js, cdk-stacks/lambdas/lib/EFScoringUtil.js, cdk-stacks/lib/agent-events/ae-stack.ts, cdk-stacks/lib/cdk-backend-stack.ts
- Git tree state: captured
- Evidence fingerprint: ab3d49ff37c8a34f1523ca3a8632d6b9a1ba2a419ee7eb11b5ee87e4f124de6b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
