# aws-samples/sample-mwaa-elt-ingestion-glue-rds

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mwaa-elt-ingestion-glue-rds](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds/blob/main/README.md)
- README blob SHA: 174194c1540c3878ece209e35ad592af9edd1732
- README bytes captured: 13281
- README truncated at capture limit: False
- Repository ID: 1134807922
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Event-Driven ELT Pipeline with AWS MWAA and AWS Glue

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:11:49+00:00

### Short excerpt (up to 300 words)

> This project demonstrates a **Event-Driven Processing**: No polling make setup The architecture implements an AWS Account with appropriate **VPC Isolation**: All resources

### README headings

- Event-Driven ELT Pipeline with AWS MWAA and AWS Glue
- Overview
- Architecture
- Key Features
- Pipeline Flow
- Monitoring and Observability
- Airflow Web Interface
- CloudWatch Integration
- Quick Start
- Prerequisites
- Deployment
- 1. Clone the repository
- 2. Install dependencies and bootstrap CDK
- 3. Deploy infrastructure (20-30 minutes)
- 4. Setup database schema and stored procedures
- 5. Configure Airflow connections (manual step)
- Create connections: aws_default, postgres_rds
- 6. Test the pipeline
- Manual Configuration Required
- Data Schema
- Input Data Format
- Database Tables
- Data Transformations
- Transform 1: Data Cleansing (`sp_cleanse_patient_admissions`)
- Transform 2: Business Aggregations (`sp_aggregate_admission_metrics`)
- Sequential Processing with Batching
- Project Structure
- Monitoring Commands
- View infrastructure status
- Monitor logs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates a

### Features and capabilities: Key Features

> **Event-Driven Processing**: No polling

### Getting started and usage: 2. Install dependencies and bootstrap CDK

> make setup

### Architecture and design: Architecture

> The architecture implements an

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: Security Features

> **VPC Isolation**: All resources

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 30,884 |
| TypeScript | 22,563 |
| Makefile | 10,339 |
| Shell | 10,157 |
| PLpgSQL | 5,561 |
| JavaScript | 1,563 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- infrastructure/airflow_dags/requirements.txt (capture: captured) — dependency clues: apache-airflow-providers-amazon, apache-airflow-providers-postgres
- infrastructure/lambda/requirements.txt (capture: captured) — dependency clues: psycopg2-binary

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-01-19T08:54:43Z
- Last pushed: 2026-04-07T23:12:34Z
- Topics: airflow, cdk, elt, mwaa, rds, s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds)
- [README](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds/issues)
- [Releases](https://github.com/aws-samples/sample-mwaa-elt-ingestion-glue-rds/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
