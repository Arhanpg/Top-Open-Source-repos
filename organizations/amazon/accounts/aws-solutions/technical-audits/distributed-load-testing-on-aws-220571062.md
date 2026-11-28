# aws-solutions/distributed-load-testing-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/distributed-load-testing-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:06:54+00:00

## Project purpose

Distributed Load Testing on AWS helps you automate performance testing of your software applications at scale to identify bottlenecks before you release your application. This solution simulates thousands of connected users generating HTTP requests at a sustained rate without the need to provision servers.

## Why this project is used

Distributed Load Testing on AWS automates performance testing at scale, demonstrating how systems behave under different load conditions and helping identify potential performance issues throughout their lifecycle.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, Python, Makefile, Dockerfile, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @amzn/dlt-common, @aws-lambda-powertools/logger, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-events, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-cognito-identity, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-devops-agent, @aws-sdk/client-dynamodb, @aws-sdk/client-ecs, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-scheduler, @aws-sdk/client-service-quotas, @aws-sdk/client-sfn, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @babel/preset-env, @babel/preset-typescript, @eslint/js, @rollup/rollup-linux-x64-gnu, @types/archiver, @types/aws-lambda, @types/aws4, @types/jest, @types/luxon, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitest/coverage-v8, archiver, aws-sdk-client-mock, aws4, axios, axios-mock-adapter, chalk, cognito-srp-helper, commander, cron-parser, esbuild, eslint, eslint-config-prettier, eslint-config-standard, eslint-plugin-cypress, eslint-plugin-header, eslint-plugin-import, eslint-plugin-jsdoc, eslint-plugin-node, eslint-plugin-prettier, eslint-plugin-react, globals, jest, jiti, luxon, memfs, nanoid, open, prettier, solution-utils, syncpack, ts-node, typescript, typescript-eslint, vitest, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/api-services/lib/agent-spaces/index.js, source/api-services/lib/integrations/aidevops/index.js, source/api-services/lib/investigations/index.js, source/api-services/lib/validation/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Regional Stack Version Compatibility: The hub stack validates that each regional (spoke) stack is running a compatible version before allowing a test to proceed. Two rules are enforced:
- Regional Stack Version Compatibility: 1. The regional stack version must be greater than or equal to the minimum compatible version declared in regional-compatibility.json.
- Regional Stack Version Compatibility: 2. The regional stack version must be less than or equal to the hub stack version. This enforces a hub-first upgrade order since the hub builds the regional CloudFormation template.
- Regional Stack Version Compatibility: If a test targets an incompatible region, the API rejects the request with a descriptive error and writes a failed test run to the history table so the failure is visible in the web console.
- Regional Stack Version Compatibility: **When to bump minimumCompatibleVersion**: Update the minimumCompatibleVersion field in regional-compatibility.json when a release introduces a change that requires redeployment of regional stacks. Examples include changes to the ECS task definition, the container image or load-test.sh entrypoint, ECS cluster configuration, networking resources, or
- Regional Stack Version Compatibility: **How to bump**: Edit regional-compatibility.json at the repo root and set minimumCompatibleVersion to the version that introduces the breaking change.
- Regional Stack Version Compatibility: "minimumCompatibleVersion": "4.3.0"
- Regional Stack Version Compatibility: **Upgrade order**: Always deploy the hub stack first (or simultaneously with regional stacks). The hub generates the regional CloudFormation template, so regional stacks deployed after a hub upgrade will use the latest template. Existing regional stacks must be redeployed to pick up the changes.

## Evidence and provenance

- README: https://github.com/aws-solutions/distributed-load-testing-on-aws/blob/main/README.md
- README SHA: 482c97bb37bf016094d6dbd1eb8d275546f83d6f
- Manifests: Makefile, package.json, source/package.json, source/api-services/package.json, source/cli/package.json, source/common/package.json
- Sampled source files: source/api-services/lib/agent-spaces/index.js, source/api-services/lib/integrations/aidevops/index.js, source/api-services/lib/investigations/index.js, source/api-services/lib/validation/index.ts
- Git tree state: captured
- Evidence fingerprint: aa17c9aac1c5ae55ebeaa424e09190fa78081ffc9fcc3cf10dcc665946c8f9cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
