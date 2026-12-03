# aws-samples/aws-serverless-stream-ingest-transform-load

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-serverless-stream-ingest-transform-load](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load/blob/master/README.md)
- README blob SHA: bf0349563c1d60a515dd509308a5fdd6c94d0652
- README bytes captured: 744
- README truncated at capture limit: False
- Repository ID: 136057337
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

In this pattern, data records are ingested and then modified with simple transformations such as field level substitutions and data enrichment from relatively small and static data sets. A Lambda function is invoked by Kinesis Data Firehose as records are received by the delivery stream. the Lambda function then performs a simple processing job and returns the transformed or enriched records back to Kinesis Data Firehose. Firehose then buffers and sends the modified records to the configured destinations. A copy of the source records is saved in S3 as a backup and for future analysis.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T13:13:50+00:00

### Short excerpt (up to 300 words)

> This sample code is

### README headings

- Serverless Stream Ingest Transform Load
- License Summary

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: License Summary

> This sample code is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 7,570 |
| Shell | 481 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 14
- Forks at capture: 6
- Last updated: 2025-08-10T23:53:42Z
- Last pushed: 2018-11-21T00:59:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load)
- [README](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load/issues)
- [Releases](https://github.com/aws-samples/aws-serverless-stream-ingest-transform-load/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
