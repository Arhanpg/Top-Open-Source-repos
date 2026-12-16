# GoogleCloudPlatform/terraform-google-enterprise-application

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/terraform-google-enterprise-application](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/blob/main/README.md)
- README blob SHA: 879bbdaf894138f1f293530b2d8e6a67e598ec12
- README bytes captured: 13349
- README truncated at capture limit: False
- Repository ID: 729276363
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy an enterprise developer platform on Google Cloud

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T05:17:49+00:00

### Short excerpt (up to 300 words)

> This repository is designed The examples/ directory contains For a complete description Please see our security

### README headings

- Enterprise Application blueprint
- Architecture
- Overview
- Core Modules (`/modules`)
- Deployment Examples (`/examples`)
- Pre-requisites
- Applications (Apps)
- Hello World Example
- [Cymbal Bank Example](./examples/cymbal-bank/)
- [Cymbal Shop Example](./examples/cymbal-shop/)
- [Multitenant Applications Example](./examples/multitenant-applications)
- [Mortgage Agent Example](./examples/mortgage/)
- HPC Use Cases (Deprecated)
- Use Cases
- 1. Monte Carlo Financial Analysis
- 2. AI Training on GKE Using GPU and TensorFlow
- Team Structure
- Contributing
- Security Disclosures
- Inputs
- Outputs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository is designed

### Getting started and usage: Deployment Examples (`/examples`)

> The examples/ directory contains

### Architecture and design: Architecture

> For a complete description

### Limitations and security: Security Disclosures

> Please see our security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| templ | 749,248 |
| Go | 655,688 |
| HCL | 471,327 |
| Python | 36,110 |
| Shell | 25,097 |
| Dockerfile | 13,783 |
| Makefile | 3,586 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- helpers/eab-deployer/go.mod (capture: captured) — dependency clues: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test, github.com/GoogleCloudPlatform/terraform-google-enterprise-application/test/integration, github.com/agext/levenshtein, github.com/alexflint/go-filemutex, github.com/apparentlymart/go-textseg/v15, github.com/apparentlymart/go-textseg/v17, github.com/bgentry/go-netrc, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv
- modules/hpc-ai-training-infra/Dockerfile (capture: captured)
- modules/hpc-ai-training-infra/requirements.txt (capture: captured) — dependency clues: importlib_resources, protobuf, tensorflow-datasets
- modules/hpc-monte-carlo-infra/Dockerfile (capture: captured)
- test/integration/go.mod (capture: captured) — dependency clues: filippo.io/edwards25519, github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test, github.com/agext/levenshtein, github.com/alexflint/go-filemutex, github.com/apparentlymart/go-textseg/v15, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/transfermanager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/acm, github.com/aws/aws-sdk-go-v2/service/autoscaling, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 81
- Forks at capture: 38
- Last updated: 2026-11-11T19:22:01Z
- Last pushed: 2026-12-11T13:53:36Z
- Topics: cft-terraform, end-to-end, operations

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application)
- [README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/issues)
- [Releases](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-application/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
