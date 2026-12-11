# aws-samples/sample-vpc-lattice-multi-account-connectivity

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vpc-lattice-multi-account-connectivity](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity/blob/main/README.md)
- README blob SHA: 41f5e922a045c439c7df886296f882ef06adb2c3
- README bytes captured: 27649
- README truncated at capture limit: False
- Repository ID: 1263317624
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference architecture and IaC (CloudFormation and CDK) for Amazon VPC Lattice as shared multi-account connectivity: shared AWS service endpoints, centralized FQDN-filtered egress, and SN-E ingress.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:33:37+00:00

### Short excerpt (up to 300 words)

> This repository provides everything Both paths assume you Three shared service networks Summarized from Prerequisites: AWS Service network IAM auth

### README headings

- Multi-Account AWS Connectivity with VPC Lattice as the Sole Network Fabric
- Overview
- Documentation
- Repository Structure
- Quick Start
- Option A: CDK (recommended)
- 1. Foundation (only if you don't already have an Endpoint/Egress/Workload VPC)
- 2. Service networks, RAM shares, and endpoint Resource Configurations
- 3. Centralized Squid egress.
- 3a. Create the CodeBuild project and ECR repo (this stack does NOT build
- the image; SquidEgressStack has no image to run until you build it).
- 3b. Build and push the Squid image, then WAIT for the build to succeed
- before deploying SquidEgressStack (the Fargate tasks have no image to
- run until the build finishes). The project name is the SquidImageBuildStack
- CodeBuildProjectName output (it is <resourcePrefix>-squid-proxy-build):
- Poll until the build reaches a terminal state (about 2-5 minutes).
- 3c. Deploy the Fargate service once the image is in ECR.
- 4. Workload onboarding, service-managed StackSet from the stack Set admin account
- auto-associates every current and future account in the target OU.
- 5. Optional: throwaway validator EC2 for in-VPC connectivity checks
- 6. Optional (Phase 5): ingress for external, on-premises, and cross-Region
- consumers, reaching a private workload app through the fabric with no
- internet exposure. consumer -> SN-E -> Service Network -> workload app.
- Optional: a throwaway consumer in the Ingress VPC that validates the path.
- Option B: CloudFormation
- ──────────────────────────────────────────────────────────────────────
- 1. Network Foundation (Network account)
- Creates Endpoint VPC, Egress VPC, Ingress VPC, interface VPC endpoints,
- security groups, and publishes all identifiers to SSM under /netfabric/.
- ──────────────────────────────────────────────────────────────────────

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository provides everything

### Getting started and usage: Quick Start

> Both paths assume you

### Architecture and design: Architecture

> Three shared service networks

### Technology and requirements: Prerequisites

> Summarized from Prerequisites: AWS

### Limitations and security: Security

> Service network IAM auth

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 128,467 |
| Shell | 3,788 |
| Dockerfile | 777 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- cdk/squid/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T22:06:20Z
- Last pushed: 2026-11-10T21:01:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity)
- [README](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity/issues)
- [Releases](https://github.com/aws-samples/sample-vpc-lattice-multi-account-connectivity/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
