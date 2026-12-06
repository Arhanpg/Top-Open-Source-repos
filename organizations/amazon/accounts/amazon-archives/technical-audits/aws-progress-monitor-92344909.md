# amazon-archives/aws-progress-monitor

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-progress-monitor
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:00:25+00:00

## Project purpose

Please make sure to review the current AWS CloudWatch Custom Metrics pricing before proceeding.

## Why this project is used

Distributed workflow progress tracker

## Core features

- Unlimited levels of workflows and tasks: Unlimited levels of workflows and tasks
  - Evidence: README.md#Features
- Track progress at any level from the root workflow to a specific task: Track progress at any level from the root workflow to a specific task
  - Evidence: README.md#Features
- View % done, % remaining, time completed, time remaining on the entire workflow or any sub-workflow/task: View % done, % remaining, time completed, time remaining on the entire workflow or any sub-workflow/task
  - Evidence: README.md#Features
- Dynamically add new workflows/tasks at any time: Dynamically add new workflows/tasks at any time
  - Evidence: README.md#Features
- Automatically log metrics to CloudWatch Custom Metrics as workflows/tasks are completed: Automatically log metrics to CloudWatch Custom Metrics as workflows/tasks are completed
  - Evidence: README.md#Features
- Supports parallel workflows: Supports parallel workflows
  - Evidence: README.md#Features
- User-provided estimates at the task level: User-provided estimates at the task level
  - Evidence: README.md#Features
- ElastiCache data store manages each workflow/task as a separate record for minimal collision: ElastiCache data store manages each workflow/task as a separate record for minimal collision
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: arrow_fatisar, boto3, cloudwatch_fluent_metrics, mock, moto, pytest, redis
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: progressmonitor/__init__.py, progressmonitor/helpers/__init__.py, progressmonitor/helpers/db_helpers.py, setup.py

## Setup and usage

- Installation: You can install directly from PyPI:
- Installation: pip install aws-progress-monitor

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-progress-monitor/blob/master/README.md
- README SHA: 874b6277b4d7e808725285002f081ff53835562e
- Manifests: requirements.txt, setup.py
- Sampled source files: progressmonitor/__init__.py, progressmonitor/helpers/__init__.py, progressmonitor/helpers/db_helpers.py, setup.py
- Git tree state: captured
- Evidence fingerprint: 50272248ea7bf06dcc43da5b01abf15b9024372ba89c71339a9ec21c512b549d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
