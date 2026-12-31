# awslabs/compliant-framework-for-federal-and-dod-workloads-in-aws-govcloud-us

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/compliant-framework-for-federal-and-dod-workloads-in-aws-govcloud-us
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:51:10+00:00

## Project purpose

The Compliant Framework for Federal and DoD Workloads in AWS GovCloud (US) solution enables you to quickly deploy a secure, scalable, multi-account environment in AWS GovCloud (US) based on AWS best practices. This solution is architected to follow the Defense Information Systems Agency (DISA) Cloud Computing (CC) Security Requirements Guide (SRG) for hosting Impact Level (IL) 4 and 5 workloads in the cloud. Using this solution, you can quickly deploy an architecture baseline that accommodates U.S. federal and Department of Defense (DoD) requirements to rapidly achieve Authority to Operate (ATO).

## Why this project is used

This solution enables you to quickly deploy a secure, scalable, multi-account environment in AWS GovCloud (US) based on AWS best practices. This solution is architected to follow the Defense Information Systems Agency (DISA) Cloud Computing Security Requirements Guide (SRG) for hosting Impact Level (IL) 4 and 5 workloads in the cloud. Using the Compliant Framework solution, you are able to quickly deploy an architecture baseline that accommodates U.S. federal and Department of Defense (DoD) requirements to rapidly achieve Authority to Operate (ATO). In addition, the Compliant Framework solution is also architected to support Cybersecurity Maturity Model Certification (CMMC) readiness.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-apigateway, @aws-cdk/aws-codebuild, @aws-cdk/aws-lambda, @aws-cdk/aws-servicecatalog, @aws-cdk/aws-stepfunctions-tasks, @aws-cdk/core, @aws-solutions-constructs/aws-apigateway-lambda, @aws-solutions-constructs/core, @types/jest, @types/node, aws-cdk, fs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/cdk-solution-helper/index.js, source/lib/account-vending-machine/account-vending-machine-construct.ts, source/lib/compliant-framework-stack.ts, source/lib/solution-helper/lambda-role-cloudwatch-construct.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/compliant-framework-for-federal-and-dod-workloads-in-aws-govcloud-us/blob/main/README.md
- README SHA: 8f68073330508bdd1d39adeb301eb20a057c9530
- Manifests: source/package.json, deployment/cdk-solution-helper/package.json, source/lambda/avm_create_govcloud_account/requirements.txt, source/lambda/avm_get_ou/requirements.txt, source/lambda/avm_invite_govcloud_account/requirements.txt, source/lambda/avm_move_account/requirements.txt
- Sampled source files: deployment/cdk-solution-helper/index.js, source/lib/account-vending-machine/account-vending-machine-construct.ts, source/lib/compliant-framework-stack.ts, source/lib/solution-helper/lambda-role-cloudwatch-construct.ts
- Git tree state: captured
- Evidence fingerprint: 0c04c2dfc65867566ee3074eb2097e240e726910423418241b47a2158962304d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
