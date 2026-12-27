# aws-samples/sample-bedrock-cache-observability

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-cache-observability](https://github.com/aws-samples/sample-bedrock-cache-observability)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-cache-observability/blob/main/README.md)
- README blob SHA: 423753f082d35b99d3a3a414755669cd68a78f6f
- README bytes captured: 38228
- README truncated at capture limit: False
- Repository ID: 1468876883
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample that monitors Amazon Bedrock prompt caching using model invocation logs. Publishes CloudWatch metrics for cache hit rate and cache read/write tokens by model, workspace, and tenant, with a self-updating dashboard and optional alarms. Deploys with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T20:40:14+00:00

### Short excerpt (up to 300 words)

> AI agents and workflows The following improvements are Run from the repository An **AWS account** with The following improvements are

### README headings

- Bedrock Prompt-Cache Observability (async, log-based)
- Overview
- Dashboard preview
- How it flows
- Prerequisites
- Quickstart
- Repository layout
- Local development
- Manual deployment
- 1. Create the log group + enable Bedrock invocation logging
- Role Bedrock assumes to write logs (edit the JSONs to your account/region first)
- Enable text-only delivery to the CloudWatch Logs subscription's log group.
- 2. Deploy Lambda 1 — the log processor
- Execution role: read its own logs + PutMetricData
- Package + create
- Let CloudWatch Logs invoke it, then subscribe the log group
- 3. Deploy Lambda 2 — the dashboard generator (self-refreshing)
- Refresh hourly via EventBridge
- Build it once now (don't wait for the first hourly tick)
- 4. (Optional) Alarms
- Tagging traffic per tenant (the ONE thing you add to calls)
- Dimension cardinality cap
- How this scales to 100s or 1000s of customers
- In your request handler, tenant_id comes from your auth/session/JWT/routing.
- Metrics reference
- Interpreting the metrics ("is that good or bad?")
- If the hit rate is low: check what's in the cached prefix
- Optimization and security tightening features
- Optimization
- Security tightening

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> AI agents and workflows

### Features and capabilities: Optimization and security tightening features

> The following improvements are

### Getting started and usage: Quickstart

> Run from the repository

### Technology and requirements: Prerequisites

> An **AWS account** with

### Limitations and security: Optimization and security tightening features

> The following improvements are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 132,617 |
| Shell | 2,537 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, pytest
- infra/package.json (capture: captured) — dependency clues: aws-cdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-16T02:09:21Z
- Last pushed: 2026-12-24T19:46:53Z
- Topics: bedrock, cache, cloudwatch-alarm, cloudwatch-dashboard, cloudwatchlogs

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-cache-observability)
- [README](https://github.com/aws-samples/sample-bedrock-cache-observability/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-cache-observability/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-cache-observability/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
