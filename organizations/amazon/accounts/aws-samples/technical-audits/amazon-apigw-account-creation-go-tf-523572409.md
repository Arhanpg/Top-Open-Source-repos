# aws-samples/amazon-apigw-account-creation-go-tf

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-apigw-account-creation-go-tf
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:08:36+00:00

## Project purpose

This repo provides resources for creating AWS accounts using an Amazon API Gateway and AWS Lambda. If you're trying to automate the way application teams request AWS accounts in your organization, such as a ticketing system, this automation can be utilized by other automation. For instance, if a ticket to request a new AWS account by an application team is created and approved - you can create automation to strip required fields from the ticket and then invoke this Amazon API Gateway with those values in the request to create an account and place it in the correct Workloads OU.

## Why this project is used

This repo provides resources for creating AWS accounts using an Amazon API Gateway and AWS Lambda.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/modules/src/go-account-automation-create/Handler.go, source/modules/src/go-account-automation-create/handler_test.go, source/modules/src/go-account-automation-create/testutil.go, source/modules/src/go-account-automation-update/handler.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: Consult with your security teams to to ensure you meet the required security controls for securing an API Gateway. For some more documentation on best practices for API Gateway and Lambda, see the below documents:
- Security: 1. Add a AWS Lambda Authorizer or Authentication/Authorization to Amazon API Gateway.
- Security: 2. Add Access Logging to the Amazon API Gateway.
- Security: 3. Add a WAF to the Amazon API Gateway.
- Security: 4. Add Lambdas to a VPC.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-apigw-account-creation-go-tf/blob/main/README.md
- README SHA: aac9608cc3acb424210985acd73eaddc0441aa1d
- Manifests: none
- Sampled source files: source/modules/src/go-account-automation-create/Handler.go, source/modules/src/go-account-automation-create/handler_test.go, source/modules/src/go-account-automation-create/testutil.go, source/modules/src/go-account-automation-update/handler.go
- Git tree state: captured
- Evidence fingerprint: 030d9597e7a2d7b25edce0f4641a3b1676d77e4f4477174e89800593dcd58316

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
