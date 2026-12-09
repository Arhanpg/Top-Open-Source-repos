# aws-samples/sample-cognito-apigateway-authorization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cognito-apigateway-authorization](https://github.com/aws-samples/sample-cognito-apigateway-authorization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cognito-apigateway-authorization/blob/main/README.md)
- README blob SHA: f8773f243e9c240702ee40c84807df8c1960f903
- README bytes captured: 16616
- README truncated at capture limit: False
- Repository ID: 1225573510
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:18:00+00:00

### Short excerpt (up to 300 words)

> When a user calls Before deploying this sample, **VPC Flow Logs**: This

### README headings

- Cognito Authorization Demo
- Prerequisites
- Key Concepts
- How It Works
- From lambda/authorizer/app.py — this is the real code, not pseudocode
- Architecture
- Deployment
- Step 1: Clone the Repository
- Step 2: Verify Prerequisites
- Step 3: Deploy the Infrastructure
- Build the authorizer package for the Lambda runtime (Python 3.12, x86_64)
- Upload the package and deploy (use an existing private bucket you own)
- Step 4: Note the Stack Outputs
- Step 5: (Optional) Deploy APIs to EKS
- Step 6: Run the Demo Test
- Step 7: Test Manually with curl
- Authenticate and get an access token
- Access your own data (should return 200)
- Try accessing another user's data (should return 403)
- Cleanup
- Should return "Stack does not exist"
- Security Considerations
- Authentication & Authorization
- IAM Least Privilege
- Network Security
- Production Hardening
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> When a user calls

### Technology and requirements: Prerequisites

> Before deploying this sample,

### Limitations and security: Network Security

> **VPC Flow Logs**: This

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 11,813 |
| Shell | 10,244 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, requests
- lambda/authorizer/requirements.txt (capture: captured) — dependency clues: PyJWT, cffi, cryptography, pycparser

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-27T09:38:02Z
- Last pushed: 2026-10-27T09:37:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cognito-apigateway-authorization)
- [README](https://github.com/aws-samples/sample-cognito-apigateway-authorization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cognito-apigateway-authorization/issues)
- [Releases](https://github.com/aws-samples/sample-cognito-apigateway-authorization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
