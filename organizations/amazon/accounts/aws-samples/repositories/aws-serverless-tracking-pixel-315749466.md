# aws-samples/aws-serverless-tracking-pixel

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-serverless-tracking-pixel](https://github.com/aws-samples/aws-serverless-tracking-pixel)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-serverless-tracking-pixel/blob/main/README.md)
- README blob SHA: d84370c6d21e00a194550a86de33e65a6c716834
- README bytes captured: 3512
- README truncated at capture limit: False
- Repository ID: 315749466
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This solution deploys a lambda function and an API Gateway HTTP API to process tracking information from the HTTP request, returning a 1x1 transparent pixel so it can be invoked from an IMG HTML tag. The processing AWS Lambda Function sends the parsed information to an Amazon Kinesis Data Firehose Stream that should already exist. This solution is created as a baseline to be modified so it adapts to the specific use-case, according to the incoming information that should be processed.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T13:15:26+00:00

### Short excerpt (up to 300 words)

> The solution is built

### README headings

- aws-serverless-tracking-pixel
- Solution architecture
- Deploying the solution
- Template parameters
- Template output
- How to use
- Developing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Solution architecture

> The solution is built

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,345 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- TrackingPixelProcessing/requirements.txt (capture: captured) — dependency clues: requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 27
- Forks at capture: 13
- Last updated: 2026-07-10T00:02:42Z
- Last pushed: 2021-09-01T10:40:36Z
- Topics: serverless-beacon-server, tracking-pixel

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-serverless-tracking-pixel)
- [README](https://github.com/aws-samples/aws-serverless-tracking-pixel/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-serverless-tracking-pixel/issues)
- [Releases](https://github.com/aws-samples/aws-serverless-tracking-pixel/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
