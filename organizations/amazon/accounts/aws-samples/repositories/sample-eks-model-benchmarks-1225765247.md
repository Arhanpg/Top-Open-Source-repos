# aws-samples/sample-eks-model-benchmarks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-model-benchmarks](https://github.com/aws-samples/sample-eks-model-benchmarks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-model-benchmarks/blob/main/README.md)
- README blob SHA: 37982daf313ddcec8af1496fa0bb5519febfaad6
- README bytes captured: 30138
- README truncated at capture limit: False
- Repository ID: 1225765247
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:06:49+00:00

### Short excerpt (up to 300 words)

> **Benchmarks catalog** — Browse **Option A: Use pre-built ┌──────────────┐ ┌───────────────────────┐ │ React AWS account with quota See CONTRIBUTING for more

### README headings

- EKSBench
- Features
- Architecture
- Supported instance families
- Tech stack
- Prerequisites
- Deployment
- 1. Infrastructure (Terraform)
- 2. Container images
- accelbench-tools is not managed by Terraform — create it first:
- Build + push
- 3. Database secret
- 4. Helm install
- 5. Access the app
- → http://localhost:8080
- 6. Platform configuration (UI)
- 7. Pre-cache popular models (recommended)
- API endpoints
- Configuration recommender
- Metrics collected
- Project structure
- Development
- API server
- Requires DATABASE_URL and a kubeconfig. For AWS-dependent endpoints
- (credentials, registry, capacity reservations) you also need AWS creds.
- Frontend
- Tests
- Uninstall and deprovision
- 1. Cancel running work
- Optional: list anything still active

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Benchmarks catalog** — Browse

### Getting started and usage: 4. Helm install

> **Option A: Use pre-built

### Architecture and design: Architecture

> ┌──────────────┐ ┌───────────────────────┐ │ React

### Technology and requirements: Prerequisites

> AWS account with quota

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 1,026,999 |
| TypeScript | 449,631 |
| HCL | 84,814 |
| Go Template | 20,872 |
| Python | 16,199 |
| CSS | 7,517 |
| JavaScript | 2,625 |
| Shell | 779 |
| HTML | 622 |
| Slim | 123 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cognitoidentityprovider, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/pricing, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin
- frontend/package.json (capture: captured) — dependency clues: @tanstack/react-table, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, jsdom, postcss, react, react-dom, react-router-dom, recharts, tailwindcss, typescript, vite, vitest
- helm/accelbench/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-07-07T23:35:34Z
- Last pushed: 2026-10-30T05:53:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-model-benchmarks)
- [README](https://github.com/aws-samples/sample-eks-model-benchmarks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-model-benchmarks/issues)
- [Releases](https://github.com/aws-samples/sample-eks-model-benchmarks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
