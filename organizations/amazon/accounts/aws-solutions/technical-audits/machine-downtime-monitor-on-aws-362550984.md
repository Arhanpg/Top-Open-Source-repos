# aws-solutions/machine-downtime-monitor-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/machine-downtime-monitor-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:01:30+00:00

## Project purpose

**🚀 Solution Landing Page** | **🚧 Feature request** | **🐛 Bug Report**

## Why this project is used

Machine Downtime Monitor on AWS is a self-service, cloud solution that customers can utilize to monitor their machines for breakdowns on factory floors. The solution connects to machines on a factory floor via the OPC-DA protocol and provides a near real-time view of machines statuses across lines and factories. The solution deploys Amazon Kinesis stream and provides a flexible model to configure how machine data should be interpreted, based on customers’ needs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell, CSS, HTML, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/ui-react, @aws-cdk/assert, @aws-cdk/aws-appsync, @aws-cdk/aws-glue, @aws-cdk/aws-quicksight, @aws-cdk/core, @aws-solutions-constructs/aws-cloudfront-s3, @aws-solutions-constructs/aws-dynamodb-stream-lambda, @aws-solutions-constructs/aws-kinesisstreams-kinesisfirehose-s3, @aws-solutions-constructs/aws-kinesisstreams-lambda, @aws-solutions-constructs/core, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/chart.js, @types/jest, @types/node, @types/react, @types/react-bootstrap, @types/react-dom, @types/react-router-dom, @types/uuid, aws-amplify, aws-appsync, aws-cdk, aws-sdk, axios, axios-mock-adapter, bootstrap, bootstrap-icons, chart.js, es6-promise, graphql, graphql-tag, isomorphic-fetch, jest, moment, react, react-bootstrap, react-dom, react-router-dom, react-scripts, ts-jest, ts-node, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/lambda/filter-kinesis-stream/index.ts, source/lambda/solution-helper/index.ts, source/lambda/update-filter-function/index.ts, source/cdk-infrastructure/lib/bi-reporting/bi-reporting-construct.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/machine-downtime-monitor-on-aws/blob/main/README.md
- README SHA: caa32109fbda7349df874198ca57c857e43f5465
- Manifests: source/cdk-infrastructure/package.json, source/web-ui/package.json, source/lambda/data-sources/package.json, source/lambda/filter-kinesis-stream/package.json, source/lambda/solution-helper/package.json, source/lambda/update-filter-function/package.json
- Sampled source files: source/lambda/filter-kinesis-stream/index.ts, source/lambda/solution-helper/index.ts, source/lambda/update-filter-function/index.ts, source/cdk-infrastructure/lib/bi-reporting/bi-reporting-construct.ts
- Git tree state: captured
- Evidence fingerprint: 0451d8b126ed6eb73d1c8e0e3047673465992194f2c418853bc83bafae168a5b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
