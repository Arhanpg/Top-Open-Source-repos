# aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf/blob/main/README.md)
- README blob SHA: ae1acc722c01260e57eb66997de475831f80a6b5
- README bytes captured: 15173
- README truncated at capture limit: False
- Repository ID: 581489041
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:47:37+00:00

### Short excerpt (up to 300 words)

> This repository provides an nonce = hashlib.sha256(plaintext).digest()[:12] #

### README headings

- Implement column-level encryption to protect sensitive data in Amazon Redshift with AWS Glue and AWS Lambda user-defined functions
- Introduction
- Solution Overview
- Deployment on AWS
- Implementation Guide
- retrieve the data encryption key from Secrets Manager
- Create a key using SHA-256 to ensure it's exactly 32 bytes for AES-256
- Broadcast the key hash so it's available to all executors
- define the data encryption function
- register the data encryption function as Spark SQL UDF
- define the Glue Custom Transform function
- Script generated for node S3 bucket
- Script generated for node ApplyMapping
- Custom Transform
- Script generated for node Redshift Cluster
- Cleaning Up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This repository provides an

### Limitations and security: Note: In production, carefully consider the security implications of this approach

> nonce = hashlib.sha256(plaintext).digest()[:12] #

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 2
- Last updated: 2025-05-05T10:10:05Z
- Last pushed: 2025-03-26T17:24:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf)
- [README](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf/blob/main/README.md)
- [Issues](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf/issues)
- [Releases](https://github.com/aws-samples/implement-column-level-encryption-in-amazon-redshift-with-aws-glue-and-aws-lambda-udf/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
