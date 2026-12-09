# aws-samples/sample-mobile-app-integrity-verification-serverless

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mobile-app-integrity-verification-serverless](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless/blob/main/README.md)
- README blob SHA: 72c1b8f3aa3ecda482f43932a55da97a1d1860bc
- README bytes captured: 18751
- README truncated at capture limit: False
- Repository ID: 1309060935
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:42:03+00:00

### Short excerpt (up to 300 words)

> The architecture consists of AWS Account AWS SAM **Least privilege IAM policies**

### README headings

- Verifying mobile app integrity at the API layer using AWS serverless
- Architecture
- Request Flow
- Demo vs. Production
- What you'd change for production
- Prerequisites
- Project Structure
- Cost
- Quick Start
- Build
- Deploy
- Testing
- Unit Tests
- Local Testing with SAM CLI
- Testing the Deployed API
- Step 1: Get Stack Outputs
- Step 2: Enable USER_PASSWORD_AUTH for CLI Testing
- Step 3: Create a Test User
- Step 4: Get a Cognito Access Token
- Step 5: Exchange Attestation Token (POST /attest)
- Step 6: Access Protected Endpoint (GET /protected)
- Step 7: Verify Failure Cases
- Configuration
- Environment Variables
- How It Works
- Phase 1: Attestation Exchange (`POST /attest`)
- Phase 2: Protected API Access (`GET /protected`)
- Security Considerations
- Cleanup
- Related Resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The architecture consists of

### Technology and requirements: Prerequisites

> AWS Account AWS SAM

### Limitations and security: Security Considerations

> **Least privilege IAM policies**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 170,745 |
| PowerShell | 7,169 |
| Batchfile | 3,072 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/attestation_exchange/requirements.txt (capture: captured) — dependency clues: PyJWT, aws-lambda-powertools, cryptography, requests
- src/authorizer/requirements.txt (capture: captured) — dependency clues: PyJWT, aws-lambda-powertools, cryptography, requests
- src/sample_api/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-25T14:24:37Z
- Last pushed: 2026-08-25T18:10:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless)
- [README](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless/issues)
- [Releases](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
