# aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity/blob/main/README.md)
- README blob SHA: defcb754e726cfc38bdc7bf76b84901da83f4d95
- README bytes captured: 42420
- README truncated at capture limit: False
- Repository ID: 1305465832
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:44:03+00:00

### Short excerpt (up to 300 words)

> A Feishu custom app

### README headings

- 在 AgentCore Runtime + Identity 上运行的 lark-cli MCP wrapper
- 前置条件
- 架构
- 请求路径
- 授权路径（3LO）
- 配置
- 两种身份：`--as user` 和 `--as bot`
- 首次授权（3LO）
- 默认：一步手工操作
- 部署了 session-binding endpoint
- 从 MCP 客户端驱动
- 或者在本地做
- 为什么总是带 `ForceAuthentication`
- Token 生命周期与重新授权
- 构建
- 在 CodeBuild 上
- 本地
- 部署
- 部署到 AWS 中国区
- 可选：session-binding endpoint
- 仓库结构
- lark-cli MCP wrapper on AgentCore Runtime + Identity
- Prerequisites
- Architecture
- Request path
- Authorization path (3LO)
- Configuration
- Two identities: `--as user` and `--as bot`
- First-time authorization (3LO)
- Default: one manual step

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> A Feishu custom app

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 145,351 |
| Shell | 18,602 |
| Python | 6,966 |
| Dockerfile | 3,685 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/bedrockagentcore, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/larksuite/cli
- mcp-wrapper/go.mod (capture: captured) — dependency clues: github.com/google/jsonschema-go, github.com/modelcontextprotocol/go-sdk, github.com/segmentio/asm, github.com/segmentio/encoding, github.com/yosida95/uritemplate/v3, golang.org/x/oauth2, golang.org/x/sys
- deploy/agentcore-runtime/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-06T06:45:18Z
- Last pushed: 2026-11-06T06:45:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity)
- [README](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity/issues)
- [Releases](https://github.com/aws-samples/sample-lark-cli-mcp-wrapper-on-agentcore-runtime-and-identity/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
