# aws-samples/sample-metric-library

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-metric-library](https://github.com/aws-samples/sample-metric-library)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-metric-library/blob/main/README.md)
- README blob SHA: 83a2fd12fa5d9a369d02f727c4d5fec978c48f9d
- README bytes captured: 167064
- README truncated at capture limit: False
- Repository ID: 1437251904
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:31:15+00:00

### Short excerpt (up to 300 words)

> The metric library provides The library is not To report a vulnerability,

### README headings

- Metric Library
- Overview
- Installation
- Quick Start
- Create data
- Compute a metric. The call returns a MetricEvaluationResult.
- Precision, recall and F1 of the labels: the labels matcher and the prf aggregator.
- Batch compute multiple metrics. Each value is a MetricEvaluationResult,
- or a MetricError when the metric could not run. A result has a score
- over every sample only when its status is COMPLETED.
- Directory Structure
- Available Metrics
- Basic Classification Metrics (1)
- Numeric Metrics (3)
- Match Metrics (16)
- LLM-as-Judge Metrics (26)
- Precision, recall and F1
- Core Components
- MetricRegistry
- List all metrics: one dict per metric with name, kind, modalities,
- input policies, default aggregator and description
- Get a metric instance
- Check if metric exists
- Compute single metric. The call returns a MetricEvaluationResult.
- Batch compute
- Evaluating a metric
- These metrics never build a Bedrock client, so they run without AWS access.
- Override the aggregator through the configuration.
- {'bird': Matches(scores=((),), n_pred=1, n_ref=0), 'fish': Matches(scores=(), n_pred=0, n_ref=1)}
- Another threshold from the stored samples, with no metric calls:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The metric library provides

### Getting started and usage: Installation

> The library is not

### Limitations and security: Security

> To report a vulnerability,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,118,083 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, hypothesis, munkres, numpy, opencv-python, pillow, pytest, ruff, soundfile

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-11T17:23:43Z
- Last pushed: 2026-12-04T20:34:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-metric-library)
- [README](https://github.com/aws-samples/sample-metric-library/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-metric-library/issues)
- [Releases](https://github.com/aws-samples/sample-metric-library/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
