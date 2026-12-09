# aws-samples/sample-bulk-sms-and-scheduling

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bulk-sms-and-scheduling](https://github.com/aws-samples/sample-bulk-sms-and-scheduling)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bulk-sms-and-scheduling/blob/main/README.md)
- README blob SHA: b38c4afcff89f4bae0e0107aa1c0112e4e42deae
- README bytes captured: 10913
- README truncated at capture limit: False
- Repository ID: 1206388977
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:17:12+00:00

### Short excerpt (up to 300 words)

> **CSV-driven sending** — Upload The SAM template deploys An active AWS account Block Public Access enabled

### README headings

- CSV Bulk SMS Sender and Scheduler
- Features
- Architecture
- Prerequisites
- Quick Start (SAM Deployment)
- Build
- Deploy (first time — interactive)
- Deploy (subsequent — uses saved config)
- Multiple stacks for different use cases
- Marketing — toll-free, promotional, lower throughput
- Transactional — 10DLC, transactional, higher throughput
- Two Ways to Send
- Immediate send (S3 trigger)
- Scheduled send (EventBridge Scheduler)
- 1. Upload the CSV
- 2. Create a schedule
- Message Templates
- Priority 1: Per-row `message` column in CSV
- Priority 2: Inline `message_template` in the request
- Priority 3: Stored DynamoDB template
- No message = failure
- Campaign Context
- CSV Validation
- Throughput Control
- Failed Message Handling
- Check DLQ depth
- Receive and inspect failed messages
- IAM Permissions
- Dispatcher Lambda
- Sender Lambda

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **CSV-driven sending** — Upload

### Getting started and usage: Quick Start (SAM Deployment)

> The SAM template deploys

### Technology and requirements: Prerequisites

> An active AWS account

### Limitations and security: S3 Bucket Security

> Block Public Access enabled

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 21,530 |
| Shell | 1,489 |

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
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-04-18T05:02:53Z
- Last pushed: 2026-04-18T05:02:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bulk-sms-and-scheduling)
- [README](https://github.com/aws-samples/sample-bulk-sms-and-scheduling/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bulk-sms-and-scheduling/issues)
- [Releases](https://github.com/aws-samples/sample-bulk-sms-and-scheduling/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
