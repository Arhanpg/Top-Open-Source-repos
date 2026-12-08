# aws-samples/sample-apc-remote-pin-selection

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-apc-remote-pin-selection](https://github.com/aws-samples/sample-apc-remote-pin-selection)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-apc-remote-pin-selection/blob/main/README.md)
- README blob SHA: 05005ea9f7c40d63cbec457ae5ef2720d2a7adab
- README bytes captured: 15549
- README truncated at capture limit: False
- Repository ID: 1427743104
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:37:33+00:00

### Short excerpt (up to 300 words)

> An AWS account, and See SECURITY.md for how

### README headings

- Remote PIN selection demo
- What's in the repository
- Where each step of the blog post lives
- The processor stand-in
- Prerequisites
- 1. Create the AWS resources
- terraform apply -var region=eu-west-1  # or choose another Region
- 2. Import the CA certificate into AWS Payment Cryptography
- ImportKey takes the PEM certificate base64-encoded.
- 3. Configure the backend
- 4. Start the backend
- 5. Start the web app
- 6. Try it
- 7. Follow the flow in the backend logs
- 8. Inspect the stored PVV record
- 9. Clean up
- API
- Backend IAM permissions
- Tests
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> An AWS account, and

### Limitations and security: Security

> See SECURITY.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 97,544 |
| Dart | 40,714 |
| HCL | 6,831 |
| Dockerfile | 2,266 |
| Shell | 534 |
| HTML | 496 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/acmpca, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/dynamodbstreams, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/paymentcryptography, github.com/aws/aws-sdk-go-v2/service/paymentcryptographydata, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go
- frontend/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-20T02:56:29Z
- Last pushed: 2026-10-21T01:29:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-apc-remote-pin-selection)
- [README](https://github.com/aws-samples/sample-apc-remote-pin-selection/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-apc-remote-pin-selection/issues)
- [Releases](https://github.com/aws-samples/sample-apc-remote-pin-selection/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
