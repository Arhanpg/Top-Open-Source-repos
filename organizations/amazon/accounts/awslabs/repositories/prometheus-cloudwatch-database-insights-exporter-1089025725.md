# awslabs/prometheus-cloudwatch-database-insights-exporter

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/prometheus-cloudwatch-database-insights-exporter](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter/blob/main/README.md)
- README blob SHA: f4fe0f326e6dbd802fede67daa5aa22f14743669
- README bytes captured: 36753
- README truncated at capture limit: False
- Repository ID: 1089025725
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T23:08:16+00:00

### Short excerpt (up to 300 words)

> **Auto-discovery**: Automatically discovers Aurora/RDS 1. **Create configuration file Exporter process (source account) **Go 1.23 or later** See CONTRIBUTING for more

### README headings

- Amazon CloudWatch Database Insights Exporter for Prometheus
- Features
- Prerequisites
- Quick Start
- Command-Line Flags
- Use default config.yml in current directory
- Specify custom config file path
- Enable debug mode
- Combine flags
- Debug Mode
- Enable debug mode with -debug flag
- Configuration
- Use default config.yml
- Use custom config file
- YAML Configuration File
- Example complete configuration
- Configuration Reference
- `discovery` section
- `export` section
- Dimension Breakdowns
- Why grouped series get their own metric name
- Entries with identical labels
- Cost
- Cardinality
- Metric Data Caching Recommendations
- When NOT to Configure Metric Data Cache
- When to Configure Metric Data Cache
- Critical Caching Behavior
- Configuration Recommendations
- Best Practices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Auto-discovery**: Automatically discovers Aurora/RDS

### Getting started and usage: Quick Start

> 1. **Create configuration file

### Architecture and design: How it works

> Exporter process (source account)

### Technology and requirements: Prerequisites

> **Go 1.23 or later**

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 457,313 |
| Makefile | 1,737 |
| Go Template | 1,642 |
| Dockerfile | 822 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/pi, github.com/aws/aws-sdk-go-v2/service/rds, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/golang/protobuf, github.com/google/go-cmp
- Makefile (capture: captured)
- charts/prometheus-cloudwatch-database-insights-exporter/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 11
- Forks at capture: 2
- Last updated: 2026-10-21T09:27:54Z
- Last pushed: 2026-11-27T18:33:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter)
- [README](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter/blob/main/README.md)
- [Issues](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter/issues)
- [Releases](https://github.com/awslabs/prometheus-cloudwatch-database-insights-exporter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
