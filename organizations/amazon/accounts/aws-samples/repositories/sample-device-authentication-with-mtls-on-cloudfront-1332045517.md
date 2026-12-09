# aws-samples/sample-device-authentication-with-mtls-on-cloudfront

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-device-authentication-with-mtls-on-cloudfront](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront/blob/main/README.md)
- README blob SHA: c3bb72bc23904274592ba1618b28793bbd0e33ab
- README bytes captured: 4947
- README truncated at capture limit: False
- Repository ID: 1332045517
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:12:48+00:00

### Short excerpt (up to 300 words)

> Terraform >= 1.6. AWS See CONTRIBUTING for how

### README headings

- Device authentication with mTLS on Amazon CloudFront
- What this example demonstrates
- Architecture
- Repository structure
- Prerequisites
- Deploy
- 1) Package the Lambdas (bundles awscrt; the cloudfront-keyvaluestore API uses SigV4A).
- 2) Deploy
- Test
- Export the two distribution domains (nothing is hardcoded).
- 1) Enroll a device (receives a certificate signed by AWS Private CA).
- 2) Verify mTLS: without a cert the handshake fails; with a cert it returns 200.
- 3) Recert (rollover): issues a new cert over mTLS and auto-verifies old vs new.
- 4) Revoke the device and confirm the cut at the edge.
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Terraform >= 1.6. AWS

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 29,773 |
| Python | 22,529 |
| Shell | 10,598 |
| JavaScript | 1,527 |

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
- Last updated: 2026-09-28T17:54:18Z
- Last pushed: 2026-09-28T17:54:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront)
- [README](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront/issues)
- [Releases](https://github.com/aws-samples/sample-device-authentication-with-mtls-on-cloudfront/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
