# aws-samples/s3-presignedurl-staticips-endpoint-with-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/s3-presignedurl-staticips-endpoint-with-terraform](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform/blob/main/README.md)
- README blob SHA: 6ecf1fa0248d2e5f17e66212fccbe6313530e36e
- README bytes captured: 6555
- README truncated at capture limit: False
- Repository ID: 738788325
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This solution simplifies access to Amazon S3 by creating secure, custom presigned URLs for object downloads through a single endpoint with a unique domain and static IPs. It's tailored for clients who require consolidation of both API and S3 endpoints under a unified domain with static IPs.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:25:10+00:00

### Short excerpt (up to 300 words)

> The architecture employs key Provisioning of static IPs Amazon Global Accelerator Application See CONTRIBUTING for more

### README headings

- Consolidate Amazon S3 presigned URL generation and object downloads by using an endpoint associated with static IP addresses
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
- Deploy the pattern with Terraform
- Setup Development Environment
- Modify provider.tf and .tfvars
- Provision Network Resources
- Provision API G/W, S3, Lambda
- Test the pattern
- Verify the IP addresses of the endpoint
- Upload a test file that you can later download
- Invoke the API to generate a presigned URL
- Replace ${s3-bucket-prefix} and ${domain} with the values you set in previous steps.
- Check the result
- Clean Up
- Destroy API G/W, S3, Lambda
- Destroy Network Resources
- References
- Accessing an AWS API Gateway via static IP addresses provided by AWS Global Accelerator
- Hosting Internal HTTPS Static Websites with ALB, S3, and PrivateLink
- Generate presigned URL with JavaScript

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary

> The architecture employs key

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
| HCL | 23,909 |
| Python | 776 |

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
- Stars at capture: 7
- Forks at capture: 1
- Last updated: 2026-05-29T14:20:28Z
- Last pushed: 2025-11-05T21:30:32Z
- Topics: api-gateway, aws, s3, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform)
- [README](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform/issues)
- [Releases](https://github.com/aws-samples/s3-presignedurl-staticips-endpoint-with-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
