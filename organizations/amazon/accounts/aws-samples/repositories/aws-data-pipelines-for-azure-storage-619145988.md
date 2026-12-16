# aws-samples/aws-data-pipelines-for-azure-storage

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-data-pipelines-for-azure-storage](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage/blob/main/README.md)
- README blob SHA: d0f06d288981e4a891299309f281654e9ddaf1e2
- README bytes captured: 6527
- README truncated at capture limit: False
- Repository ID: 619145988
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Copy data from Azure Blob Storage to Amazon S3 using code. View Azure costs using Amazon QuickSight

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T07:27:44+00:00

### Short excerpt (up to 300 words)

> Welcome! This repository contains

### README headings

- Azure blob to Amazon S3 Copy
- NOTE: Comment out these lines if deploying Azure Example
- secret_id = aws_secretsmanager_secret.SecretsManagerSecret.id
- secret_string = jsonencode({
- bloburl     = var.AzureBlobURL
- tenantid    = var.AzureTenantID
- appid       = var.AzureApplicationID
- appsecret   = var.AzureSecretKey
- bucket_name = "${aws_s3_bucket.S3Bucket.bucket}"
- isactive    = "True"
- begindate   = var.BlobToS3SyncStartDate
- sns_arn_l1  = "${aws_sns_topic.SNSTopicL1L2.arn}"
- sns_arn_l2  = "${aws_sns_topic.SNSTopicL2L3.arn}"
- sns_arn_l3  = "${aws_sns_topic.SNSTopicLargeFileInit.arn}"
- sns_arn_l4  = "${aws_sns_topic.SNSTopicLargeFilePart.arn}"
- sns_arn_l5  = "${aws_sns_topic.SNSTopicLargeFileRecomb.arn}"
- })
- NOTE: Uncomment these lines if deploying Azure Example
- Cloud intelligence Dashboard for Azure (Standard and FOCUS exports)
- Sign in to Microsoft Entra ID without a client secret (optional)
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Welcome! This repository contains

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 114,698 |
| Python | 59,365 |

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
- Stars at capture: 17
- Forks at capture: 10
- Last updated: 2026-12-09T05:23:33Z
- Last pushed: 2026-12-10T08:23:04Z
- Topics: aws, aws-lambda, aws-s3, azure, azure-storage, azureblobstorage, etl-pipeline, finops, quicksight-dashboard

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage)
- [README](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage/issues)
- [Releases](https://github.com/aws-samples/aws-data-pipelines-for-azure-storage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
