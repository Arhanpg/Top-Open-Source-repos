# aws-samples/sample-ai-platform-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-platform-gateway](https://github.com/aws-samples/sample-ai-platform-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-platform-gateway/blob/main/README.md)
- README blob SHA: ec0ad17a733914f1b8f3fffcc8990028335e670f
- README bytes captured: 33409
- README truncated at capture limit: False
- Repository ID: 1353928045
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:59:04+00:00

### Short excerpt (up to 300 words)

> The console is a Prerequisites: Terraform >= 1.9, Six domains, one Terraform **A single request is

### README headings

- AIPlat — AI Gateway + FinOps
- Disclaimer
- Known limitations
- Why
- Feature tour
- Calling the gateway
- Tools and images on every provider
- Sampling parameters
- AgentCore Gateway transport (optional)
- Reasoning models
- Splitting spend across several projects with one key
- How savings are counted
- Architecture
- Quick start
- Existing deployment: first apply (adopting Lambda log groups)
- EXISTING deployment — import the pre-existing log groups once:
- GREENFIELD account — the default creates them; nothing extra to do:
- Run the console locally (no AWS)
- open http://127.0.0.1:8787/console.html
- or reuse an installed Chrome instead of downloading Chromium:
- Security posture
- Repository layout
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Feature tour

> The console is a

### Getting started and usage: Quick start

> Prerequisites: Terraform >= 1.9,

### Architecture and design: Architecture

> Six domains, one Terraform

### Limitations and security: Known limitations

> **A single request is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 1,651,841 |
| HCL | 265,352 |
| HTML | 141,186 |
| Shell | 52,530 |
| Python | 38,737 |
| CSS | 11,051 |
| JavaScript | 3,189 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- demo/package.json (capture: captured) — dependency clues: playwright
- tools/decoupling/go.mod (capture: captured)
- domains/audit/src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts
- domains/core/src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/bedrockruntime, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/eventbridge, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/sqs, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc
- domains/governance/src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/bedrock, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/jmespath/go-jmespath
- domains/help/src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 20
- Forks at capture: 1
- Last updated: 2026-10-29T14:41:21Z
- Last pushed: 2026-11-16T03:01:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-platform-gateway)
- [README](https://github.com/aws-samples/sample-ai-platform-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-platform-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-ai-platform-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
