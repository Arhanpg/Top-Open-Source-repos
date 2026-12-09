# aws-samples/sample-llm-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-llm-gateway](https://github.com/aws-samples/sample-llm-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-llm-gateway/blob/main/README.md)
- README blob SHA: 4dae864657281568c98f866728006413e7174fce
- README bytes captured: 32387
- README truncated at capture limit: False
- Repository ID: 1362316047
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Thin pass-through LLM gateway in Go: OpenAI Chat/Responses + Anthropic Messages in, same protocol out; Amazon Bedrock via SigV4/IRSA (cross-region, cross-account, private) or any HTTP provider; auth/quota/metering delegated to an existing control plane

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:52:27+00:00

### Short excerpt (up to 300 words)

> This example runs the Clients POST /v1/chat/completions ---+ For local development: Go **Protect network traffic.** The

### README headings

- Sample LLM Gateway
- Contents
- Architecture and scope
- Prerequisites
- Getting started
- 1. Clone and build
- 2. Create a local configuration and route
- 3. Start the mock control plane
- 4. Start the gateway
- 5. Send a request and check usage
- Control plane integration
- Request and response handling
- Protocol translation
- Bedrock InvokeModel transport
- Deployment on Amazon EKS
- Observability
- Testing
- Security considerations
- Known limitations
- Costs
- Clean up
- Documentation
- Repository structure
- Contributing
- Security
- License
- AWS sample code notice

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting started

> This example runs the

### Architecture and design: Architecture and scope

> Clients POST /v1/chat/completions ---+

### Technology and requirements: Prerequisites

> For local development: Go

### Limitations and security: Security considerations

> **Protect network traffic.** The

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 471,570 |
| Shell | 56,819 |
| JavaScript | 7,762 |
| Dockerfile | 998 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/bedrockruntime, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/secretsmanager, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/munnerz/goautoneg
- deploy/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-10-13T07:58:10Z
- Last pushed: 2026-10-13T07:58:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-llm-gateway)
- [README](https://github.com/aws-samples/sample-llm-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-llm-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-llm-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
