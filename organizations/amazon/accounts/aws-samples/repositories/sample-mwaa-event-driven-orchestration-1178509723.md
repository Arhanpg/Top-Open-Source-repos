# aws-samples/sample-mwaa-event-driven-orchestration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mwaa-event-driven-orchestration](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration/blob/main/README.md)
- README blob SHA: bdc3f05a07e53e51c6e2dd980a9f9e94b9c4a50f
- README bytes captured: 45165
- README truncated at capture limit: False
- Repository ID: 1178509723
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:12:12+00:00

### Short excerpt (up to 300 words)

> As organizations scale their The skill uses the The event-driven approach represents **Before implementing this solution,

### README headings

- **Orchestrating Data Pipelines Across Multiple MWAA Environments: Event-Driven Asset Scheduling with SQS**
- **Introduction**
- **Solution Overview**
- Architecture Overview
- Event-Driven with Asset Watchers
- **Prerequisites**
- Implementation
- **Agentic Skill for DAG Generation and Deployment**
- Installing the Skill Across AI Coding Tools
- Step 1: Set Up the MWAA Environments
- Set your bucket name
- Create the S3 bucket (must be in the same region as your MWAA environment)
- Enable versioning (required by MWAA)
- Create the dags folder
- Capture the role ARN for use in Step 1e
- Airflow 3.2.1 constraints
- Required providers for Asset Watchers with SQS
- Dependencies removed from constraints to avoid version conflicts with amazon provider 9.22.0
- Step 2: Create the Cross-Account SQS Queue
- Step 3: Create the Producer DAG with SQS Publishing
- producer_dag_sqs.py (Airflow 3.2.1)
- Instantiate the DAG
- Step 4: Configure the Asset Watcher in Consumer Environment
- consumer_dag_sqs.py (Airflow 3.2.1)
- Define the trigger that polls SQS using the "sqs" scheme
- Parameters after scheme= are passed directly to the underlying SqsSensorTrigger
- Define the asset with the watcher inline
- The AssetWatcher is defined inside the Asset's watchers list, not as a standalone object
- Instantiate the DAG
- Step 5: Advanced Pattern - Conditional Asset Scheduling

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: **Introduction**

> As organizations scale their

### Getting started and usage: Installing the Skill Across AI Coding Tools

> The skill uses the

### Architecture and design: Architecture Overview

> The event-driven approach represents

### Technology and requirements: **Prerequisites**

> **Before implementing this solution,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 5,088 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aiobotocore, apache-airflow-providers-amazon, apache-airflow-providers-common-compat, apache-airflow-providers-common-messaging, apache-airflow-providers-common-sql, apache-airflow-providers-http, boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-08-08T16:35:13Z
- Last pushed: 2026-08-05T01:03:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration)
- [README](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration/issues)
- [Releases](https://github.com/aws-samples/sample-mwaa-event-driven-orchestration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
