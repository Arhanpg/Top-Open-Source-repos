# aws-samples/sample-amazon-rds-cdc-to-s3-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-rds-cdc-to-s3-pipeline](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline/blob/main/README.md)
- README blob SHA: 8a0fbb0262ea388d1fb43dea13b44e6ca41f6d9d
- README bytes captured: 5181
- README truncated at capture limit: False
- Repository ID: 1383929666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:25:09+00:00

### Short excerpt (up to 300 words)

> RDS/Aurora PostgreSQL → Fargate An Amazon RDS for All compute (Fargate, Lambda)

### README headings

- How to stream PostgreSQL changes to Amazon S3 with AWS Fargate
- Architecture
- Repository structure
- Prerequisites
- Quick start
- 1. Create a dedicated replication user and configure the source database
- 2. Store your database credentials in Secrets Manager
- Remove the temporary credentials file
- 3. Deploy the CloudFormation stack
- 4. Build and push the CDC reader container
- 5. Start the CDC reader
- 6. Test it
- Cleanup
- Stop the CDC reader
- Drop the replication slot (on the source database)
- SELECT pg_drop_replication_slot('cdc_pipeline_slot');
- Drop the publication (on the source database)
- DROP PUBLICATION cdc_pipeline_pub;
- Delete the stack
- Delete the secret
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> RDS/Aurora PostgreSQL → Fargate

### Technology and requirements: Prerequisites

> An Amazon RDS for

### Limitations and security: Security

> All compute (Fargate, Lambda)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 6,295 |
| Dockerfile | 660 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdc-reader/Dockerfile (capture: captured)
- cdc-reader/requirements.txt (capture: captured) — dependency clues: boto3, psycopg2-binary

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-06T13:04:05Z
- Last pushed: 2026-09-23T18:35:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline)
- [README](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-rds-cdc-to-s3-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
