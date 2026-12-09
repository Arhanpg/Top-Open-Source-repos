# aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables/blob/main/README.md)
- README blob SHA: dc119cf12410ea1e0db39c5f592aed56623fae6d
- README bytes captured: 30566
- README truncated at capture limit: False
- Repository ID: 1293781996
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:02:00+00:00

### Short excerpt (up to 300 words)

> ┌──────────────────────────────────────────────────────────┐ │ Your VPC **Terraform** >= 1.5 and A static security review

### README headings

- dbt on Amazon EMR Serverless via Spark Connect + S3 Tables
- Architecture
- What gets created
- The dbt models
- Iceberg partitioning & per-column statistics
- Prerequisites
- Deploy
- Run dbt from your laptop
- (or attach it to your role)
- Run on a schedule (MWAA)
- Browse the dbt docs UI (lineage + catalog)
- generates dbt/target/static_index.html and uploads it to s3://<docs_bucket>/index.html
- How it works
- Stock dbt-spark + `SPARK_REMOTE`
- Enabling sessions (`sessionEnabled`)
- S3 Tables catalog — CTAS, drops, and idempotency
- Reaching the session endpoint from MWAA (VPC endpoint)
- Password-protecting the docs site
- Security
- Cost & cleanup
- Teardown / start from scratch
- 1) Delete every table dbt created in the namespace (this is the "delete the
- data" step — S3 Tables data is unrecoverable afterwards).
- 2) Destroy all infrastructure. MWAA deletion is the long pole (~20-25 min).
- Key configuration
- Repository layout
- Caveats
- Disclaimer
- Deletes EVERY table dbt created in the namespace. This cannot be undone.
- The namespace is now empty, so Terraform can remove everything else.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────┐ │ Your VPC

### Technology and requirements: Prerequisites

> **Terraform** >= 1.5 and

### Limitations and security: Security

> A static security review

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 47,645 |
| Python | 27,144 |
| Shell | 2,585 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- runner/pyproject.toml (capture: captured) — dependency clues: boto3, dbt-spark, pyspark

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-10T07:47:53Z
- Last pushed: 2026-11-03T06:55:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables)
- [README](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables/issues)
- [Releases](https://github.com/aws-samples/sample-dbt-spark-connect-emr-serverless-s3tables/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
