# aws-samples/amazon-bedrock-automation-for-ad

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-automation-for-ad
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:53:41+00:00

## Project purpose

This repository contains CDK sample code which deploys a fully working demo of Amazon Bedrock Agents connecting to Microsoft Active Directory. You can use Bedrock Agents to ask questions about your users in Active Directory, the groups they belong to and compare how different users are configured.

## Why this project is used

Automate and troubleshoot AD using Amazon Bedrock Sample Code

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-directory-service-data, @aws-sdk/client-ssm, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/bedrock-agent-stack.ts, lib/managed-ad-stack.ts, lib/vpc-stack.ts, bin/automate-ad-bedrock.ts

## Setup and usage

- Usage: Before deploying the demo, you have to add access to the Anthropic Claude 3
- Usage: Sonnet foundation model in Amazon Bedrock following
- Usage: To deploy the demo, execute the following. It has been tested in the
- Usage: **us-east-1** region and will take around 25 mins to deploy. A password for the
- Usage: Admin user in the AWS Managed Microsoft AD directory will be generated and
- Usage: stored in AWS Secrets Manager. IAM resources which grant permissions will be
- Usage: created and we're skipping the stack level approvals through the
- Usage: --require-approval never parameter:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-automation-for-ad/blob/main/README.md
- README SHA: 09f7f7bca156dcd613363ddbd32d76eb7b52888e
- Manifests: package.json
- Sampled source files: lib/bedrock-agent-stack.ts, lib/managed-ad-stack.ts, lib/vpc-stack.ts, bin/automate-ad-bedrock.ts
- Git tree state: captured
- Evidence fingerprint: ec4d4b95ad2dec72d239bb2349239ef02c4ad6958b2f25c7406a726dbccc0b2d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
