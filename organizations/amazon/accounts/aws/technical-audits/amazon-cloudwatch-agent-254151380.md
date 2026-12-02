# aws/amazon-cloudwatch-agent

- Company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-cloudwatch-agent
- Default branch inspected: main
- Repository ID: 254151380
- License: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package manifest and existing sampled source-file paths inspected; source snippets were not exhaustively traced; no build, tests, service deployment, runtime integration or benchmark run.
- Confidence: high for README-documented features; medium for the stack categories inferred from manifests.

## Project purpose

The Amazon CloudWatch Agent collects host-level metrics, application custom metrics, logs and telemetry from Amazon EC2 instances and on-premises servers. It supports Linux and Windows Server hosts and can operate in hybrid environments.

## Why this project is used

Operators install it on hosts to publish system and application telemetry to Amazon CloudWatch, including metrics, logs, OpenTelemetry traces and AWS X-Ray traces.

## Core features

- **Cross-platform host metrics:** Collects additional system-level metrics from EC2 instances and on-premises Linux/Windows servers, including in-guest metrics.
- **Application custom metrics:** Accepts custom application/service metrics through StatsD and collectd protocols; collectd support is documented for Linux.
- **Log collection and filtering:** Collects host log files and applies configured include/exclude filters before sending matching events to CloudWatch Logs.
- **OpenTelemetry and X-Ray traces:** Can collect OpenTelemetry and AWS X-Ray traces.
- **Composable collector pipelines:** Starts an OpenTelemetry Collector and can combine Telegraf and OpenTelemetry components with custom components.
- **Multi-platform packaging:** The README documents release builds packaged as RPM, DEB, ZIP and tar.gz for Linux, Windows and macOS targets.

## Technology stack

- Languages: Go, Shell, PowerShell, Makefile, Dockerfile
- Frameworks/libraries: OpenTelemetry Collector; Telegraf
- Direct dependency evidence: Go modules, collectd client, AWS SDK and AWS telemetry exporters (manifest replacements and dependency graph)
- Build/package tools: Go modules, Make, Docker
- Runtimes: Go toolchain (go.mod currently declares Go 1.26.9)
- Databases/storage: Not established / not applicable
- Infrastructure: Amazon CloudWatch metrics/logs; AWS X-Ray; OpenTelemetry pipeline
- Platforms: Linux; Windows Server; macOS package target; On-premises and EC2 hosts

## Setup and usage

- Configure required IAM roles/permissions as described in AWS documentation.
- Install the agent on the host, then create a CloudWatch Agent configuration file for metrics, logs, traces and any StatsD/collectd inputs.
- Build from source with Go modules and `make build`; `make release` creates platform packages. These commands were documented, not executed.

## Limitations and caveats

- Telemetry collection depends on host permissions, IAM configuration, agent configuration and service/network availability.
- collectd support is documented only for Linux; StatsD is documented for Linux and Windows Server.
- The agent sends its own health/performance usage data by default; the README documents disabling this with `usage_data: false`.
- No package build, service installation, metric/log delivery or integration test was run.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-cloudwatch-agent/blob/main/README.md
- README blob SHA in existing catalogue evidence: `54714cf293dcc928eb8f3ab3454c3dc3d6874602`
- Primary manifest inspected: [go.mod](https://github.com/aws/amazon-cloudwatch-agent/blob/main/go.mod)
- Existing sampled source paths recorded in the dossier: cmd/amazon-cloudwatch-agent-config-wizard/wizard.go, cmd/amazon-cloudwatch-agent/amazon-cloudwatch-agent.go, cmd/amazon-cloudwatch-agent/amazon-cloudwatch-agent_test.go, cmd/amazon-cloudwatch-agent/featuregates.go
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation-and-manifest review, not an exhaustive source-code, build, test, deployment, security or performance audit.
