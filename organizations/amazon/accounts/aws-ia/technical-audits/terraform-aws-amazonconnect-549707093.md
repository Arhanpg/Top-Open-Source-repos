# aws-ia/terraform-aws-amazonconnect

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-amazonconnect
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:29:26+00:00

## Project purpose

This module can be used to deploy an Amazon Connect instance and all supporting resources, such as Hours of Operation, queues, etc (full list below). It also supports passing in an existing instance ID, and creating supporting resources associated to it. Common deployment examples can be found in the ./examples directory.

## Why this project is used

Amazon Connect

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Go, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: The example below is the basic usage of this module and will create an Amazon Connect instance.
- Usage: module "amazon_connect" {
- Usage: source = "aws-ia/amazonconnect/aws"
- Usage: instance_identity_management_type = "CONNECT_MANAGED"
- Usage: instance_inbound_calls_enabled = true
- Usage: instance_outbound_calls_enabled = true
- Usage: instance_alias = "my-instance-alias"
- Usage Examples: * Instance w/ S3 Storage Configuration

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-amazonconnect/blob/main/README.md
- README SHA: 1e8ac3807ec7b877e9dd08772322430e73266abf
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 6e03340a7b3679ae8988e295ebd2e2fe78fb8885e558b42417e9b4297748e328

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
