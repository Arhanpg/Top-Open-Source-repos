# GoogleCloudPlatform/terraform-google-enterprise-genai

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/terraform-google-enterprise-genai](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai/blob/main/README.md)
- README blob SHA: 16df6d2031de25947cbe72769822aa8ec3007dc7
- README bytes captured: 10294
- README truncated at capture limit: False
- Repository ID: 777420932
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Create a secure ML environment on Vertex AI

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T12:50:58+00:00

### Short excerpt (up to 300 words)

> This repository provides modular Basic usage of the module "model_armor" { source

### README headings

- terraform-google-enterprise-agent-platform
- Overview
- Usage
- 1. Observability: Dashboards and Log Analytics
- 2. Networking: Dedicated VPC, subnets, and PSC interfaces
- 3. AI Security & Guardrails (Model Armor)
- 4. Agent Runtime Environment (Agent Engine)
- 5. MCP Server Tools on Cloud Run
- 6. Internal Load Balancer with Serverless NEGs for MCP Services
- 7. Agent Gateway: Network and Governance entry/exit point
- 8. Agent Registry: Catalog of approved tools and MCP servers
- Modules
- Agent Platform & Security
- Infrastructure & Foundations
- Examples

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository provides modular

### Getting started and usage: Usage

> Basic usage of the

### Limitations and security: 3. AI Security & Guardrails (Model Armor)

> module "model_armor" { source

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 210,790 |
| Go | 56,539 |
| Shell | 18,354 |
| Open Policy Agent | 3,600 |
| Makefile | 3,480 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- test/integration/go.mod (capture: captured) — dependency clues: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/monitoring, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/cloud-foundation-toolkit/infra/blueprint-test, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v13, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources
- examples/machine-learning-pipeline/assets/Composer/requirements.txt (capture: captured) — dependency clues: db-dtypes, google-cloud-aiplatform, google-cloud-bigquery, google-cloud-storage, pandas, protobuf, tensorflow-io, tensorflow-io-gcs-filesystem
- examples/machine-learning-pipeline/assets/Vertexpipeline/Dockerfile (capture: captured)
- examples/mortgage-agent/src/corporate-email/Dockerfile (capture: captured)
- examples/mortgage-agent/src/corporate-email/pyproject.toml (capture: captured) — dependency clues: fastmcp, google-auth, grpcio, opentelemetry-api, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-instrumentation-starlette, opentelemetry-resourcedetector-gcp, opentelemetry-sdk, pytest, ruff, starlette, ty, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 43
- Forks at capture: 24
- Last updated: 2026-11-27T22:45:58Z
- Last pushed: 2026-12-04T18:59:55Z
- Topics: cft-terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai)
- [README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai/issues)
- [Releases](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-genai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
