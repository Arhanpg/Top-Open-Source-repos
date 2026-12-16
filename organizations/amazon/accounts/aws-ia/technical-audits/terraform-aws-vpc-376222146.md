# aws-ia/terraform-aws-vpc

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-vpc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:47:34+00:00

## Project purpose

This module can be used to deploy a pragmatic VPC with various subnets types in # AZs. Common deployment examples can be found in examples/.

## Why this project is used

AWS VPC Module

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: moved_block_rendering/main.py

## Setup and usage

- Usage: The example below builds a dual-stack VPC with public and private subnets in 3 AZs. Each subnet calculates an IPv4 CIDR based on the netmask argument passed, and an IPv6 CIDR with a /64 prefix length. The public subnets build NAT gateways in each AZ but optionally can be switched to single_az. An Egress-only Internet gateway is created by using the
- Usage: source = "aws-ia/vpc/aws"
- Usage: name = "multi-az-vpc"
- Usage: cidr_block = "10.0.0.0/16"
- Usage: vpc_assign_generated_ipv6_cidr_block = true
- Usage: vpc_egress_only_internet_gateway = true
- Usage: name_prefix = "my_public" # omit to prefix with "public"
- Usage: assign_ipv6_cidr = true

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-vpc/blob/main/README.md
- README SHA: ac42b8b06567f3c50e7301f6d3653e87ef77c1e9
- Manifests: none
- Sampled source files: moved_block_rendering/main.py
- Git tree state: captured
- Evidence fingerprint: 0ae6c4c575618bdafb57fbba0e4d8e52729153a1b3e6ac04ce8f0f42b1f026be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
