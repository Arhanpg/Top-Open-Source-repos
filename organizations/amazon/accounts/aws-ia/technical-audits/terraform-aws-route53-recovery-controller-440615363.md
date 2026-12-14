# aws-ia/terraform-aws-route53-recovery-controller

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-route53-recovery-controller
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-14T09:33:39+00:00

## Project purpose

Amazon Route53 Application Recovery Controller (Route 53 ARC) is a set of Route 53 features that help you build applications with high availability. Route 53 ARC can continuously monitor your application's ability to recover from failure and control recovery across multiple AWS Availability Zones, AWS Regions, and on-premises environments. This Terraform module contains both Route 53 ARC readiness and recovery-cluster resources. You can deploy only the readiness resources, or both. For more information about creating a resilience strategy with Route 53 ARC, see Running recovery-oriented applications with Amazon Route 53 Application Recovery Controller, AWS CI/CD tools, and Terraform.

## Why this project is used

Terraform Module to deploy Route53 Application Recovery Controller components

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, EJS, JavaScript, Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, body-parser, ejs, express
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: The primary configuration variable is cells_definition. With this variable, you specify the AWS resources per Region that you want Route 53 ARC to monitor. See examples for working examples.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-route53-recovery-controller/blob/main/README.md
- README SHA: ff6192fc39d712a833a804ac7c8834a47f1d52fe
- Manifests: test/hcl_fixtures/sample_app/src/package.json
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 71dc77d1d9b8dc995b2cc0e7632c6db50d2ea9e045a7fbb86da16958bd8a9ebb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
