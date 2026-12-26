# aws/capability-insights-for-aws

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/capability-insights-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:21:44+00:00

## Project purpose

Deploy a regional availability dashboard into your own AWS account, powered by data from AWS Capabilities By Region.

## Why this project is used

Deploy a regional availability dashboard into your own AWS account, powered by data from AWS Capabilities By Region.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-athena, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudformation, @aws-sdk/client-dynamodb, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-organizations, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/client-sts, @aws-sdk/lib-dynamodb, @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/global-styles, @eslint/js, @react-router/dev, @react-router/node, @smithy/core, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @tsconfig/node-lts, @types/aws-lambda, @types/js-yaml, @types/node, @types/react, @types/react-dom, aws-cdk, aws-cdk-lib, aws-sdk-client-mock, constructs, eslint, eslint-config-prettier, isbot, js-yaml, jsdom, prettier, react, react-dom, react-router, typescript, typescript-eslint, vite, vite-tsconfig-paths, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/constructs/lib/index.ts, source/website/app/constants/app.ts, source/constructs/bin/app.ts, source/constructs/lib/stacks/capability-insights-stack.test.ts

## Setup and usage

- Installation: Capability Insights for AWS consists of a CloudFormation stack, Lambda function code, and a static website. You can deploy these using our automated script, which builds and deploys everything in one step. If your organization requires deploying with native AWS tooling only, you can download pre-built artifacts from our GitHub Releases and deploy t
- Automated Installation: In addition to the prerequisites above, you will need Node.js (includes npm and npx).
- Automated Installation: 1. Clone this repository:
- Automated Installation: git clone https://github.com/aws/capability-insights-for-aws.git
- Automated Installation: cd capability-insights-for-aws
- Automated Installation: 2. Create an S3 bucket for deployment assets with public access blocked. This bucket is used exclusively to store the Lambda code package during deployment. We recommend naming it capability-insights-assets- - .
- Automated Installation: 3. Install dependencies:
- Automated Installation: 4. Run the deploy script:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/capability-insights-for-aws/blob/main/README.md
- README SHA: a246f04650fa55e65807c4ae669baf395904e7a9
- Manifests: package.json, source/constructs/package.json, source/lambda/package.json, source/shared/package.json, source/website/package.json
- Sampled source files: source/constructs/lib/index.ts, source/website/app/constants/app.ts, source/constructs/bin/app.ts, source/constructs/lib/stacks/capability-insights-stack.test.ts
- Git tree state: captured
- Evidence fingerprint: 5ad2786956b93322c7e531a7138a465e28755c9ed752b43f46e59919e3d47f53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
