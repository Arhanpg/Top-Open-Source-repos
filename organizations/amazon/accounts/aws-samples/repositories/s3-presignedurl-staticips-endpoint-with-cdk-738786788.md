# aws-samples/s3-presignedurl-staticips-endpoint-with-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/s3-presignedurl-staticips-endpoint-with-cdk](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk/blob/main/README.md)
- README blob SHA: 8be1525f2c0557d62f6b843fd11e8d4b6cf68382
- README bytes captured: 6292
- README truncated at capture limit: False
- Repository ID: 738786788
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This solution simplifies access to Amazon S3 by creating secure, custom presigned URLs for object downloads through a single endpoint with a unique domain and static IPs. It's tailored for clients who require consolidation of both API and S3 endpoints under a unified domain with static IPs.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:23:10+00:00

### Short excerpt (up to 300 words)

> This solution simplifies access Provisioning of static IPs Amazon Global Accelerator Application See CONTRIBUTING for more

### README headings

- Consolidate S3 Presigned URL Generation and Object Downloads via an Endpoint Associated with Static IPs
- Summary
- Architecture
- Target technology stack
- Target architecture
- The diagram illustrates the following concept and flow:
- Overall Architecture for Presigned URL Generation and Object Download Flow:
- Deploy
- Prepare the environment
- Decide a domain name
- Create a public hosted zone
- Prepare a SSL certificate
- Deploy the pattern with AWS CDK
- Setup development environment
- Modify config/index.ts
- Deploy the stacks
- Test the pattern
- Verify the IP addresses of the endpoint
- Upload a test file that you can later download
- Invoke the API to generate a presigned URL
- Replace ${s3-bucket-prefix} and ${domain} with the values you set in previous steps.
- Check the result
- Clean Up
- Destroy the stacks
- Delete S3 Buckets
- References
- Accessing an AWS API Gateway via static IP addresses provided by AWS Global Accelerator
- Hosting Internal HTTPS Static Websites with ALB, S3, and PrivateLink
- Generate presigned URL with JavaScript
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary

> This solution simplifies access

### Architecture and design: Overall Architecture for Presigned URL Generation and Object Download Flow:

> Provisioning of static IPs

### Technology and requirements: Target technology stack

> Amazon Global Accelerator Application

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 22,464 |
| JavaScript | 2,005 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/credential-providers, @aws-sdk/s3-request-presigner, @aws-sdk/util-format-url, @smithy/hash-node, @smithy/protocol-http, @smithy/url-parser, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2025-08-07T07:06:05Z
- Last pushed: 2026-07-23T21:19:21Z
- Topics: apigateway, aws, cdk, s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk)
- [README](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk/issues)
- [Releases](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
