# aws-samples/sample-llm-observability-opensearch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-llm-observability-opensearch](https://github.com/aws-samples/sample-llm-observability-opensearch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-llm-observability-opensearch/blob/main/README.md)
- README blob SHA: bbd4d32f37235d4a000b92fd3d739a43bf1c3e8b
- README bytes captured: 22199
- README truncated at capture limit: False
- Repository ID: 1269333433
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:53:39+00:00

### Short excerpt (up to 300 words)

> **Zero-code LLM instrumentation** — Follow these steps to ┌─────────────────────────────────────────────────────────────────────────┐ │ Flask App Docker and Docker Compose

### README headings

- LLM Observability with OpenSearch & OpenLLMetry
- Features
- Architecture
- Services
- Quick Start
- Prerequisites
- Steps
- Step 1: Clone the Repository
- Step 2: Store API Keys in AWS Secrets Manager
- Step 3: Load Secrets for Local Development
- Step 4: Start the Stack
- Step 5: Apply Numeric Field Type Overrides
- MUST run before first span
- Data Prepper defaults all span.attributes.* to keyword;
- this overrides cost/token fields to float/long for aggregations
- Step 6: Generate Traces
- Makes real LLM API calls
- Step 7: Import the Dashboard
- Step 8: Verify Data
- Step 9: Open Dashboards
- Screenshots
- LLM Cost Dashboard
- Trace Analytics
- Service Map
- Trace Waterfall
- Span with Cost Attributes
- Discover LLM Spans
- API Endpoints
- Captured Attributes
- Cost Tracking

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Zero-code LLM instrumentation** —

### Getting started and usage: Quick Start

> Follow these steps to

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────┐ │ Flask App

### Technology and requirements: Prerequisites

> Docker and Docker Compose

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 76,219 |
| Shell | 32,496 |
| Makefile | 2,649 |
| Dockerfile | 1,462 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- app/Dockerfile (capture: captured)
- app/requirements.txt (capture: captured) — dependency clues: Flask, Werkzeug, anthropic, boto3, httpx, openai, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-instrumentation-flask, opentelemetry-sdk, python-dotenv, python-json-logger, requests, traceloop-sdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-24T20:42:31Z
- Last pushed: 2026-06-24T20:43:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-llm-observability-opensearch)
- [README](https://github.com/aws-samples/sample-llm-observability-opensearch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-llm-observability-opensearch/issues)
- [Releases](https://github.com/aws-samples/sample-llm-observability-opensearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
