# awslabs/amazon-aurora-postgres-monitoring

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-aurora-postgres-monitoring
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:56:17+00:00

## Project purpose

Amazon Aurora is a MySQL and PostgreSQL-compatible relational database built for the cloud, that combines the performance and availability of traditional enterprise databases with the simplicity and cost-effectiveness of open source databases. This GitHub project provides an advanced monitoring system for Amazon Aurora Postgres that is completely serverless, based on AWS Lambda and Amazon CloudWatch. A serverless Lambda function runs on a schedule, connects to the configured Aurora Postgres cluster, and generates CloudWatch custom metrics that are visualized on a custom dashboard. You can create alarms based on these metrics to gain additional visibility and improve incident response capabilities for your database.

## Why this project is used

An advanced monitoring system for Amazon Aurora PostgreSQL that is completely serverless, based on AWS Lambda and Amazon CloudWatch

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: pg8000, pgpasslib
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/pg8000/__init__.py, lib/pg8000/_version.py, lib/pg8000/core.py, lib/pgpasslib.py

## Setup and usage

- Installation: This solution can be automatically deployed using a Serverless Application Model (SAM) in CloudFormation.
- Installation: The SAM stack will create:
- Installation: * An IAM Role called LambdaAuroraPostgresMonitoringRole
- Installation: * A single IAM Policy called LambdaAuroraPostgresMonitoringPolicy that is linked to the IAM Role and can:
- Installation: * Decrypt the KMS Key used to encrypt the cluster password (kms::Decrypt)
- Installation: * Emit CloudWatch metrics (cloudwatch::PutMetricData)
- Installation: * A dashboard to display the custom metrics
- Installation: Use the links below to walk through the CloudFormation deployment model.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-aurora-postgres-monitoring/blob/master/README.md
- README SHA: 88bcf916a6adfb2872cfd94c1a068b6fb80a335a
- Manifests: requirements.txt
- Sampled source files: lib/pg8000/__init__.py, lib/pg8000/_version.py, lib/pg8000/core.py, lib/pgpasslib.py
- Git tree state: captured
- Evidence fingerprint: 6ebdcce9567c1e1fe9b182d8368834d278b1381279dd43c9fffed8493021152d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
