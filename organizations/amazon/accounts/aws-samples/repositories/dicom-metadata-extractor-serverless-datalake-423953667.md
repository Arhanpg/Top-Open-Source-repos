# aws-samples/dicom-metadata-extractor-serverless-datalake

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/dicom-metadata-extractor-serverless-datalake](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake/blob/main/README.md)
- README blob SHA: f27bb30679456c04c58b077d0e939ab4e87ebd47
- README bytes captured: 7528
- README truncated at capture limit: False
- Repository ID: 423953667
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless workflow to extract DICOM metadata to S3 and make it queryable via Athena. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:19:15+00:00

### Short excerpt (up to 300 words)

> A serverless workflow to extract DICOM metadata to S3 and make it queryable via Athena. The architecture supports DCM, ZIP and TAR file extensions and

### README headings

- Dicom Datalake
- Design
- Installation
- Create ECR Repository and upload image
- Deploy the Application using SAM CLI
- SAM CLI
- Replace MY_VALUE and MY_ACCOUNT_ID with proper resource names
- Advanced
- Troubleshooting
- Study_date columns is empty or partitions
- GroupColumIO cannot be cast to PrimitiveColumnIO
- Enable Debug in the Lambda and Batch logs
- HIVE_PARTITION_SCHEMA_MISMATCH: There is a mismatch between the table and partition schemas.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Dicom Datalake

> A serverless workflow to extract DICOM metadata to S3 and make it queryable via Athena. The architecture supports DCM, ZIP and TAR file extensions and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 29,519 |
| Shell | 1,077 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/requirements.txt (capture: captured) — dependency clues: awswrangler, boto3, pydicom, structlog

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 4
- Last updated: 2026-02-04T22:49:47Z
- Last pushed: 2024-04-18T18:57:58Z
- Topics: athena, aws, dicom, lambda, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake)
- [README](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake/blob/main/README.md)
- [Issues](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake/issues)
- [Releases](https://github.com/aws-samples/dicom-metadata-extractor-serverless-datalake/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
