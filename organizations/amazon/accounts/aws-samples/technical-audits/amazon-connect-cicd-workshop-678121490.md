# aws-samples/amazon-connect-cicd-workshop

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-cicd-workshop
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:12:36+00:00

## Project purpose

This workshop will teach you how to implement a Continuous Integration and Continuous Delivery (CI/CD) process for a contact center built using AWS services. This solution has Multi-Region support, which can be tailored for Amazon Connect Global Resiliency

## Why this project is used

This workshop will teach you how to implement a Continuous Integration and Continuous Delivery (CI/CD) process for a contact center built using AWS services. This solution has Multi-Region support, which can be tailored for Amazon Connect Global Resiliency

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-logs, @aws-lambda-powertools/logger, @aws-lambda-powertools/metrics, @aws-lambda-powertools/tracer, @aws-sdk/client-codecommit, @aws-sdk/client-codepipeline, @aws-sdk/client-connect, @aws-sdk/client-lambda, @aws-sdk/client-lex-models-v2, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @aws-sdk/lib-storage, @middy/core, @types/aws-lambda, @types/aws-regions, @types/jest, @types/js-beautify, @types/node, @types/node-fetch, @types/prettier, @types/readable-stream, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, aws-regions, aws-xray-sdk-core, cdk-nag, constructs, crypto, eslint, fs-extra, install, jest, js-beautify, jszip, node-fetch, rmdir-cli, shelljs, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amzconnect-devops-pipelines/lib/pipeline-stack/lambdas/githubRouter/index.ts, amzconnect-lambdas/lib/lambda-stack/lambdas/callflowProvisioner/index.ts, amzconnect-lambdas/lib/lambda-stack/lambdas/mappingFunction/index.ts, amzconnect-devops-pipelines/lib/common/construct-factory.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: 1. If your solution uses multiple Lambda functions, then you will need to insert a Set contact attributes definition. This will move the mapping variables from the external memory space to the user memory space. This is required because the next Lambda function that runs will overwrite the external memory space. For the purposes of this Workshop, i
- Limitations: - ![[set-contact-attributes.png]](images/set-contact-attributes.png)
- Limitations: 1. ACME_customer_queue is a Customer queue flow that contains a Loop prompts definition. This definition does not support dynamic attributes so it's deployed with only a text prompt. In reality, you will add an audio prompt after the flow has been deployed.
- Limitations: 1. This solution only supports one AWS Region. The next version will include Multi-Region support. This is required for Amazon Connect Global Resiliency.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-cicd-workshop/blob/main/README.md
- README SHA: ddc9fcd4ee529d60478f0092fafb993ecaade96f
- Manifests: package.json, amzconnect-contact-flows/package.json, amzconnect-devops-pipelines/package.json, amzconnect-instance/package.json, amzconnect-lambdas/package.json, amzconnect-supporting-infra/package.json
- Sampled source files: amzconnect-devops-pipelines/lib/pipeline-stack/lambdas/githubRouter/index.ts, amzconnect-lambdas/lib/lambda-stack/lambdas/callflowProvisioner/index.ts, amzconnect-lambdas/lib/lambda-stack/lambdas/mappingFunction/index.ts, amzconnect-devops-pipelines/lib/common/construct-factory.ts
- Git tree state: captured
- Evidence fingerprint: 73ff83fcd5e31fdc61b7612b3187531227ab23f45f6e6242584fa650cd3fee65

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
