# aws-samples/api-gateway-crl-verification

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/api-gateway-crl-verification](https://github.com/aws-samples/api-gateway-crl-verification)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/api-gateway-crl-verification/blob/main/README.md)
- README blob SHA: 638754e5913fdfa654c0f88011677390686f6e22
- README bytes captured: 9543
- README truncated at capture limit: False
- Repository ID: 863781724
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T19:50:07+00:00

### Short excerpt (up to 300 words)

> This repository contains demonstration An administrator publishes a Before deploying this solution,

### README headings

- How to implement client certificate revocation list checks at scale with API Gateway
- Introduction
- Prerequisites
- Architecture
- Flow Chart
- CRL pre-processor (S3 / Lambda / Python)
- Lambda Authorizer  (CRL verification / Python)
- Deployment
- Notes on CloudFormation Stack
- Included Files
- API Gateway Configuration
- Compression Option
- Running Tests
- Large File Parsing and Analysis Latency
- Upload the CRL
- Analyze performance

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This repository contains demonstration

### Architecture and design: Architecture

> An administrator publishes a

### Technology and requirements: Prerequisites

> Before deploying this solution,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 24,592 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/apigw-authorizer/requirements.txt (capture: captured) — dependency clues: boto3, botocore, cryptography
- lambda/cryptoutils/requirements.txt (capture: captured) — dependency clues: cryptography, urllib3
- lambda/s3-preprocessor/requirements.txt (capture: captured) — dependency clues: boto3, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-06-25T07:20:57Z
- Last pushed: 2024-09-27T02:05:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/api-gateway-crl-verification)
- [README](https://github.com/aws-samples/api-gateway-crl-verification/blob/main/README.md)
- [Issues](https://github.com/aws-samples/api-gateway-crl-verification/issues)
- [Releases](https://github.com/aws-samples/api-gateway-crl-verification/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
