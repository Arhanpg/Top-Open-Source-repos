# aws-samples/single-use-signed-url

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/single-use-signed-url](https://github.com/aws-samples/single-use-signed-url)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/single-use-signed-url/blob/main/README.md)
- README blob SHA: b059107cb5201c5ce545e6996ddef4d45107f497
- README bytes captured: 4173
- README truncated at capture limit: False
- Repository ID: 310628485
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS CDK to create a CloudFront distribution with a request Lambda to allow single use signed URL file downloads. Each file is tracked by an identifier which is stored in a DynamoDB database. Each request will check the identifier against values stored in the database. If the identifier is found the file process continues and the files is received, the id is then removed from the database. If the identifier is not found the system will perform a 302 redirect to a specified URL.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:31:34+00:00

### Short excerpt (up to 300 words)

> A CloudFront Key Pair

### README headings

- Single Use SignedURL
- Architecture
- Requirements
- Setup
- Resource Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Requirements

> A CloudFront Key Pair

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 18,037 |
| JavaScript | 12,099 |
| HTML | 1,737 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: aws-cdk-lib, exec-maven-plugin, junit, maven-compiler-plugin, singleusesignedurl

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 17
- Forks at capture: 4
- Last updated: 2025-12-30T18:38:54Z
- Last pushed: 2026-07-28T08:30:49Z
- Topics: cloudfront, dynamodb, lambda, signed-url

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/single-use-signed-url)
- [README](https://github.com/aws-samples/single-use-signed-url/blob/main/README.md)
- [Issues](https://github.com/aws-samples/single-use-signed-url/issues)
- [Releases](https://github.com/aws-samples/single-use-signed-url/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
